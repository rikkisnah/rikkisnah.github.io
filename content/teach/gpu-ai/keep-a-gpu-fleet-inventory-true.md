---
title: "Keep a GPU Fleet Inventory True"
date: 2026-12-01T09:00:00-08:00
difficulty: "Medium-hard. It sounds like a spreadsheet, and every repair and capacity number stands on it"
tags: ["GPU", "Inventory", "Fleet Health", "Discovery", "Repair", "Capacity"]
summary: "A record of every part in a GPU fleet is only useful while it matches the floor. Name each part by its serial number, keep one record of what should be there and one of what the machines report, and let a loop compare the two. The same history, grouped by lot, finds a bad batch before a customer does."
mermaid: true
draft: false
---

## The question

Design the inventory for a fleet of a hundred thousand GPUs, rented as whole racks. Parts are swapped every day. How do you keep the record true, and how does it tell you that one batch of parts is bad?

## Explain it to a ten-year-old

A library puts a barcode sticker on every book. The catalogue says which shelf each book should be on. Every night a robot rolls along the shelves and scans what is really there. If the catalogue says shelf 7 and the robot finds the book on shelf 9, or finds nothing, that book cannot be lent until a librarian sorts it out. And because the sticker stays on the book wherever it goes, the library can look back and see that the books with loose pages all came from the same printing.

```mermaid
flowchart TB
  man["Expected<br/>integrator's manifest, data-centre design"] --> cmp{Same?}
  disc["Observed<br/>BMC per tray, NVLink switch trays,<br/>network switch neighbours"] --> cmp
  cmp -- yes --> ok[Record stands<br/>rack can be allocated]
  cmp -- no --> sus[Rack goes to suspect<br/>work item opened, not allocated]
  sus --> fix[Fix the floor or fix the record]
  fix --> disc
  ok --> hist["History per serial<br/>grouped by lot and revision"]
  hist --> batch[A lot failing above its share<br/>opens a fleet-wide check]
  style cmp fill:#fed7aa,stroke:#ea580c
  style sus fill:#fecaca,stroke:#dc2626
```

## The trick

Keep two records and never let a person be the one who reconciles them. Expected says what should exist. Observed says what the machines report about themselves. A loop compares them, and any difference opens a work item. The identity of a part is its serial number, and the slot is only where it sits today, so the history travels with the part.

## The steps

1. **What is inventory?** Four records with four owners. Physical: every part by serial, with its parent and its place. Logical: racks, their state and who holds them. Commercial: the contract terms. Parts: spares on the shelf, in transit and at the vendor. Most arguments about "the inventory is wrong" are two of these four disagreeing.

2. **What is in a physical row?** Write it out.

   ```
   part:  serial, part_type, revision, lot, firmware, parent_serial,
          site/hall/row/rack/slot/port, state, first_seen, last_seen
   cable: cable_serial, a_end(port), b_end(port), type, length
   ```

   `parent_serial` gives the tree: GPU in a tray, tray in a rack. `lot` and `revision` look dull and are the fields that find a bad batch later. Cables get rows too, because a link fault can belong to the cable.

3. **Serial or slot as the identity?** Serial.

   | Choice | Gains | Costs |
   |---|---|---|
   | Slot is the identity | Simple addressing | A moved tray loses its history, and a bad part gets a clean record |
   | Serial is the identity, slot is an attribute | "Third fault on this serial" works | Every move must be recorded |

   The cost of the second row is real, so the moves are recorded by discovery and not by people.

4. **How do you keep the record true?** Expected comes from the integrator's manifest and the data-centre design. Observed comes from discovery: the BMC of each tray, the NVLink switch trays for the topology inside the rack, and the network switches for their neighbours. The loop compares them continuously.

5. **What closes a repair?** A technician's "done" closes nothing. The repair closes when discovery sees the new serial in the slot and the test passes.

6. **Is capacity a separate count?** No. Capacity is a view over state. Sellable is everything in AVAILABLE. Committed is everything allocated. Held is everything in burn-in, repair or update. A separate count is a second record with no loop to keep it honest.

## How the facts change

- **"The record says slot 7 holds a tray. Discovery says it is empty."** I never pick one silently. The rack goes to suspect and is not allocated until the two agree. Either the floor is wrong and a technician fixes it, or the record is wrong and someone corrects it with a reason attached.
- **"How does inventory find a bad batch?"** By history per serial, grouped by lot and revision. Every week, compute failures per thousand parts by lot, revision, integrator and site. A lot at three times the fleet rate (my threshold here is illustrative) opens a programme: test every part of that lot at its next hand-back, hold the spares of that lot, and take the evidence to the vendor. The aim is to find the batch before customers do.
- **"The same tray has faulted three times."** The third fault on one serial is a replacement, and the part leaves the fleet for the depot. That rule reads history by serial, so it only exists because the serial is the identity. I also ask whether the fault follows the tray or the slot. If a new tray fails in the same slot, the suspect becomes the connector, the cable cartridge or the switch port.
- **"The technician fitted the right part in the wrong slot."** Discovery reads the serial in each slot and the link topology after the swap. The mismatch reopens the work order with what was found. [Repair a GPU Fleet](/teach/gpu-ai/repair-a-gpu-fleet/) has the rest of that flow.
- **"What number does the business watch?"** The gap between bought and sellable, by reason. It shows where the fleet is losing capacity: yield at burn-in, repair time, or update windows.

## In GPU infrastructure

A rack-scale system makes this harder than a room of servers. In a rack of 72 GPUs, the GPUs sit in 18 trays behind nine NVLink switch trays, and the cabling between them is part of the machine. So the expected record holds a link map as well as a parts list, and discovery has to check both. A rack with every serial correct and two cables crossed is still wrong. [Design a Rack as One Computer](/teach/gpu-ai/design-a-rack-as-one-computer/) explains why the rack is one thing, and [Design a Bare-Metal GPU Lifecycle Service](/teach/systems/design-a-bare-metal-gpu-lifecycle-service/) shows where inventory sits among the other services: it owns what hardware should exist and how it is cabled, and the resource manager owns state.

## What I am listening for

- Whether you name two records, expected and observed, and a loop between them. One record that people update by hand drifts within a week.
- Whether the serial is the identity. I ask "the tray moved, what happens to its fault history?" and listen for a short answer.
- Whether a mismatch stops allocation. Quietly trusting one side is how a customer is given a rack with a hole in it.
- Whether lot and revision are in the row before the bad batch arrives.
- Whether capacity is derived from state and reported with reasons.

{{< remember >}}
- **Two records and a loop.** Expected from the manifest, observed from discovery, every difference a work item.
- **Serial is the identity, slot is an attribute.** History follows the part.
- **Discovery closes the repair.** A person's "done" closes nothing.
- **Never pick a side silently.** Disagreement means suspect, and no allocation.
- **Group failures by lot and revision.** That is how a bad batch is found early.
{{< /remember >}}

**With AI on the table.** The assistant will write the schema and the weekly query in a minute. I ask what happens on the day discovery itself is wrong, say a BMC firmware that reports a blank serial for one part type. Now a thousand racks disagree with the manifest at once. Tell me what your loop does, and how it tells one bad reader from a thousand bad racks.

## Go deeper

- [Redfish](https://www.dmtf.org/standards/redfish), the standard API that out-of-band discovery reads serials and firmware versions from.
- [Design a Fleet Health Score and Repair Loop](/teach/gpu-ai/design-a-fleet-health-score/), which uses this record to decide what is schedulable.
- [Validate a Rack Before Production](/teach/linux-os/validate-a-rack-before-production/), the checks that compare a new rack with its expected map.
