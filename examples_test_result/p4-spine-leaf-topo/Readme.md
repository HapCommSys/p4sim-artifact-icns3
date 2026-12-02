# Tutorial: Spine-Leaf Load Balancing

This example simulates ECMP (Equal-Cost Multi-Path) load balancing across a spine-leaf data center topology. It corresponds to **Section 5.2** of the paper and produces the data for **Figure 7**.

> **Updated 2026-12.** This page now describes P4sim **v1.0.0**, the version behind the paper. The old page showed a topology, parameters and console output that match neither v1.0.0 nor the current P4sim 2.x. Each correction carries a short **Why** note. For setup and for P4sim 2.x, see the [main README](../../Readme.md#reproducibility-notes-updated-2026-12).

---

## Topology

```
     Path A          Path B
     [ S2 ]          [ S3 ]        ← spine switches
       |  \          /  |
       |    \      /    |
       |      \  /      |
       |       /\       |
       |     /    \     |
     [ S0 ]          [ S1 ]        ← leaf switches
     / | \           / | \
   h0  h1  h2      h3  h4  h5      ← end hosts

   S4 and S5 are each linked to S2 and S3; they carry no traffic.
```

**6 hosts, 6 P4 switches:** leaves S0 and S1, spines S2 and S3, and two extra switches S4 and S5. Traffic goes from h0 to h3, over S2 (Path A) or S3 (Path B). The switch numbers are the same as in the paper's Figure 6; the paper numbers hosts from 1, so its h1 → h4 is h0 → h3 here.

**Link capacities** (from `p4src/load_balance/topo.txt`):
- Host ↔ Leaf: 10 Gbps, 1 ms delay
- Leaf ↔ Spine, and Spine ↔ S4 / S5: 40 Gbps, 0.5 ms delay

> **Why updated (2026-12):** the old diagram called the spines "Spine 4 / 5" and the leaves "Leaf 2 / 3", and counted S4 and S5 as aggregation switches. In the code, the leaves are S0 / S1 and the spines S2 / S3, as in the paper's Figure 6. The link capacities were already correct. (The paper text says 10 Gbps links with a 10 ns delay; the topology file overrides that default for every link.)

---

## Scripts

| File | Description |
|------|-------------|
| [`p4-spine-leaf-topo.cc`](https://github.com/RoboNets-Dresden/p4sim/blob/v1.0.0/examples/p4-spine-leaf-topo.cc) | ns-3 simulation script |
| [`load_balance.p4`](https://github.com/RoboNets-Dresden/p4sim/tree/v1.0.0/examples/p4src/load_balance) | P4 load balancing program |
| `flowtable_0.txt` – `flowtable_5.txt` | Per-switch flow table entries |

> **Why updated (2026-12):** P4sim moved from `HapCommSys/p4sim` to `RoboNets-Dresden/p4sim`, and its `main` branch now holds a rewritten example. The links point to the v1.0.0 tag.

---

## How to Run

Run in the root of the ns-3 tree:

```bash
rm -f throughput_log_1.txt                           # the example appends to this file
./ns3 run p4-spine-leaf-topo                         # 1000 flows x 10 Mbps, 60 s: many hours on a debug build
./ns3 run "p4-spine-leaf-topo --appDataRate=0.1Mbps" # same flows at 1/100 of the rate: 23 min on our debug build
```

### Key parameters (P4sim v1.0.0, edit in the script)

```cpp
double client_stop_time = client_start_time + 60;   // 60 s of traffic (the recorded data cover 40 s)
std::string appDataRate = "10Mbps";                 // per flow; the only load option on the command line (--appDataRate)

// Switch processing rate in packets/s: 1300000 for S0-S3, 1000 for S4 and S5
p4SwitchHelper.SetDeviceAttribute("SwitchRate", UintegerValue(1300000));

uint16_t servPortStart = 9000;   // 1000 UDP flows on ports 9000-9999
uint16_t servPortEnd   = 10000;  // (the loop stops before servPortEnd)

// On/off times are exponential with means 2 s and 1 s. All flows use the same
// random streams, so they switch on and off together.
onTime->SetAttribute("Stream", IntegerValue(servPortStart));
offTime->SetAttribute("Stream", IntegerValue(servPortStart + 1000));
```

The example installs one `PacketSink` (on port 9000); the throughput is measured on the switch ports, not by the sink.

> PCAP capture is off by default. With 1000 flows it would produce very large files.

> **Why updated (2026-12):** the old block showed `client_start_time + 10`, `"1Mbps"`, `SwitchRate` 13000 and ports 9900–10000. These values are in neither v1.0.0 (above) nor P4sim 2.x (100 flows × 1 Mbps × 10 s, ports 9000–9099, `--switchRate` default 100000). With the full v1.0.0 load we estimate more than 8 hours on a debug build, so the reduced rate is listed as well; it gives the same path ratio (see below).

---

## Reading the Output

The simulation prints per-second throughput at four monitoring points. Example from the 2026-12-02 rerun (v1.0.0, `--appDataRate=0.1Mbps`):

```
Time: 5s | Throughput (Mbps) - Switch0(Rx): 100.032, Switch2(Rx): 51.0163, Switch3(Rx): 49.0157, Switch5(Tx): 100.032
```

| Column | Measured at | Meaning |
|--------|-------------|---------|
| `Switch0(Rx)` | S0 port 0, received from h0 | Input traffic at the source leaf |
| `Switch2(Rx)` | S2 port 0, received from S0 | Path A |
| `Switch3(Rx)` | S3 port 0, received from S0 | Path B |
| `Switch5(Tx)` | S1 port 0, sent to h3 | Received traffic at the destination leaf (the variable is called `switch5`, but it is attached to S1) |

The same numbers are appended to `throughput_log_1.txt` in the working directory, one row per second: `<time> <input> <pathA> <pathB> <received>`, in Mbps.

**Load balance check:** `Switch2(Rx) ≈ Switch3(Rx) ≈ Switch0(Rx) / 2`

In the line above (t = 5 s): Path A = 51.02 Mbps, Path B = 49.02 Mbps → ratio ≈ 1.04, a near 50/50 split.

> **Why updated (2026-12):** the old table called `Switch0(Rx)` the destination leaf and `Switch5(Tx)` the source leaf; it is the other way round. The old sample line came from a run with a different load than v1.0.0, so it was replaced with a line from the rerun.

---

## Analyzing Load Balance Ratio

The scripts read `traffic_data.txt` from the current directory. For the recorded data of Figure 7:

```bash
cd raw_result/load_balance
python3 ../../plot/read_and_compute_ratio.py
```

This reads `traffic_data.txt` and prints the Path A / Path B ratio for each time step, then the overall average. A ratio close to 1.0 indicates balanced load distribution. Recorded: 1.0458 (Path A carries 51.13% of the path traffic).

To analyze your own run, copy the log to a separate directory, so that the recorded file stays as it is:

```bash
mkdir -p ~/lb-rerun
cp <ns-3>/throughput_log_1.txt ~/lb-rerun/traffic_data.txt
cd ~/lb-rerun
python3 <artifact>/plot/read_and_compute_ratio.py
```

`<ns-3>` is the root of the ns-3 tree and `<artifact>` the path of this repository. The 2026-12-02 rerun (v1.0.0, 1000 flows × 0.1 Mbps) gave 1.0408 (Path A 51.00%). The ratio depends on how the 5-tuple hash assigns the 1000 flows to the paths, not on the rate.

> **Why updated (2026-12):** the old steps did not say that the scripts read the recorded file and not the new `throughput_log_1.txt`.

---

## Generating Figure 7

```bash
cd raw_result/load_balance          # or the directory with your own traffic_data.txt
python3 ../../plot/throughput_lb.py
# Output: load_balancing.pdf
```

The figure shows:
- Total input and received traffic as line plots
- Per-path (Path A and Path B) traffic as a stacked bar chart
- A dashed reference line at 50% of input (ideal equal split)

---

## Captured Console Output (2026-12-02 rerun)

<details>
<summary>Click to expand the simulation output (abridged)</summary>

P4sim v1.0.0 on ns-3.39, debug build, `--appDataRate=0.1Mbps`. Paths are shortened, and repeated lines are cut (`...`).

```bash
$ ./ns3 run "p4-spine-leaf-topo --appDataRate=0.1Mbps"
*** Reading topology from file: .../load_balance/topo.txt with format: P2PTopo
*** Host number: 6, Switch number: 6
*** Link from host 6 to  switch0 with data rate 10Gbps and delay 1ms
...
*** Link from  switch 0 to  switch 2 with data rate 40Gbps and delay 0.5ms
...

=========== Switch Port Connection Details ===========
Switch 0 (Node ID: 1) has 5 ports:
  - Port 0 (Device ID: 0) connected to h0
  - Port 1 (Device ID: 1) connected to h1
  - Port 2 (Device ID: 2) connected to h2
  - Port 3 (Device ID: 3) connected to s2_0
  - Port 4 (Device ID: 4) connected to s3_0
Switch 1 (Node ID: 5) has 5 ports:
  - Port 0 (Device ID: 0) connected to h3
  - Port 1 (Device ID: 1) connected to h4
  - Port 2 (Device ID: 2) connected to h5
  - Port 3 (Device ID: 3) connected to s2_3
  - Port 4 (Device ID: 4) connected to s3_3
Switch 2 (Node ID: 8) has 4 ports:
  - Port 0 (Device ID: 0) connected to s0_3
  - Port 1 (Device ID: 1) connected to s4_0
  - Port 2 (Device ID: 2) connected to s5_0
  - Port 3 (Device ID: 3) connected to s1_3
Switch 3 (Node ID: 11) has 4 ports:
  - Port 0 (Device ID: 0) connected to s0_4
  - Port 1 (Device ID: 1) connected to s4_1
  - Port 2 (Device ID: 2) connected to s5_1
  - Port 3 (Device ID: 3) connected to s1_4
Switch 4 (Node ID: 9) has 2 ports:
  - Port 0 (Device ID: 0) connected to s2_1
  - Port 1 (Device ID: 1) connected to s3_1
Switch 5 (Node ID: 10) has 2 ports:
  - Port 0 (Device ID: 0) connected to s2_2
  - Port 1 (Device ID: 1) connected to s3_2
...
Running simulation...
P4 switch 1 thrift port: 9090
...
Time: 3s | Throughput (Mbps) - Switch0(Rx): 0, Switch2(Rx): 0, Switch3(Rx): 0, Switch5(Tx): 0
Time: 4s | Throughput (Mbps) - Switch0(Rx): 33.3273, Switch2(Rx): 16.9888, Switch3(Rx): 16.3219, Switch5(Tx): 33.3273
Time: 5s | Throughput (Mbps) - Switch0(Rx): 100.032, Switch2(Rx): 51.0163, Switch3(Rx): 49.0157, Switch5(Tx): 100.032
Time: 6s | Throughput (Mbps) - Switch0(Rx): 108.368, Switch2(Rx): 55.2677, Switch3(Rx): 53.1003, Switch5(Tx): 108.368
Time: 7s | Throughput (Mbps) - Switch0(Rx): 50.016, Switch2(Rx): 25.5082, Switch3(Rx): 24.5078, Switch5(Tx): 50.016
Time: 8s | Throughput (Mbps) - Switch0(Rx): 33.344, Switch2(Rx): 17.0054, Switch3(Rx): 16.3386, Switch5(Tx): 33.344
...
Time: 14s | Throughput (Mbps) - Switch0(Rx): 0, Switch2(Rx): 0, Switch3(Rx): 0, Switch5(Tx): 0
Time: 15s | Throughput (Mbps) - Switch0(Rx): 66.688, Switch2(Rx): 34.0109, Switch3(Rx): 32.6771, Switch5(Tx): 66.688
...
Time: 63s | Throughput (Mbps) - Switch0(Rx): 91.696, Switch2(Rx): 46.765, Switch3(Rx): 44.931, Switch5(Tx): 91.696
Time: 64s | Throughput (Mbps) - Switch0(Rx): 0, Switch2(Rx): 0, Switch3(Rx): 0, Switch5(Tx): 0
...
Time: 72s | Throughput (Mbps) - Switch0(Rx): 0, Switch2(Rx): 0, Switch3(Rx): 0, Switch5(Tx): 0
Simulate Running time: 1368918ms
Total Running time: 1369067ms
Run successfully!
```

The input drops to 0 in some seconds because all flows switch off together. Traffic starts at 3 s and stops at 63 s of simulated time.

</details>

> **Why updated (2026-12):** the old "captured output" (`Simulate Running time: 109972ms`, input around 40–100 Mbps) came from a run whose load matches neither the v1.0.0 nor the 2.x defaults, so it was replaced with the rerun output.

---

## Connection to Paper

| Paper section | Figure | Description |
|--------------|--------|-------------|
| Section 5.2 — Load Balancing | Figure 7 | Per-path throughput showing ~50/50 ECMP distribution |

The paper says that Path B carries slightly more traffic than Path A. In the recorded data, Path A (S2) carries more (A / B = 1.0458); see the [main README](../../Readme.md#differences-between-the-paper-text-and-the-artifact).
