---
title: "Design a Shopping Cart"
date: 2026-10-17T09:00:00-07:00
difficulty: "Medium. Everyone can draw it. Few can write the two tables and say what happens on a double click"
tags: ["Systems", "Data Modelling", "Idempotency", "Concurrency", "E-commerce"]
summary: "A basket that follows a shopper from guest to logged in, from phone to laptop, and survives a double click on checkout. The system is small. The marks are in the data model: two tables, one primary key that makes add-to-cart safe to repeat, a version column, and a price that is a snapshot and never a promise."
mermaid: true
draft: false
---

## The question

Design the shopping cart for an online shop. A shopper can add items, change quantities, remove items, see the cart on any device, and check out. You have about 35 minutes.

It sounds like a warm-up, and that is the trap. Because the boxes are obvious, the interviewer spends the time on the data model and the edge cases. A thin answer on the cart table is the most common way to fail this one.

## Explain it to a ten-year-old

You walk round a supermarket with a basket before you have shown your loyalty card. The basket has a number on the handle. At some point you show your card, and it turns out you left a basket here yesterday with milk in it. The shop pours both into one basket: two lots of milk become one line that says "milk, 2". The price on the shelf is only what you saw when you picked the item up. The till checks the real price and whether the shelf was actually full. And if you press the pay button twice because the screen was slow, you pay once.

```mermaid
flowchart LR
  c[Browser or app] --> api[Cart API<br/>stateless]
  api --> cache[(Cache<br/>hot carts)]
  api --> db[(Cart database<br/>cart and cart_item)]
  api -- at checkout --> price[Pricing service]
  api -- at checkout --> inv[Inventory service]
  db -- outbox event --> ord[Order service]
  style db fill:#fed7aa,stroke:#ea580c
```

## The trick

Make every write safe to repeat, and do it with the schema instead of with clever code. The primary key of a cart line is (cart, product). So "put three of this product in my cart" is an upsert that sets the quantity. Send it five times and the answer is the same. Checkout carries an idempotency key, so the second click finds the first order.

The other half of the trick is knowing what the cart is not. It is not an order and not a reservation. The price in it is a snapshot for display. Price and stock are checked again at checkout, and that is the only moment they are binding.

## The steps

1. **Clarify, quickly.** Guest carts as well as logged-in carts, and do they merge at login? How many carts a day, and how do reads compare with writes? Is the price fixed when you add, or at checkout? Does adding to the cart hold stock? Several devices at once? How long does an abandoned cart live? One more thing worth saying: if the shop already runs on a given database and cache, use them. An existing stack beats a new one unless you can show why not.

2. **Working answers and numbers.** Guests can shop and carts merge at login. Price is settled at checkout. No stock hold. Abandoned carts expire after 30 days. Say a million active carts a day with a handful of items each: a few million small rows, and reads outnumber writes because every page shows the cart badge. That is a modest load for one relational database with a cache in front. So this round is not about scale.

3. **API.**

   ```text
   POST   /carts                          -> {cart_id}        (guest: tied to a session)
   GET    /carts/{id}                     -> items, snapshot prices, version
   PUT    /carts/{id}/items/{sku}         {quantity}          (sets the quantity; safe to repeat)
   DELETE /carts/{id}/items/{sku}
   POST   /carts/{id}/merge               {from_cart_id}
   POST   /carts/{id}/checkout            Idempotency-Key header -> {order_id}
   ```

   PUT with an absolute quantity is the deliberate choice. A "plus one" endpoint is not safe to retry: a timeout followed by a retry gives the shopper two.

4. **Data model. Spend your time here.**

   ```sql
   CREATE TABLE cart (
     id          UUID PRIMARY KEY,
     user_id     BIGINT NULL,            -- NULL for a guest
     session_id  TEXT NOT NULL,
     status      TEXT NOT NULL CHECK (status IN ('active','merged','checked_out','abandoned')),
     version     INT  NOT NULL DEFAULT 0,
     created_at  TIMESTAMPTZ NOT NULL,
     updated_at  TIMESTAMPTZ NOT NULL,
     expires_at  TIMESTAMPTZ NOT NULL
   );

   CREATE TABLE cart_item (
     cart_id              UUID NOT NULL REFERENCES cart(id),
     sku                  TEXT NOT NULL,
     qty                  INT  NOT NULL CHECK (qty > 0),
     unit_price_snapshot  NUMERIC(12,2) NOT NULL,
     currency             CHAR(3) NOT NULL,
     added_at             TIMESTAMPTZ NOT NULL,
     updated_at           TIMESTAMPTZ NOT NULL,
     PRIMARY KEY (cart_id, sku)
   );

   CREATE INDEX cart_user_status ON cart (user_id, status);
   CREATE INDEX cart_expires     ON cart (expires_at);
   ```

   Say why each part is there. `user_id` is nullable because a guest has none. `status` exists so a merged or checked-out cart is kept for audit but can never be edited again. The composite primary key means one line per product, which is what makes the upsert work. The check on `qty` means setting zero is a delete, not a row. The price column is named a snapshot so nobody mistakes it for the price to charge. The index on user and status finds "this user's active cart" at login. The index on `expires_at` serves the cleanup job.

