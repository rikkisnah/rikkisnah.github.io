---
title: "What Happens When You Type a URL"
date: 2026-11-08T09:00:00-08:00
difficulty: "Medium. Wide, not deep, until the interviewer picks a layer"
tags: ["Linux and OS", "Concepts", "Networking", "DNS", "TCP", "TLS"]
summary: "A name becomes an address, an address becomes a connection, the connection becomes private, a load balancer picks a server, and a page comes back. Each layer, how it fails, what the failure looks like to the user, and the one command that tests it."
mermaid: true
draft: false
---

## The question

"You type `https://www.example.com/` into a browser and press Enter. What happens?" In a systems round the second half matters more: "the page does not load. Where could it be broken, and how do you tell?"

## Explain it to a ten-year-old

You want to post a secret letter to a friend, and you only know their name. First you look up the name in an address book to get the street address. Then you ring the doorbell and wait for someone to say hello back, so you both know the other is there. Then the two of you agree a secret code so nobody on the street can read the letter, and your friend shows a badge to prove it really is them. At a big building, a receptionist takes your letter at the door and hands it to whichever clerk is free. The clerk writes a reply, and it comes back the same way. Address book, doorbell, secret code, receptionist, clerk.

```mermaid
sequenceDiagram
  participant B as Browser
  participant D as DNS resolver
  participant L as Load balancer
  participant A as App server
  B->>D: A and AAAA for www.example.com
  D-->>B: address, with a TTL
  B->>L: TCP SYN
  L-->>B: SYN-ACK
  B->>L: ACK, then TLS ClientHello with SNI
  L-->>B: ServerHello, certificate
  B->>L: HTTP GET /
  L->>A: forward to a healthy backend
  A-->>L: 200 and the page
  L-->>B: 200 and the page
```

## The trick

Tell it as five layers, and attach a failure and a test to each as you go: name, route, connection, encryption, application. Then when the interviewer says "the page hangs", you do not retell the story. You ask which layer, and you test from the bottom up. The error the user sees usually names the layer for you.

## The steps

1. **Parse and check caches.** The browser splits the URL into scheme (`https`), host, port (443 by default) and path. It may already hold the page in its HTTP cache, an open connection to the host, or a rule that the host must always use HTTPS.
2. **DNS: the name becomes an address.** The browser checks its own cache, then asks the operating system. The system resolver follows `/etc/nsswitch.conf`, normally `/etc/hosts` first and then DNS, using the servers in `/etc/resolv.conf` (often a local stub such as `systemd-resolved` on 127.0.0.53). That recursive resolver answers from cache or walks the tree: a root server points to the `.com` servers, they point to the domain's authoritative servers, and those return the `A` (IPv4) and `AAAA` (IPv6) records. Every answer carries a TTL, the number of seconds it may be cached. Queries go over UDP port 53 and retry over TCP if the answer is too large.
   - *Fails as:* `NXDOMAIN` (no such name), `SERVFAIL` (the resolver could not get an answer), a timeout, or a stale address still cached after a change.
   - *Test:* `dig www.example.com` and read `status:` and the TTL in the answer. `dig +trace` walks from the root. `getent hosts www.example.com` uses the same path as applications, `/etc/hosts` included.
3. **Routing: the address becomes a path.** The kernel picks a source address and next hop from the routing table, resolves the gateway's MAC address with ARP (neighbour discovery for IPv6), and sends the packet. Routers along the way forward it hop by hop.
   - *Fails as:* `Network is unreachable` or `No route to host`, or silence.
   - *Test:* `ip route get 203.0.113.10` shows the interface and gateway that would be used. `mtr` or `traceroute` shows where packets stop.
4. **TCP: the three-way handshake.** The client sends `SYN`, the server answers `SYN-ACK`, the client sends `ACK`. Both sides now have sequence numbers and a connection. One round trip.
   - *Fails as:* `Connection refused`, which means a reset came back: the host is reachable and nothing is listening on that port. Or a timeout, which means the `SYN` was dropped: a firewall, a security rule, a dead host or a full accept queue.
   - *Test:* `curl -v` shows `Connected to`. On the server, `ss -ltn` shows whether anything listens on 443.
