---
title: "NIC and RDMA command cheat sheet"
tagline: "The network card and RDMA commands for a GPU cluster, and the one thing to read in each. Read-only first. Anything that changes state is marked."
icon: "🔌"
date: 2026-11-25T09:00:00-08:00
mermaid: true
weight: 3
draft: false
---

This page is for the moment someone says "the network is slow" or "a link is down" and you have a shell on the node. Every command has one line on what to read. The first sections only look. The last section lists what changes state, so you do not run it by accident on a node with a job on it. `<if>` is the network interface, such as `ens1f0np0`. `<dev>` is the RDMA or PCI device, such as `mlx5_0`. The worked example is [A Link Is Flapping on an RDMA Network](/teach/linux-os/a-link-is-flapping-on-an-rdma-network/).

## Where to start

```mermaid
flowchart TB
  q1{"Is the link up<br/>at full speed?"} -- no --> phy["Physical layer<br/>mlxlink, ethtool -m"]
  q1 -- yes --> q2{"Do RDMA devices<br/>and GIDs exist?"}
  q2 -- no --> drv["Driver and address<br/>rdma link, show_gids"]
  q2 -- yes --> q3{"Are error or pause<br/>counters rising?"}
  q3 -- errors --> phy
  q3 -- pause or discards --> roce["Lossless config<br/>PFC and ECN counters"]
  q3 -- no --> bw["Prove it with traffic<br/>ib_write_bw"]
  style phy fill:#fed7aa,stroke:#ea580c
```

## Link state, vendor neutral (read-only)

```bash
ip -br link show                 # one line per interface: read UP or DOWN
ip -s link show <if>             # read RX and TX errors and dropped
ethtool <if>                     # read Speed and "Link detected: yes"
ethtool -i <if>                  # read driver, firmware-version, bus-info (the PCI address)
rdma link show                   # read state ACTIVE and physical_state LINK_UP, and which netdev
ibstat                           # read State: Active, Physical state: LinkUp, Rate
ibv_devinfo -d <dev>             # read state, active_mtu, link_layer (Ethernet or InfiniBand)
ibv_devices                      # the list of RDMA devices. Empty means no RDMA driver
```

Read `ibstat` as a pair. Down with Polling: no partner, so cable, optic or far port. Initializing with LinkUp, on InfiniBand: the cable is fine and no subnet manager has claimed the port.

## Counters (read-only)

```bash
ethtool -S <if>                                  # every NIC counter. Take two readings and diff them
ethtool -S <if> | grep link_down_events_phy      # how many times the link dropped
ethtool -S <if> | grep -E 'symbol_err|crc_errors|corrected_bits'
                                                 # corrected bits rising is normal. Symbol and CRC errors are not
ethtool -S <if> | grep -E 'discards|out_of_buffer'
                                                 # drops. On a lossless class they should stay flat
rdma statistic show                              # RDMA hardware counters per device and port
rdma resource show                               # read the qp count. Zero during a job means it fell back to TCP
rdma resource show qp                            # one line per queue pair, with the owning process
ls /sys/class/infiniband/<dev>/ports/1/hw_counters/   # the same RDMA counters as files
```

## Mellanox and NVIDIA NIC tools (read-only as written)

```bash
mst status -v                    # maps each card to its PCI address, RDMA device and netdev
mlxlink -d <dev>                 # read State, Physical state, Speed, FEC
mlxlink -d <dev> -c              # adds counters: read Effective Physical Errors and Link Down Counter
mlxlink -d <dev> -m              # adds the module: cable type, vendor, temperature, power
mlxconfig -d <dev> query         # firmware settings. Read LINK_TYPE_P1 and diff the whole output against a healthy node
mlxfwmanager --query             # firmware version on every card. Compare across the rack
mlxcables                        # cable and optic identity: vendor, part number, serial, length (cables must be in the mst device list first)
ibdev2netdev                     # one line per port: RDMA device, port, netdev, Up or Down
```

In `mlxlink -c`, raw errors are before correction and are expected on a fast link. Effective errors are after correction and should be zero. One lane with far more raw errors than its siblings is one bad fibre or pin.

## Optics and error correction (read-only)

```bash
ethtool -m <if>                  # the optic: read receive power and temperature against the thresholds beside them
ethtool --show-fec <if>          # which forward error correction mode is active
```

## Addresses and RoCE (read-only)

```bash
show_gids                        # the GID table: read the index whose type is RoCE v2 and has your IP
ip addr show <if>                # no IP on the port means no RoCE v2 GID
ip link show <if>                # read mtu. Both ends and the switch must agree
mlnx_qos -i <if>                 # read the trust state and the PFC enabled row
ethtool -S <if> | grep -E 'prio[0-7]_pause'
                                 # rx pause rising: the switch is pausing you. tx pause rising: you are the slow one
ethtool -a <if>                  # global pause settings, separate from per-priority PFC
cat /sys/class/infiniband/<dev>/ports/1/hw_counters/np_ecn_marked_roce_packets
                                 # packets that arrived with an ECN congestion mark
cat /sys/class/infiniband/<dev>/ports/1/hw_counters/np_cnp_sent
cat /sys/class/infiniband/<dev>/ports/1/hw_counters/rp_cnp_handled
                                 # congestion notifications sent and handled. Rising means ECN is working
cat /sys/class/infiniband/<dev>/ports/1/hw_counters/out_of_sequence
                                 # rising means packets are really being lost
```