5. **Concurrency: the version column.** Two devices edit the same cart. Each write says which version it read:

   ```sql
   UPDATE cart SET version = version + 1, updated_at = now()
   WHERE id = $1 AND version = $2 AND status = 'active';
   ```

   If no row is updated, someone else got there first. Re-read and try again, or show the shopper the fresh cart. This is optimistic concurrency: no locks held while a person thinks. Do the cart update and the item upsert in one transaction.

6. **Architecture.** Stateless API servers behind a load balancer. The database is the truth. A cache such as Redis holds hot carts for the badge and the cart page, written through on every change, with a time-to-live so a missed invalidation heals itself. On a cache miss, read the database and refill. Pricing and inventory are separate services, called at checkout, not on every page view.

7. **Merge at login.** If the user has no active cart, attach the guest cart by setting `user_id`. If they have one, move the guest lines across: a product in both carts becomes one line. Pick a rule for the quantity and say it. I take the larger of the two, because summing surprises people who added the same thing on two devices. Cap at the per-item limit. Mark the guest cart `merged`. Do all of it in one transaction, and make it safe to repeat: merging an already merged cart does nothing.

8. **Checkout.** Load the cart. Ask pricing for current prices and inventory for stock. If anything changed, do not charge: return the differences so the shopper can confirm. Otherwise, in one database transaction, mark the cart `checked_out` and write an outbox row with the cart contents and the idempotency key. A relay delivers that row to the order service, which creates the order once per key. This avoids the classic gap where the cart is marked done and the service dies before telling anyone. A second click with the same key returns the same order.

9. **Edge cases, said as a list.** Guest with cookies cleared: the cart is gone, and that is acceptable. Item out of stock at checkout: flag the line, let the rest proceed. Price went up since adding: show old and new, ask. Price went down: just charge less. Quantity over the limit: reject with a clear message. Expired cart: the cleanup job marks it `abandoned`, and a later request starts a new one. A bot hammering one cart: rate-limit per cart.

10. **Operate it.** Two objectives: add-to-cart latency at the 99th percentile, and checkout success rate. Trace a request across cart, pricing, inventory and order, with something like OpenTelemetry, so a slow checkout can be pinned on one hop. Plan for the cache being down: the database must carry the read load for a while, so test that. Roll changes out to a small share of traffic first.

## In GPU infrastructure

A capacity request is a shopping cart. A team collects what it wants: so many racks of one GPU type in one region, some storage, a network option. They edit the list over days, from several people's laptops. The numbers they see while they browse are a snapshot. Real availability is checked when they submit, exactly as stock is checked at checkout, and for the same reason: holding scarce GPUs for every half-finished wish list would strand the fleet. The submit button needs the same idempotency key, because a double submit for a few hundred GPUs is an expensive mistake. And the version column matters more, not less, when the "two devices" are two engineers editing one request. The reservation step that follows is in [Design a Quota and Capacity System](/teach/systems/design-a-quota-system/).

## What I am listening for

- Whether you write the tables with keys, constraints and indexes, and explain each one. Naming two tables is not a data model.
- Whether add-to-cart is a PUT of the quantity. An increment is the tell that retries were not considered.
- Whether the price in the cart is a snapshot, checked again at checkout.
- Whether merge has a stated rule for the same product in both carts.
- Whether the double click on checkout is handled by a key, not by disabling the button.
- Whether you avoid inventing scale. A cart does not need sharding to be a good answer.

{{< remember >}}
- **Primary key is (cart, product).** The upsert makes add-to-cart safe to repeat.
- **Version column.** Optimistic concurrency for two devices.
- **Price is a snapshot.** Price and stock are checked again at checkout.
- **Checkout carries an idempotency key** and hands off through an outbox.
- **Merge has a rule,** runs in one transaction, and is safe to run twice.
{{< /remember >}}

**With AI on the table.** An assistant writes this schema in seconds, and it will be nearly right. So I ask you to review it. Is the quantity an increment or an absolute? What stops a checked-out cart being edited? Where would two devices lose an update? Reading a schema critically is now a bigger part of the job than typing one.

## Go deeper

- [PostgreSQL INSERT with ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html), the upsert that the composite key enables.
- [Optimistic concurrency control](https://en.wikipedia.org/wiki/Optimistic_concurrency_control), the idea behind the version column.
- [Transactional outbox pattern](https://microservices.io/patterns/data/transactional-outbox.html), how checkout tells the order service without losing the message.
- [Design a Distributed Cache](/teach/systems/design-a-distributed-cache/) for the cache in front of the cart.