5. **TLS: private and proven.** The client sends `ClientHello` with the host name it wants (SNI) and the protocols it speaks (ALPN). The server replies with its certificate chain and key share. The client checks that the chain leads to a trusted root, the name matches, and the dates are valid. TLS 1.3 completes in one round trip. Then both sides hold the same session keys.
   - *Fails as:* certificate expired, name mismatch, unknown issuer, or no shared protocol version.
   - *Test:* `openssl s_client -connect www.example.com:443 -servername www.example.com` prints the chain and the verify result. Pipe the certificate into `openssl x509 -noout -dates` for the expiry.
6. **HTTP: the request.** `GET / HTTP/1.1` with a `Host` header, or the HTTP/2 form of the same thing on one multiplexed connection. HTTP/3 does all of this over QUIC on UDP, with the transport and TLS handshakes combined.
7. **The load balancer.** The address you connected to usually belongs to a load balancer. A layer 4 balancer forwards connections without reading them. A layer 7 balancer ends the TLS session, reads the request, and picks a backend by path or host from the set that is passing health checks.
   - *Fails as:* `502` (the backend gave a bad answer or closed the connection), `503` (no healthy backend), `504` (the backend did not answer in time).
8. **The application.** The server runs the handler, calls its database and other services, and writes a response with a status code and headers.
9. **Back in the browser.** It parses the HTML, finds more URLs (scripts, styles, images) and repeats steps 2 to 8 for each, reusing connections where it can, then renders.

**One command that times every layer:**

```bash
curl -s -o /dev/null -w 'dns %{time_namelookup}  tcp %{time_connect}  tls %{time_appconnect}  first byte %{time_starttransfer}  total %{time_total}\n' https://www.example.com/
```

```text
dns 0.004  tcp 0.031  tls 0.089  first byte 2.412  total 2.415
```

The times are cumulative. Here DNS, TCP and TLS are done in under 90 ms and the first byte takes another 2.3 seconds. The network is fine. The server side is slow.

## How the facts change

- **"It works for some users and not others."** DNS answers differ by resolver or region, or one backend behind the balancer is bad. Query the authoritative servers directly, and hit each backend by address with `curl --resolve www.example.com:443:ADDRESS`.
- **"It broke right after a DNS change."** TTL. Resolvers keep the old answer until it expires. Lower the TTL well before a planned move, not during it.
- **"It works by IP address but not by name."** DNS, or the certificate and virtual host depend on the name. `getent hosts` first.
- **"Small pages load, large ones hang."** A path MTU problem. Large packets are dropped and the message that should report it is filtered. `ping -M do -s 1472 HOST` tests a 1500 byte path.

## In GPU infrastructure

An inference request is this same path with a very expensive last step. The time to first byte is where the model lives, and the load balancer's health check and timeout settings decide what a user sees when a GPU node dies mid-request. I also meet the DNS layer in a less obvious place: a training job that starts hundreds of workers at once makes a burst of lookups, and a resolver that drops some of them looks exactly like a flaky network.

## What I am listening for

- A layered story with a failure and a test at each layer.
- `Connection refused` against a timeout, explained correctly.
- TTL and caching named as a cause of "it works for some people".
- The right meaning for 502, 503 and 504.
- Testing with the path applications use, not only `dig`.

{{< remember >}}
- **Five layers.** Name, route, connection, encryption, application.
- **Refused means nothing is listening.** Timeout means something dropped the packet.
- **TTL decides how long a wrong answer lives.**
- **502, 503, 504.** Bad backend answer, no healthy backend, backend too slow.
- **`curl -w`** times DNS, TCP, TLS and first byte in one line.
{{< /remember >}}

**With AI on the table.** This is the question an assistant answers best, in as much detail as you like. So I skip the recital and give you the `curl -w` line above with different numbers, say DNS at five seconds, and ask what you check next and what on the host could cause exactly five.

## Go deeper

- [High Performance Browser Networking](https://hpbn.co/). Free online, with a chapter each on TCP, TLS and HTTP/2.
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446). The handshake, from the source.
- [What happens when](https://github.com/alex/what-happens-when). A community write-up that goes down to the keyboard interrupt.
- Related: [Which Process Owns This Port, and Why Are Packets Retransmitting](/teach/linux-os/ports-and-tcp-retransmits/) and [Design a Load Balancer](/teach/systems/design-a-load-balancer/).
