# Tutorial: IPv4 Forwarding with PSA Architecture

This example demonstrates IPv4 forwarding through a P4 switch using the **PSA (Portable Switch Architecture)**. The topology and traffic pattern are identical to the V1model forwarding example, making it easy to compare the two P4 architectures side-by-side.

---

## Topology

```
[ Host 0 (10.1.1.1) ] ──── [ P4 Switch (PSA) ] ──── [ Host 1 (10.1.1.2) ]
```

- 2 hosts, 1 P4 switch
- Link type: CSMA
- Traffic: UDP OnOff from Host 0 → Host 1

---

## Scripts

| File | Description |
|------|-------------|
| [`p4-psa-ipv4-forwarding.cc`](https://github.com/RoboNets-Dresden/p4sim/blob/v1.0.0/examples/p4-psa-ipv4-forwarding.cc) | ns-3 simulation script |
| [`simple_psa.p4`](https://github.com/RoboNets-Dresden/p4sim/tree/v1.0.0/examples/p4src/simple_psa) | P4 program (PSA architecture) |

> **Why updated (2026-12):** P4sim moved from `HapCommSys/p4sim` to `RoboNets-Dresden/p4sim`, and its `main` branch is now P4sim 2.x. The links point to v1.0.0, the version behind the paper.

> Note: Unlike the V1model example, the PSA switch loads the flow table entries from within the JSON pipeline configuration rather than a separate `flowtable_X.txt` file.

---

## How to Run

```bash
./ns3 run p4-psa-ipv4-forwarding
```

---

## Captured Output

```bash
(p4dev-python-venv) p4@p4:~/workdir/ns-3-dev-git$ ./ns3 run p4-psa-ipv4-forwarding
*** Reading topology from file: .../simple_psa/topo.txt with format: CsmaTopo
*** Host number: 2, Switch number: 1
Node IP and MAC addresses:
Node 0: IP = 10.1.1.1, MAC = 00:00:00:00:00:01
Node 1: IP = 10.1.1.2, MAC = 00:00:00:00:00:03
Using P4switch model
*** P4 switch configuration: .../simple_psa/simple_psa.json,
Running simulation...
P4 switch 1 thrift port: 9090
Simulate Running time: 873ms
Total Running time: 911ms
Run successfully!
client_start_time: 3.02667  client_stop_time: 5.99733
sink_start_time:   3.03001  sink_stop_time:   5.99801
======================================
Final Simulation Results:
Total Transmitted Bytes: 1114000 bytes in time 2.97067
Total Received Bytes:    1113000 bytes in time 2.968
Final Transmitted Throughput: 3 Mbps
Final Received Throughput:    3 Mbps
======================================
```

---

## Comparison: PSA vs V1model

| Metric | V1model | PSA |
|--------|---------|-----|
| Simulate Running time | 1834 ms | 873 ms |
| TX Throughput | 3 Mbps | 3 Mbps |
| RX Throughput | 3 Mbps | 3 Mbps |
| Packet loss | ~1 packet | ~1 packet |

Both architectures achieve the same forwarding correctness. The PSA run is faster in wall-clock time for this small scenario.

> **Why updated (2026-12):** the old text added "The difference grows at higher bandwidth — see Figure 5 in the paper". Figure 5 compares P4sim (V1model) with the ns-3 bridge; it has no PSA data. In the 2026-12-02 rerun (v1.0.0, ns-3.39) the PSA example also sent 3 Mbps, with a run time of 413 / 442 ms (simulate / total).

---

## PCAP Files (in this directory)

| File | Interface | Description |
|------|-----------|-------------|
| `p4-psa-ipv4-forwarding-0-0.pcap` | Host 0 NIC | All packets sent by Host 0 |
| `p4-psa-ipv4-forwarding-1-0.pcap` | Switch port 0 | Packets entering the switch |
| `p4-psa-ipv4-forwarding-1-1.pcap` | Switch port 1 | Packets leaving the switch |
| `p4-psa-ipv4-forwarding-2-0.pcap` | Host 1 NIC | All packets received by Host 1 |

> **Note (2026-12):** these four files are byte-identical copies of `raw_result/pcap_ipv4_forwarding/p4-ipv4-forwarding-test-*.pcap`, which come from the January 2025 V1model test program, not from the PSA example. They show the same kind of traffic (about 3 Mbps of 1000-byte UDP packets from Host 0 to Host 1). To get PSA PCAPs, run the example yourself.
