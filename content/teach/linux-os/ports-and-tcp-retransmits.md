---
title: "Which Process Owns This Port, and Why Are Packets Retransmitting"
date: 2026-11-12T09:00:00-08:00
difficulty: "Easy first half, medium second half"
tags: ["Linux and OS", "Troubleshooting", "Networking", "TCP", "Sockets"]
summary: "Two short network questions that come as a pair. Find the process behind a listening port with ss or lsof, then measure TCP retransmits for the whole host, for one connection and on the wire, and work out where the packets are being lost."
mermaid: true
draft: false
---

## The question

"A service will not start because the port is already in use. Which process has it?" And then: "The application is slow talking to its database. How do you see whether TCP is retransmitting, and what do you do about it?"

## Explain it to a ten-year-old

A block of flats has numbered letterboxes. Only one family can own box 8080. If a new family wants it and it is taken, the caretaker has a list that says who holds each box. That list is `ss`.

Retransmits are about the post itself. Every time you send a letter you wait for a reply slip that says "got it". No slip after a while, and you send the same letter again. A few repeats are normal. A lot means letters are being lost somewhere between the two houses, and you count the repeats to find out how bad it is and on which street.

```mermaid
flowchart TB
  a[Slow connection] --> b["nstat<br/>is the host retransmitting?"]
  b -- no --> z[Not loss<br/>look at the application]
  b -- yes --> c["ss -ti<br/>which connections?"]
  c --> d{One peer or all?}
  d -- all peers --> e["ip -s link, ethtool -S<br/>this host's NIC or cable"]
  d -- one peer --> f[The path or the far end<br/>tcpdump on both sides]
```

## The trick

Measure at three widths, widest first. The host counter tells you whether there is a problem at all. The per-socket view tells you which peer. The packet capture tells you which side lost it. People jump straight to `tcpdump` and drown. Start with one number: retransmitted segments as a share of segments sent.

## The steps

**Part one: who owns the port.**

1. **I run `ss -ltnp`.** The flags: `-l` listening sockets, `-t` TCP, `-n` numbers and not names, `-p` the owning process. Run it as root, or the process column is empty for sockets you do not own.

   ```text
   State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
   LISTEN  0       511     0.0.0.0:8080        0.0.0.0:*          users:(("nginx",pid=1401,fd=6))
   LISTEN  0       4096    127.0.0.1:9000      0.0.0.0:*          users:(("appd",pid=2317,fd=12))
   ```

   I read `Local Address:Port` and `users:`. The address matters as much as the port. `127.0.0.1:9000` only accepts local connections, which is a classic cause of "it works on the host and not from outside". `0.0.0.0` or `[::]` means every address. For UDP, swap `-t` for `-u`.
2. **Or `lsof -nP -iTCP:8080 -sTCP:LISTEN`.** Same answer from the file side: `COMMAND`, `PID`, `USER`, and `NAME` ending in `(LISTEN)`.
3. **Then identify it.** `ps -fp 1401` for the command line, `systemctl status 1401` for the unit that owns that PID. If the owner turns out to be `systemd` itself, the port is held by a `.socket` unit for socket activation.
4. **If nothing is listening and `bind` still fails,** the port may be in the range the kernel hands to outgoing connections (`sysctl net.ipv4.ip_local_port_range`) and is in use as a source port, or an old connection is lingering in `TIME_WAIT` and the server did not set `SO_REUSEADDR`.

For a listening socket, `Recv-Q` is the number of connections waiting to be accepted and `Send-Q` is the backlog limit. `Recv-Q` near `Send-Q` means the application is not calling `accept` fast enough. `nstat -az TcpExtListenOverflows TcpExtListenDrops` counts the connections dropped for it.

**Part two: retransmits.** Limit the harm first if you can: move traffic off the suspect host or path.

5. **I suspect loss, so I run `nstat -az TcpOutSegs TcpRetransSegs`, twice, ten seconds apart.**

   ```text
   #kernel
   TcpOutSegs                      48211930           0.0
   TcpRetransSegs                  812044             0.0
   ```

   With `-a` the counters are totals since boot, so I take the difference between two runs. I expect retransmits to be a small fraction of one percent inside a data centre. More than about one percent hurts. `netstat -s | grep -i retrans` shows the same counter on hosts that still have net-tools, and `sar -n ETCP 1` prints it per second as `retrans/s`.