Read the RoCE counters in order. Congestion marks with no sequence errors: busy and coping. Sequence errors or ack timeouts: loss, so the lossless setup is wrong somewhere. Receiver-not-ready errors: the application on the far side, not the wire.

## InfiniBand fabric (read-only as written)

```bash
ibstat                           # local ports: State, Physical state, Rate, Base lid, SM lid
sminfo                           # which subnet manager is master. No answer is the finding
iblinkinfo                       # every link in the fabric with width and speed. Look for links below full
perfquery                        # local port counters: SymbolErrorCounter, LinkDownedCounter
perfquery -x <lid> <port>        # extended counters for any port, including a switch port at the far end
ibdiagnet                        # whole-fabric check. Read the summary of errors and warnings at the end
```

`SymbolErrorCounter` points at the local cable. `LinkErrorRecoveryCounter` is a marginal link retraining. `LinkDownedCounter` is real flaps. `PortRcvRemotePhysicalErrors` means the damage is upstream and this link is only passing it on.

## Prove it with traffic (active tests)

These send real traffic at full rate. Do not run them on a link a job is using.

```bash
ib_write_bw -d <dev> --report_gbits              # on the server. It waits for a client
ib_write_bw -d <dev> --report_gbits <server>     # on the client. Read "BW average" against line rate
ib_send_lat -d <dev>                             # server side of the latency test
ib_send_lat -d <dev> <server>                    # client. Read typical and 99th percentile latency
```

Both ends need the same options. On RoCE add `-x <gid-index>` to pick the RoCE v2 entry from `show_gids`. A peak far above the average means the stream keeps stalling.

## Commands that change state

Know these so you can recognise them. Do not run them on a production node without a drain.

```bash
mst start                        # CHANGES STATE: loads the tool's kernel modules and creates device nodes
mlxconfig -d <dev> set KEY=VAL   # CHANGES STATE: writes firmware config. Takes effect after a reset or reboot
mlxconfig -d <dev> reset         # CHANGES STATE: firmware config back to defaults
mlxfwmanager                     # read-only with --query. With its update options it burns firmware
mlxlink                          # read-only as shown above. Its options that set port state, speed or FEC, or clear counters, are not
mlnx_qos -i <if>                 # read-only with only -i. With any other option it changes trust or PFC, and does not survive a reboot
perfquery -r                     # CHANGES STATE: reads the counters and then resets them
ethtool -s <if> ...              # CHANGES STATE: sets speed, duplex, autonegotiation
ethtool -r <if>                  # CHANGES STATE: restarts negotiation. The link drops
ip link set <if> down            # CHANGES STATE: takes the interface down
ip link set <if> mtu 9000        # CHANGES STATE: changes the MTU
```

## Gotchas

1. **One reading is not evidence.** Counters count since the driver loaded. Read, wait, read again, and use the difference.
2. **Clearing counters destroys evidence.** Save the output to a file before anything that resets, including a driver reload.
3. **A link has two ends.** Clean counters on the host say nothing about the switch port. Read the far end.
4. **Corrected errors are normal.** Forward error correction exists to fix them. Chase the errors that got through.
5. **MTU mismatch passes small messages and stalls large ones.** It looks like an application bug.
6. **RoCE v2 needs an IP address on the port.** No IP, no v2 GID, no connection.
7. **Trust and PFC set by hand do not survive a reboot.** "It worked yesterday" is a real failure mode.
8. **A replaced card arrives with factory settings.** Compare `mlxconfig query` with a neighbour after every repair.
9. **Zero queue pairs during a job means TCP fallback.** The job runs, slowly, and nothing errors.
10. **The lossless priority is site-specific.** Priority 3 is common. Check yours before reading the `prio` counters.

{{< remember >}}
- **Look before you touch.** Everything above the last section is read-only.
- **Two readings and a difference.** Counters are totals, faults are rates.
- **Effective errors and link-down counts are the fault.** Corrected errors are the design working.
- **Pause direction tells you who is slow.** Received pause blames downstream, sent pause blames you.
- **Compare with a healthy neighbour.** Same command, two nodes, find the difference.
{{< /remember >}}

## Go deeper

- [GPU and RDMA cluster debugging on Linux](/posts/gpu-rdma-cluster-debugging-on-linux/). My longer post, with sample output for most of these commands.
- [mlx5 ethtool counters](https://docs.kernel.org/networking/device_drivers/ethernet/mellanox/mlx5/counters.html). The kernel's definition of each counter name.
- [ethtool(8)](https://man7.org/linux/man-pages/man8/ethtool.8.html) and [rdma(8)](https://man7.org/linux/man-pages/man8/rdma.8.html). The man pages for the two vendor-neutral tools.
- [RDMA Explained](/teach/gpu-ai/rdma-explained/). What all of this is for.