6. **I suspect one peer, so I run `ss -ti dst 10.0.0.40`.**

   ```text
   ESTAB  0  0  10.0.0.12:44812  10.0.0.40:5432
        cubic wscale:7,7 rto:204 rtt:0.412/0.091 mss:1448 cwnd:4 ssthresh:3 bytes_sent:1820331 bytes_retrans:48210 segs_out:2210 retrans:0/37
   ```

   I read `retrans:0/37` (in flight now, and the total for this connection), `bytes_retrans` against `bytes_sent`, `rtt` (smoothed round trip and its variation, in ms), and `cwnd`. A small congestion window with a growing retransmit total means TCP has backed off because of loss. If every connection shows it, the problem is at this host. If only connections to one address do, it is the path or the far end.
7. **I suspect this host's interface, so I run `ip -s link show dev eth0` and `ethtool -S eth0`.** In the first I read `errors`, `dropped` and `missed` under `RX`. In the second I filter for `crc`, `drop`, `discard` and `err`. Rising CRC errors mean a bad cable, optic or port. `ethtool eth0` shows the negotiated `Speed` and `Duplex`, and a link that came up at a lower speed than its neighbours is a finding. `tc -s qdisc show dev eth0` shows packets `dropped` in the send queue.
8. **I suspect the path, so I capture on both ends.** `tcpdump -ni eth0 -w /tmp/db.pcap host 10.0.0.40 and port 5432`. A retransmit is the same sequence number sent twice. If the sender's capture has the segment and the receiver's does not, the network lost it. If both have it and the receiver did not acknowledge in time, the receiver is slow. `tshark -r /tmp/db.pcap -Y tcp.analysis.retransmission` picks them out for you.
9. **I suspect packet size.** If small requests work and large ones stall, test the path MTU: `ping -M do -s 1472 10.0.0.40` for a 1500 byte path, `-s 8972` for 9000. A jumbo-frame host talking through one hop set to 1500 produces exactly this.

Close in three parts. **Mitigation:** traffic moved off the bad link or host. **Root cause:** a failing optic, an MTU mismatch, a saturated uplink, an overloaded receiver, or a firewall state table that filled up (`dmesg -T` shows `nf_conntrack: table full, dropping packet`). **Durable fix:** alert on the retransmit ratio and on interface error counters per host, and compare each host with its rack neighbours so one bad cable stands out.

## How the facts change

- **"`nstat` is clean but the application is still slow."** Then it is not loss. Read `rtt` in `ss -ti` for latency, and check DNS and the server's own response time.
- **"Only new connections are slow, by exactly one second."** A lost `SYN`, retried after the initial one-second timeout. `nstat -az TcpExtTCPSynRetrans`, and the accept queue on the server.
- **"It only happens at peak."** Congestion or a queue overflowing. Drops in `tc -s qdisc`, the switch port counters, and `TcpExtListenOverflows`.
- **"You cannot run `tcpdump` in production."** The counters are enough to place the fault: per-socket `ss -ti` on both ends and interface statistics.

## In GPU infrastructure

The fast training network on a GPU cluster usually runs RDMA, which has its own counters and does not show up in TCP statistics at all. But checkpoints, dataset reads, the scheduler and every control plane call still ride on TCP, and one marginal optic there makes a job look slow with all GPUs healthy. So the interface error counters in step 7 are the ones I watch fleet-wide, per port, compared against neighbours in the same rack. Loss on a link is rarely sudden. The error count creeps up for days first.

## What I am listening for

- `ss -ltnp` with each flag explained, and the bind address noticed.
- A ratio, not a raw count, for retransmits.
- Widest first: host, then socket, then wire.
- A way to decide which side lost the packet.
- Causes beyond "the network is bad": MTU, accept queue, receiver load.

{{< remember >}}
- **`ss -ltnp`.** Port, bind address and owning PID in one line.
- **`nstat -az TcpRetransSegs TcpOutSegs`.** Take two samples, read the ratio.
- **`ss -ti`.** `retrans`, `rtt` and `cwnd` per connection tell you which peer.
- **`ip -s link` and `ethtool -S`.** CRC errors mean cable or optic.
- **Capture on both ends** to learn who lost the packet.
{{< /remember >}}

**With AI on the table.** An assistant can decode an `ss -ti` line field by field. I ask the part that needs judgement: retransmits are at two percent to one database replica and zero to the other two, and the network team says the path is clean. What do you send them that they cannot argue with?

## Go deeper

- [ss(8)](https://man7.org/linux/man-pages/man8/ss.8.html). The flags and the filter syntax.
- [tcp(7)](https://man7.org/linux/man-pages/man7/tcp.7.html). Socket options, the backlog and the sysctls.
- [tcpdump manual page](https://www.tcpdump.org/manpages/tcpdump.1.html). Filters and output format.
- Related: [What Happens When You Type a URL](/teach/linux-os/what-happens-when-you-type-a-url/) and [RDMA Explained](/teach/gpu-ai/rdma-explained/).
