# P4sim Artifact: Simulating Programmable Switches in ns-3

This repository contains the artifact for the paper:

**"P4sim: Simulating programmable switches in ns-3"**
Accepted at the *2025 International Conference on ns-3 (ICNS3)*.

![Large-Scale Network Simulation with P4 Switch (Fat-tree K=6)](./examples_test_result/p4-fat-tree/Fattree_topo.svg)

> [!IMPORTANT]
> **Updated 2026-12.** The paper corresponds to **P4sim v1.0.0**. P4sim has changed a lot since then (the `main` branch is now P4sim 2.x), and its repository moved from `HapCommSys/p4sim` to [RoboNets-Dresden/p4sim](https://github.com/RoboNets-Dresden/p4sim). To reproduce the paper, pin P4sim to v1.0.0 as shown in [Requirements and Environment Setup](#requirements-and-environment-setup). [Reproducibility notes (updated 2026-12)](#reproducibility-notes-updated-2026-12) explains what changed in this README and why.

---

## Table of Contents

1. [Reproducibility notes (updated 2026-12)](#reproducibility-notes-updated-2026-12)
   - [Why this README changed](#why-this-readme-changed)
   - [What the 2026-12-02 rerun confirmed](#what-the-2026-12-02-rerun-confirmed)
   - [Differences between the paper text and the artifact](#differences-between-the-paper-text-and-the-artifact)
2. [Overview](#overview)
3. [Repository Structure](#repository-structure)
4. [Requirements and Environment Setup](#requirements-and-environment-setup)
5. [Quick Start — Your First P4sim Simulation](#quick-start--your-first-p4sim-simulation)
6. [Example Tutorials](#example-tutorials)
   - [1. IPv4 Forwarding (V1model)](#1-ipv4-forwarding-v1model)
   - [2. IPv4 Forwarding (PSA)](#2-ipv4-forwarding-psa)
   - [3. Basic Example — Multi-Switch Topology](#3-basic-example--multi-switch-topology)
   - [4. Basic Tunnel — Custom Header Forwarding](#4-basic-tunnel--custom-header-forwarding)
   - [5. Stateful Firewall](#5-stateful-firewall)
   - [6. Spine-Leaf Load Balancing](#6-spine-leaf-load-balancing)
   - [7. Fat-Tree Large-Scale Network](#7-fat-tree-large-scale-network)
7. [Reproducing Paper Results](#reproducing-paper-results)
   - [Section 5.1 — IPv4 Forwarding Throughput](#section-51--ipv4-forwarding-throughput)
   - [Section 5.2 — Load Balancing in Spine-Leaf](#section-52--load-balancing-in-spine-leaf)
   - [Section 5.3 — Custom Header Tunnel](#section-53--custom-header-tunnel)
8. [QoS Example: Priority Queue Test (not a paper figure)](#qos-example-priority-queue-test-not-a-paper-figure)
9. [Generating Paper Figures](#generating-paper-figures)
10. [Using P4sim 2.x (main)](#using-p4sim-2x-main)
11. [References](#references)

---

## Reproducibility notes (updated 2026-12)

This section was added on 2026-12-02. The original README assumed that a fresh clone of P4sim behaves like the version used for the paper. That is no longer true, so we reran every experiment and updated the instructions. Each changed instruction below carries a short **Why** note.

### Why this README changed

1. **P4sim kept developing.**
   - The paper and the outputs in `examples_test_result/` correspond to **P4sim v1.0.0** (tagged 2025-06-16; the outputs were committed here on 2025-06-04 to 06-12).
   - The P4sim `main` branch is now **P4sim 2.x** (v2.0.0 on 2026-11-20, v2.1.0 on 2026-11-28), more than 300 commits later. The examples were rewritten and the switch model changed (event-driven traffic manager; `SwitchRate` now limits the ingress pipeline).
   - The old README cloned P4sim without a version, so a new clone gets 2.x and different results. For example, the queue test no longer congests, and the fat-tree run takes 0.5 s instead of 55 s.
   - **The setup now pins P4sim to v1.0.0** (commit `70840f0`, see [Requirements and Environment Setup](#requirements-and-environment-setup)). For 2.x, see [Using P4sim 2.x (main)](#using-p4sim-2x-main).
2. **P4sim moved to RoboNets-Dresden.**
   - The repository moved from `HapCommSys/p4sim` to [RoboNets-Dresden/p4sim](https://github.com/RoboNets-Dresden/p4sim). GitHub redirects the old links, but `blob/main/...` links now show 2.x code.
   - Two old links no longer show what this artifact describes: `logs/header_custom.log` was removed from `main`, and the line numbers in `model/p4-switch-net-device.cc` moved.
   - **All P4sim links now point to the `v1.0.0` tag at the new address.** Links to this artifact repository are unchanged.
3. **Some commands and statements did not match the code.**
   - Commands that failed or did not do what they claimed: the fat-tree command, the Figure 4 sweep, and running `throughput_lb.py` from `plot/`.
   - Statements that did not match the code: default values, ports and load of the spine-leaf example, the "Figure 6" label of the queue test, and the outputs of the queue-test script.
   - They are corrected in place.

### What the 2026-12-02 rerun confirmed

**Rerun setup:**
- P4sim v1.0.0 with the two build notes from [Requirements and Environment Setup](#requirements-and-environment-setup), on ns-3.39, debug build.
- BMv2 `simple_switch` 1.15.8, p4c 1.2.5, GCC 15.2, CMake 4.2.3, on WSL2 Ubuntu on an AMD Ryzen 7 PRO 7840U laptop.
- One run per point; the paper averages 10 runs.
- The paper does not state its hardware, so compare ratios, not absolute run times.

| Result | Reproduced | Rerun vs. this artifact |
|---|---|---|
| Quick Start (`p4-v1model-ipv4-forwarding`) | Exactly | 1114000 / 1113000 bytes sent / received, as in the captured output |
| Queue test (`p4-queue-test`) | Exactly | All 4 PCAPs byte-identical (SHA-1). Flow 3 max latency 3.076 s, 325 pps received |
| Tunnel (Sec. 5.3, Fig. 8) | Exactly (packets) | Same packet counts and bytes in all 12 PCAPs; timestamps 1.5–2.8 ms later on average |
| Fat tree k=6 | Yes | Runs and writes 324 PCAP files; 54.4 s total run time (README: ~55 s) |
| Fig. 4, 1 Gbps point | Yes | 945.18 Mbps (recorded: 945.205 Mbps, 0.003% more) |
| Fig. 4, other points | In shape | Linear up to the link rate, but only with the `SwitchRate` override. The 10 Gbps point needs a source edit and gives 9445 Mbps (recorded: 9558 P4sim / 9467 ns-3) |
| Fig. 5 | In shape | P4sim / ns-3 simulate-time ratio: 2.8–2.9× at 100–1000 Mbps and 2.76× at 10 Gbps (recorded: 2.8–3.1×). At low rates the total-time ratio, which Figure 5 plots, is much smaller (16× instead of 60× at 1 Mbps), because the ~5 s start-up of the January 2025 program is gone |
| Fig. 7 | In shape | Not rerun at the full 10 Gbps load (estimated > 8 h on a debug build). With 1000 flows × 0.1 Mbps: Path A / B ratio 1.041, Path A share 51.00% (recorded: 1.046, 51.13%), and the same synchronized on/off pattern |

**Where the plotted data come from:**
- **Figures 4 and 5** were recorded in January 2025 with an earlier test program, `p4-ipv4-forwarding-test`, on **ns-3.35** (waf). The logs in `raw_result/print_ipv4_forwarding/` show this. In v1.0.0 that program sits in `deprecated/` and is not built; `p4-v1model-ipv4-forwarding` replaces it. The plot scripts contain the numbers from those logs; they do not read new runs.
- **Figure 7** (`raw_result/load_balance/traffic_data.txt`, 41 rows = 40 s) comes from a commit before v1.0.0 with the same load. v1.0.0 sends for 60 s.
- The PCAPs in `examples_test_result/p4-psa-ipv4-forwarding/` are byte-identical copies of `raw_result/pcap_ipv4_forwarding/p4-ipv4-forwarding-test-*.pcap` (the January 2025 program), not output of the PSA example.

### Differences between the paper text and the artifact

The paper cannot be changed. Where its text differs from its own data or code, the artifact (the P4sim v1.0.0 code and the recorded data) is the reference.

| Paper | Artifact (P4sim v1.0.0 code, recorded data) |
|---|---|
| Sec. 5.1: Figure 5 compares run times "for a fixed 1-second simulation run" | `p4-v1model-ipv4-forwarding` sends for about 3 s of simulated time (3.03–6.00 s) |
| Sec. 5.2: links at 10 Gbps with a channel delay of 10 ns | `p4src/load_balance/topo.txt` sets host links to 10 Gbps / 1 ms and switch links to 40 Gbps / 0.5 ms, as the 10G / 40G labels in the paper's Figure 6 show. 10 Gbps / 10 ns is only the example's default, which the topology file overrides for every link |
| Sec. 5.2: traffic from 0 to 40 s | `traffic_data.txt` covers 40 s; the v1.0.0 code sends for 60 s |
| Sec. 5.2: "Path B consistently carries slightly more traffic than Path A", ratio 1.0458 | In `traffic_data.txt`, Path A (column 3, spine S2) carries more: A / B = 1.0458, Path A share 51.13% |
| Sec. 5.3: tunnel traffic at 10 Mbps (1250 pps), normal traffic at 40 Mbps (5000 pps) | The code sends 1 Mbps (125 pps) and 4 Mbps (500 pps). The 1 : 4 ratio and the paths match the paper |
| Figure 6 is the spine-leaf topology | The old README called the queue test "Figure 6". The queue test is not in the paper; this README now calls it a QoS example |

---

## Overview

P4sim is a P4-programmable switch simulation module for ns-3. It allows users to:

- Write P4 programs that run inside ns-3 switches using the BMv2 behavioral model
- Simulate programmable network functions (forwarding, tunneling, firewalling, load balancing, QoS) in a controlled environment
- Compare the behavior and performance of P4-programmed switches against standard ns-3 bridge devices and real Mininet/BMv2 deployments

This artifact provides everything needed to reproduce the key results and figures from the paper.

---

## Repository Structure

```
.
├── Readme.md                        ← This file
├── figures/                         ← Final paper figures (PDF)
│   ├── load_balancing.pdf
│   ├── load-balancer.drawio.pdf
│   ├── network_simulation_time.pdf
│   ├── network_simulation_time_comparison.pdf
│   └── network_throughput_comparison.pdf
├── pdf
│   └── p4sim_icns3.pdf              ← Full paper PDF
├── plot/                            ← Python scripts to regenerate figures
│   ├── Readme.md
│   ├── ipv4_forwarding_v1.py        ← Figure 4: throughput comparison
│   ├── ipv4_forwarding_v2.py        ← Figure 4: alternate style (deprecated)
│   ├── ipv4_time_usage.py           ← Figure 5: simulation time (uniform axis)
│   ├── ipv4_time_usage_v1.py        ← Figure 5: simulation time (broken axis, used in paper)
│   ├── read_and_compute_ratio.py    ← Helper: compute path traffic ratio
│   └── throughput_lb.py             ← Figure 7: load balancing throughput
├── raw_result/                      ← Raw data for Figures 4, 5 and 7
│   ├── load_balance/
│   │   └── traffic_data.txt         ← Figure 7
│   ├── pcap_ipv4_forwarding/        ← PCAPs of the January 2025 test program
│   └── print_ipv4_forwarding/       ← Figures 4 and 5 (January 2025, ns-3.35)
│       ├── Readme.md
│       ├── ipv4_forward_throughput_mininet_bmv2
│       ├── ipv4_forward_throughput_mininet_bmv2_summary
│       ├── ipv4_forward_throughput_ns3
│       └── ipv4_forward_throughput_p4sim
└── examples_test_result/            ← Captured outputs and PCAPs per example
    ├── p4-basic-example/
    ├── p4-basic-tunnel/
    ├── p4-calc/                     ← Added 2026-03; needs P4sim 2.x
    ├── p4-fat-tree/
    ├── p4-firewall/
    ├── p4-psa-ipv4-forwarding/
    ├── p4-queue-test/               ← Priority queue experiment (QoS example)
    ├── p4-spine-leaf-topo/
    └── p4-v1model-ipv4-forwarding/
```

> **Why updated (2026-12):** the old tree labelled both time-usage scripts as Figure 4 (they draw Figure 5), did not mention Figure 7 data, and did not list `p4-calc`.

All simulation scripts live in the [P4sim repository (v1.0.0)](https://github.com/RoboNets-Dresden/p4sim/tree/v1.0.0) under `examples/`. P4 programs live under `examples/p4src/`.

---

## Requirements and Environment Setup

**Tested configurations:**
- The outputs in `examples_test_result/` were captured with P4sim v1.0.0 on **ns-3.39** (their binaries are named `ns3.39-…-debug`).
- The Figure 4 and 5 data were recorded on **ns-3.35** (waf) in January 2025 (see [What the 2026-12-02 rerun confirmed](#what-the-2026-12-02-rerun-confirmed)).
- Rerun on 2026-12-02: P4sim v1.0.0 (`70840f0`) on ns-3.39 with GCC 15.2 and CMake 4.2.3.
- P4sim 2.x supports ns-3.39 to 3.49; see [Using P4sim 2.x (main)](#using-p4sim-2x-main).

> **Why updated (2026-12):** the old list said "ns-3 3.36 – 3.39 (used in this paper)", but the Figure 4 and 5 data come from ns-3.35.

### Option A: Virtual Machine (Recommended for reproducibility)

A pre-configured VM image with all dependencies installed is available. Follow the setup guide of P4sim v1.0.0:

[P4Sim: NS-3-Based P4 Simulation Environment (v1.0.0)](https://github.com/RoboNets-Dresden/p4sim/blob/v1.0.0/doc/vm-env.md)

In the VM, ns-3 lives in `~/workdir/ns-3-dev-git`, which is the path that P4sim v1.0.0 expects. Check that `contrib/p4sim` is at v1.0.0 (`git -C contrib/p4sim describe --tags`), or replace it as in Option B.

> **Why updated (2026-12):** the old link pointed to `doc/vm-env.md` on `main`, which now only says that the guide moved to `installation.md` (for 2.x). The v1.0.0 guide is the one that matches the paper.

### Option B: Native Ubuntu Deployment

**1. Dependencies.** P4sim links against BMv2 (`simple_switch`) and needs the `p4c` compiler. Install both as described in the [v1.0.0 setup guide](https://github.com/RoboNets-Dresden/p4sim/blob/v1.0.0/doc/vm-env.md). The 2026-12-02 rerun used BMv2 1.15.8 and p4c 1.2.5 in `/usr/local`, installed for P4sim 2.x on the same machine; v1.0.0 built against them and did not need its own BMv2 build. In addition:

```bash
# System packages
sudo apt-get update
sudo apt-get install -y build-essential git cmake python3 python3-pip \
  libboost-all-dev libgmp-dev libpcap-dev pkg-config

# Python packages for the plot scripts
pip install numpy matplotlib pandas dpkt brokenaxes
```

> **Why updated (2026-12):** `pandas` was missing; the queue-test script `plot_3_0.py` imports it. The note on BMv2 and p4c was added because the apt list does not install them.

**2. Clone P4sim v1.0.0 and build.** Run these commands in the root of your ns-3.39 tree:

```bash
git clone https://github.com/RoboNets-Dresden/p4sim.git contrib/p4sim
git -C contrib/p4sim checkout 70840f0    # v1.0.0 + a66207d (fat-tree examples link libcsma)

# Only if your ns-3 tree is not /home/p4/workdir/ns-3-dev-git (the paper's VM):
sed -i "s#/home/p4/workdir/ns-3-dev-git#$PWD#g" contrib/p4sim/examples/*.cc contrib/p4sim/test/*.cc

./ns3 configure --build-profile=debug --enable-examples --disable-werror \
  --enable-modules="p4sim;nix-vector-routing;csma;flow-monitor"
./ns3 build
```

Build notes:
- **Version.** `70840f0` is the tag `v1.0.0` plus commit `a66207d` (2025-06-17), which only adds `${libcsma}` to two lines of `examples/CMakeLists.txt`. With the plain tag, `p4-topo-fattree` and `topo-fattree` fail to link (`undefined reference to vtable for ns3::CsmaHelper`). If you prefer the tag (`git -C contrib/p4sim checkout v1.0.0`), add `${libcsma}` to the libraries of these two examples yourself.
  **Why:** the old command cloned without a version and therefore gets P4sim 2.x, whose results differ from the paper.
- **Hard-coded paths.** In v1.0.0 the examples read their P4 programs, flow tables and topology files from `/home/p4/workdir/ns-3-dev-git/contrib/p4sim/...`, the path in the paper's VM. The `sed` line rewrites this path to your ns-3 tree; run it from the ns-3 root.
  **Why:** outside the VM the examples cannot find these files. (P4sim 2.x finds them on its own.)
- **Modules.** `--enable-modules` keeps the build short. The list must contain `csma` (otherwise `csma-helper.h` is not found) and `flow-monitor` (otherwise `p4-spine-leaf-topo` is not built).
- **Build profile.** The captured outputs come from debug builds, and the run times in this README too. An optimized build is faster, so compare ratios, not absolute times.
- The rerun used exactly this `configure` line (plus `--enable-tests`, which the examples do not need).

> **Why updated (2026-12):** the old clone URL pointed to `HapCommSys/p4sim` without a version, and the build steps missed the path fix and the module list. The old link to the "full setup instructions" pointed to the `main` branch; it now points to v1.0.0 (above).

---

## Quick Start — Your First P4sim Simulation

The simplest way to verify your setup is to run the basic IPv4 forwarding example. It uses a single P4 switch connecting two hosts.

```bash
cd ~/workdir/ns-3-dev-git    # the root of your ns-3 tree
./ns3 run p4-v1model-ipv4-forwarding
```

Expected output (abridged):

```
*** Host number: 2, Switch number: 1
Running simulation...
P4 switch 1 thrift port: 9090
Simulate Running time: 1834ms
Total Running time: 1872ms
Run successfully!
======================================
Final Simulation Results:
Total Transmitted Bytes: 1114000 bytes in time 2.97067
Total Received Bytes: 1113000 bytes in time 2.968
Final Transmitted Throughput: 3 Mbps
Final Received Throughput: 3 Mbps
======================================
```

If you see `Run successfully!` and matching TX/RX throughput, your environment is working correctly. See the [full example documentation](examples_test_result/p4-v1model-ipv4-forwarding/Readme.md).

> **Updated 2026-12:** with P4sim v1.0.0 the byte counts are reproduced exactly (`1114000` / `1113000`). The run times depend on the machine (1496 / 1527 ms in the 2026-12-02 rerun). P4sim 2.x prints a different summary that ends with `[PASS] received 1124000 of 1124000 bytes`.
> **Why:** a reader who cloned 2.x could otherwise think the setup is broken.

---

## Example Tutorials

The table below lists all available examples. Each has a dedicated subdirectory in `examples_test_result/` with captured console output, PCAP files, and detailed notes.

| Example | Architecture | What it demonstrates | Result dir |
|---------|-------------|---------------------|------------|
| `p4-v1model-ipv4-forwarding` | V1model | Minimal IPv4 forwarding benchmark | [link](examples_test_result/p4-v1model-ipv4-forwarding/) |
| `p4-psa-ipv4-forwarding` | PSA | Same forwarding using PSA architecture | [link](examples_test_result/p4-psa-ipv4-forwarding/) |
| `p4-basic-example` | V1model | IPv4 forwarding + ARP, 4-switch mesh | [link](examples_test_result/p4-basic-example/) |
| `p4-basic-tunnel` | V1model | Custom tunnel header over 3-switch topology | [link](examples_test_result/p4-basic-tunnel/) |
| `p4-firewall` | V1model | Stateful firewall using a Bloom filter | [link](examples_test_result/p4-firewall/) |
| `p4-spine-leaf-topo` | V1model | ECMP load balancing in spine-leaf | [link](examples_test_result/p4-spine-leaf-topo/) |
| `p4-topo-fattree` | V1model | Fat-tree k=6 (45 switches, 54 hosts) | [link](examples_test_result/p4-fat-tree/) |
| `p4-queue-test` | V1model | Priority queue scheduling (QoS example, not a paper figure) | [link](examples_test_result/p4-queue-test/) |
| `p4-calc` | V1model | In-network calculator; **needs P4sim 2.x** (added to this artifact in 2026-03) | [link](examples_test_result/p4-calc/) |

> **Why updated (2026-12):** the queue test is not Figure 6 of the paper (see [Differences](#differences-between-the-paper-text-and-the-artifact)), and `p4-calc` was missing from the table. `p4-calc` does not exist in v1.0.0.

---

### 1. IPv4 Forwarding (V1model)

**What it tests:** End-to-end forwarding of UDP traffic through a single P4 switch using the V1model architecture. This is the baseline for the throughput and timing benchmarks in the paper.

**Topology:**
```
[ Host 0 ] ── [ P4 Switch (V1model) ] ── [ Host 1 ]
```

**Run:**
```bash
./ns3 run p4-v1model-ipv4-forwarding
```

**With options:**
```bash
./ns3 run "p4-v1model-ipv4-forwarding --model=0 --pktSize=1000 --appDataRate=10Mbps --pcap=true"
```

| Parameter | Default | Description |
|-----------|---------|-------------|
| `model` | `0` | `0` = P4 switch, `1` = ns-3 bridge |
| `pktSize` | `1000` | Packet size in bytes |
| `appDataRate` | `3Mbps` | Application sending rate |
| `pcap` | `true` | Enable PCAP capture |
| `runnum` | `1` | Run index (for scripted loops) |
| `--ns3::P4SwitchNetDevice::SwitchRate` | `1000` | Global ns-3 attribute: packets per second the P4 switch processes. 1000 pps caps the throughput at 8 Mbps with 1000-byte packets |

Switch between `--model=0` (P4 switch) and `--model=1` (ns-3 bridge) to reproduce the comparison data for Figures 4 and 5.

> **Why updated (2026-12):** the old table gave `1Mbps` and `false` as defaults; the v1.0.0 code uses `3Mbps` and `true` (the Quick Start output also shows 3 Mbps). The `SwitchRate` row was added because the default limits every rate above 8 Mbps (see [Section 5.1](#section-51--ipv4-forwarding-throughput)). In v1.0.0 the PCAP files of this example are named `p4-psa-ipv4-forwarding-*.pcap` (a naming slip in the example).

See [examples_test_result/p4-v1model-ipv4-forwarding/Readme.md](examples_test_result/p4-v1model-ipv4-forwarding/Readme.md) for full output.

---

### 2. IPv4 Forwarding (PSA)

**What it tests:** The same minimal forwarding scenario, but with the PSA (Portable Switch Architecture) instead of V1model. Validates that p4sim supports multiple P4 architecture targets.

**Topology:** identical to V1model example above.

**Run:**
```bash
./ns3 run p4-psa-ipv4-forwarding
```

Expected throughput: ~3 Mbps TX and RX, confirming the P4 PSA pipeline processes packets correctly.

See [examples_test_result/p4-psa-ipv4-forwarding/Readme.md](examples_test_result/p4-psa-ipv4-forwarding/Readme.md).

---

### 3. Basic Example — Multi-Switch Topology

**What it tests:** IPv4 forwarding with ARP support across a 4-switch mesh connecting 4 hosts. Based on the [p4lang/tutorials basic exercise](https://github.com/p4lang/tutorials/tree/master/exercises/basic).

**Topology:**
```
        ┌──────────┐              ┌──────────┐
        │ Switch 2 \            / │ Switch 3 │
        └─────┬────┘  \      /   └──────┬───┘
              │          \  /           │
        ┌─────┴────┐   /    \    ┌──────┴───┐
        │ Switch 0 /          \  │ Switch 1 │
        └─────┬────┘             └──────┬───┘
              │  \              /       │
         [ h0 ] [ h1 ]       [ h2 ] [ h3 ]

```

**Run:**
```bash
./ns3 run p4-basic-example
```

All 4 hosts can communicate through 4 P4 switches. Final throughput should be ~3 Mbps with minimal packet loss.

See [examples_test_result/p4-basic-example/Readme.md](examples_test_result/p4-basic-example/Readme.md).

---

### 4. Basic Tunnel — Custom Header Forwarding

**What it tests:** Custom tunnel header insertion at the host and P4-based routing using a non-standard field (`dst_id`) instead of the IP destination address. Demonstrates p4sim's ability to simulate novel packet formats. Based on [p4lang/tutorials basic_tunnel](https://github.com/p4lang/tutorials/tree/master/exercises/basic_tunnel).

**Topology:**
```
[ h0 ] ── [ Switch 0 ] ── [ Switch 1 ] ──── [ h1 ]
                    \                  /
                     ── [ Switch 2 ] ──
```

Two flows run concurrently from h0 to h1:
- **Tunnel flow** (custom header, port 12000, 1 Mbps; routed via the short path: Switch 0 → Switch 1)
- **Normal UDP flow** (standard IPv4, port 1301, 4 Mbps; routed via the long path: Switch 0 → Switch 2 → Switch 1)

**Run:**
```bash
./ns3 run p4-basic-tunnel
# Or with options:
./ns3 run "p4-basic-tunnel --pktSize=1000 --pcap=true"
```

**What to check in the PCAP:** Open `p4-basic-tunnel-1-1.pcap` in Wireshark (node 1 = Switch 0, port towards Switch 1; it carries only the 374 tunnel packets). You will see the `CustomHeader` fields (`proto_id`, `dst_id`) prepended before the IPv4 header for tunnel packets.

> **Why updated (2026-12):** the rates were added because the paper text gives 10 and 40 Mbps, ten times what the code sends (see [Differences](#differences-between-the-paper-text-and-the-artifact)). PCAP names are `<node id>-<device>`; the old text called node 1 "Switch 1", but node 1 is Switch 0.

See [examples_test_result/p4-basic-tunnel/Readme.md](examples_test_result/p4-basic-tunnel/Readme.md).

---

### 5. Stateful Firewall

**What it tests:** A stateful firewall implemented entirely in the P4 data plane using a Bloom filter. Based on [p4lang/tutorials firewall](https://github.com/p4lang/tutorials/tree/master/exercises/firewall).

**Topology:** Same 4-switch pod topology as the basic example. Switch 0 runs the firewall P4 program; the other switches run a basic IPv4 forwarder.

**Firewall policy:**
- h0 and h1 (internal) can freely initiate connections to anyone
- h2 and h3 (external) can only **reply** to existing connections — they cannot initiate new ones

**Three test flows:**
1. TCP: h0 → h3 (port 9093) — should pass (internal initiates)
2. UDP: h3 → h0 (port 9200) — should pass (reply to established connection)
3. UDP: h1 → h0 (port 9003) — should pass (both internal)

**Run:**
```bash
./ns3 run p4-firewall
```

Enable PCAP to inspect which packets are forwarded or dropped at Switch 0.

See [examples_test_result/p4-firewall/Readme.md](examples_test_result/p4-firewall/Readme.md).

---

### 6. Spine-Leaf Load Balancing

**What it tests:** ECMP (Equal-Cost Multi-Path) load balancing across two spine switches in a spine-leaf topology. Measures per-path throughput to verify that the P4 program distributes traffic approximately 50/50.

**[Topo.pdf](figures/load-balancer.drawio.pdf)**

**Topology (P4sim v1.0.0, `p4src/load_balance/topo.txt`):** leaf S0 (hosts h0–h2) and leaf S1 (hosts h3–h5) connect through spines S2 (Path A) and S3 (Path B). S4 and S5 hang off both spines and carry no traffic. Host links are 10 Gbps / 1 ms, switch links 40 Gbps / 0.5 ms. Traffic goes from h0 to h3. (The paper numbers hosts from 1: its h1 and h4 are h0 and h3 here.)

**Run:**
```bash
./ns3 run p4-spine-leaf-topo
```

The run prints the per-second throughput at four points and appends the same numbers to `throughput_log_1.txt` in the working directory. In v1.0.0 the load is 1000 flows × 10 Mbps (the paper's flows and rate) for 60 s, which takes many hours on a debug build. See [Section 5.2](#section-52--load-balancing-in-spine-leaf) for a faster setting and for the plot step.

The plot scripts read `traffic_data.txt` from the current directory. To check the recorded data:

```bash
cd raw_result/load_balance
python3 ../../plot/read_and_compute_ratio.py   # prints path A/B ratio
python3 ../../plot/throughput_lb.py            # generates load_balancing.pdf
```

Expected: Path A ≈ Path B ≈ 50% of total input traffic (recorded: ratio 1.0458, Path A 51.13%).

> **Why updated (2026-12):** the topology and the v1.0.0 load were added, and the text now says that the scripts read the recorded `traffic_data.txt`, not the output of the run you just made.

See [examples_test_result/p4-spine-leaf-topo/Readme.md](examples_test_result/p4-spine-leaf-topo/Readme.md).

---

### 7. Fat-Tree Large-Scale Network

**What it tests:** P4sim's ability to simulate a large-scale fat-tree data center topology with k=6 (45 P4 switches, 54 hosts). Validates scalability and correctness of automated flow-table generation.

**Network structure:**

| Tier | Count | Switch IDs |
|------|-------|-----------|
| Core | 9 | 0–8 |
| Aggregation | 18 | 9–26 |
| Edge | 18 | 27–44 |

**Run:**
```bash
./ns3 run "p4-topo-fattree --podnum=6 --pcap=true"
```

> **Why updated (2026-12):** the old command was `./ns3 run "p4-topo-fattree -- --podnum=6 --pcap=true"`. Inside the quotes, `./ns3` passes the `--` on to the program, which stops with `Invalid command-line argument: --` (on v1.0.0 and on 2.x). The unquoted form `./ns3 run p4-topo-fattree -- --podnum=6 --pcap=true` also works.

The script automatically:
1. Generates the fat-tree topology for the given `podnum`
2. Creates all P4 switch flow table entries
3. Runs random host-to-host traffic flows
4. Reports total simulation time

Expected runtime: ~55 seconds for k=6 (54.4 s in the 2026-12-02 rerun, which wrote 324 PCAP files). The example writes the generated flow tables into `contrib/p4sim/examples/p4src/fat-tree/`.

![Fat-tree k=6 topology](examples_test_result/p4-fat-tree/Fattree_topo.svg)

See [examples_test_result/p4-fat-tree/Readme.md](examples_test_result/p4-fat-tree/Readme.md).

---

## Reproducing Paper Results

The paper has three evaluation sections (5.1, 5.2, 5.3). Below are the exact steps to reproduce each. All commands assume P4sim v1.0.0 (see [Requirements and Environment Setup](#requirements-and-environment-setup)) and run in the root of the ns-3 tree. For P4sim 2.x, see [Using P4sim 2.x (main)](#using-p4sim-2x-main).

### Section 5.1 — IPv4 Forwarding Throughput

**Paper figures:** Figure 4 (throughput comparison), Figure 5 (simulation time)

**Goal:** Compare throughput and simulation wall-clock time of three environments — Mininet+BMv2, ns-3 bridge, and p4sim — across input rates from 1 Mbps to 10,000 Mbps.

**Scripts and P4 programs:**
- ns-3 script: [`p4-v1model-ipv4-forwarding.cc`](https://github.com/RoboNets-Dresden/p4sim/blob/v1.0.0/examples/p4-v1model-ipv4-forwarding.cc)
- P4 program: [`simple_v1model.p4`](https://github.com/RoboNets-Dresden/p4sim/tree/v1.0.0/examples/p4src/simple_v1model)
- Flow table: [`flowtable_0.txt`](https://github.com/RoboNets-Dresden/p4sim/blob/v1.0.0/examples/p4src/simple_v1model/flowtable_0.txt)

The recorded data in `raw_result/print_ipv4_forwarding/` were produced in January 2025 by the earlier program `p4-ipv4-forwarding-test` on ns-3.35. `p4-v1model-ipv4-forwarding` is its successor in v1.0.0, so a rerun reproduces the shape of Figures 4 and 5, not the exact numbers (see [What the 2026-12-02 rerun confirmed](#what-the-2026-12-02-rerun-confirmed)).

**Step 1 — Run the sweep up to 1 Gbps (p4sim and ns-3 bridge):**

```bash
for rate in 1 10 20 30 40 50 60 70 80 90 100 1000; do
  sr=$((rate * 125))   # line rate in packets/s for 1000-byte packets
  # p4sim (model=0)
  ./ns3 run "p4-v1model-ipv4-forwarding --model=0 --appDataRate=${rate}Mbps --pktSize=1000 --pcap=false --ns3::P4SwitchNetDevice::SwitchRate=${sr}"
  # ns-3 bridge (model=1)
  ./ns3 run "p4-v1model-ipv4-forwarding --model=1 --appDataRate=${rate}Mbps --pktSize=1000 --pcap=false"
done
```

> **Why updated (2026-12):**
> - **`SwitchRate`:** v1.0.0's P4 switch processes 1000 packets/s by default, so without the override every rate above 8 Mbps gives 8 Mbps. The January 2025 program that produced the recorded data had no such limit.
> - **`--pcap=false`:** PCAP is on by default, and at 1 Gbps and above every run writes gigabytes of PCAP files.
> - **Rates:** the old loop (`1 10 50 100 1000 5000 10000`) did not match the points in Figures 4 and 5 (1, 10, 20, …, 100, 1000, 10000 Mbps).
>
> Rerun results (v1.0.0, one run each, at 1, 10, 20, 50, 100 and 1000 Mbps): up to 100 Mbps the throughput equals the input rate for both models; at 1000 Mbps both give 945.18 Mbps (recorded: 945.205), the limit of the 1 Gbps link. At 1000 Mbps the P4sim run took 112 s and the bridge run 40 s on our debug build.

**Step 2 — The 10 Gbps point:**

Both models use a 1 Gbps CSMA link, so a 10,000 Mbps input still gives about 945 Mbps. v1.0.0 sets the link rate in the source (`examples/p4-v1model-ipv4-forwarding.cc`, line 177: `std::string ns3_link_rate = "1000Mbps";`); there is no command-line option for it. To get the 10 Gbps point, change the link to 10 Gbps, rebuild, run, and change it back:

```bash
sed -i 's/ns3_link_rate = "1000Mbps"/ns3_link_rate = "10Gbps"/' contrib/p4sim/examples/p4-v1model-ipv4-forwarding.cc
./ns3 build
./ns3 run "p4-v1model-ipv4-forwarding --model=0 --appDataRate=10000Mbps --pktSize=1000 --pcap=false --ns3::P4SwitchNetDevice::SwitchRate=1250000"
./ns3 run "p4-v1model-ipv4-forwarding --model=1 --appDataRate=10000Mbps --pktSize=1000 --pcap=false"
sed -i 's/ns3_link_rate = "10Gbps"/ns3_link_rate = "1000Mbps"/' contrib/p4sim/examples/p4-v1model-ipv4-forwarding.cc
./ns3 build
```

> **Why added (2026-12):** the old README listed 5000 and 10000 Mbps without saying that the link must be changed in the source first. Rerun results with the 10 Gbps link: 9445.1 Mbps for both models (recorded: 9558 P4sim, 9467 ns-3). The run times were 1068 s (P4sim) and 387 s (bridge), a ratio of 2.76 (recorded: 2.97). On P4sim 2.x, use `--linkRate=10Gbps` instead of the source edit.

**Step 3 — (Optional) Run Mininet+BMv2:**

Mininet results are pre-collected in `raw_result/print_ipv4_forwarding/`. To re-run them you need a Mininet environment with BMv2. See [`ipv4_forward_throughput_mininet_bmv2`](raw_result/print_ipv4_forwarding/ipv4_forward_throughput_mininet_bmv2) for the raw iperf output format.

**Step 4 — Generate Figure 4 (throughput):**

```bash
cd plot
python3 ipv4_forwarding_v1.py
# Output: network_throughput_comparison.pdf
```

**Step 5 — Generate Figure 5 (simulation time):**

```bash
python3 ipv4_time_usage_v1.py
# Output: network_simulation_time_comparison.pdf
```

The plot scripts draw the recorded numbers, which are written into the scripts; they do not read the runs from Steps 1 and 2. To plot your own runs, replace the arrays in the scripts. Pre-collected raw data is in `raw_result/print_ipv4_forwarding/`.

> **Why added (2026-12):** the old text did not say that the scripts ignore new runs.

---

### Section 5.2 — Load Balancing in Spine-Leaf

**Paper figure:** Figure 7

**Goal:** Verify that the P4 load balancer distributes traffic evenly (~50/50) across two spine switches.

**Scripts and P4 programs:**
- ns-3 script: [`p4-spine-leaf-topo.cc`](https://github.com/RoboNets-Dresden/p4sim/blob/v1.0.0/examples/p4-spine-leaf-topo.cc)
- P4 program: [`load_balance.p4`](https://github.com/RoboNets-Dresden/p4sim/tree/v1.0.0/examples/p4src/load_balance)
- Flow tables: `flowtable_0.txt` through `flowtable_5.txt` (one per switch)

**Load in P4sim v1.0.0** (fixed in the code; only the per-flow rate can be set with `--appDataRate`):
- 1000 UDP flows from h0 to h3, destination ports 9000–9999, each 10 Mbps when on (10 Gbps in total).
- Exponential on/off times with means 2 s and 1 s. All flows use the same random stream, so they switch on and off together; this is why the input in Figure 7 jumps between 10 Gbps and much less.
- Traffic for 60 s (simulated time 3–63 s). The recorded data and the paper cover 40 s.
- `SwitchRate` 1,300,000 packets/s on S0–S3 (1000 on S4 and S5, which carry no traffic).

**Step 1 — Run the simulation:**

```bash
rm -f throughput_log_1.txt     # the example appends to this file
./ns3 run p4-spine-leaf-topo
```

This is the paper's load. We did not rerun it: we estimate more than 8 hours on a debug build. For a quicker check with the same flows, ports and on/off pattern at 1/100 of the rate:

```bash
rm -f throughput_log_1.txt
./ns3 run "p4-spine-leaf-topo --appDataRate=0.1Mbps"
```

This took 23 minutes on our debug build and gave a Path A / B ratio of 1.041 and a Path A share of 51.00% (recorded: 1.046 and 51.13%). The ratio depends on how the 5-tuple hash assigns the 1000 flows to the paths, not on the rate.

**Step 2 — Copy the log for the plot scripts:**

The scripts read `traffic_data.txt` from the current directory. `raw_result/load_balance/traffic_data.txt` holds the recorded data, so copy your run to a separate directory:

```bash
mkdir -p ~/lb-rerun
cp throughput_log_1.txt ~/lb-rerun/traffic_data.txt
```

The columns are: time (s), input at S0, Path A (S2), Path B (S3), received at S1, all in Mbps.

**Step 3 — Verify the load balance ratio:**

```bash
cd ~/lb-rerun                  # or raw_result/load_balance for the recorded data
python3 <artifact>/plot/read_and_compute_ratio.py
```

Expected output: Path A/B ratio close to 1.0 for each time step, average ~1.0 (recorded: 1.0458).

**Step 4 — Generate Figure 7:**

```bash
python3 <artifact>/plot/throughput_lb.py
# Output: load_balancing.pdf
```

`<artifact>` is the path of this repository.

> **Why updated (2026-12):**
> - **Load:** the old text said "100 UDP flows (1 Mbps each, ports 9900–10000) for 10 seconds". That is neither the v1.0.0 code (1000 flows × 10 Mbps, ports 9000–9999, 60 s) nor the paper. The 100-flow default exists only in P4sim 2.x, where the ports are 9000–9099.
> - **Copy step:** the old steps ran the scripts on the recorded `traffic_data.txt`, not on the new run.
> - **`rm -f`:** `throughput_log_1.txt` is opened in append mode, so a second run adds rows to the first.

---

### Section 5.3 — Custom Header Tunnel

**Goal:** Demonstrate that p4sim correctly routes tunnel-encapsulated packets along a different path than standard IP packets.

**Scripts and P4 programs:**
- ns-3 script: [`p4-basic-tunnel.cc`](https://github.com/RoboNets-Dresden/p4sim/blob/v1.0.0/examples/p4-basic-tunnel.cc)
- P4 program: [`basic_tunnel.p4`](https://github.com/RoboNets-Dresden/p4sim/tree/v1.0.0/examples/p4src/basic_tunnel)
- Flow tables: `flowtable_0.txt`, `flowtable_1.txt`, `flowtable_2.txt`

**Step 1 — Run with PCAP enabled:**

```bash
./ns3 run "p4-basic-tunnel --pcap=true"
```

The tunnel flow sends 1 Mbps (125 packets/s) and the normal flow 4 Mbps (500 packets/s) for 3 s. The paper text gives 10 and 40 Mbps; the ratio and the paths are the same (see [Differences](#differences-between-the-paper-text-and-the-artifact)).

**Step 2 — Verify routing paths in PCAP:**

PCAP names are `<node id>-<device>`. Nodes 1, 3 and 5 are Switch 0, Switch 1 and Switch 2; node 0 is h0 and node 2 is h1. Open the switch PCAP files to confirm path separation:
- Tunnel flow (374 packets): `p4-basic-tunnel-1-0.pcap` → `p4-basic-tunnel-1-1.pcap` → `p4-basic-tunnel-3-1.pcap` → `p4-basic-tunnel-3-0.pcap` (Switch 0 → Switch 1)
- Normal UDP (1499 packets): `p4-basic-tunnel-1-0.pcap` → `p4-basic-tunnel-1-2.pcap` → `p4-basic-tunnel-5-1.pcap` → `p4-basic-tunnel-5-2.pcap` → `p4-basic-tunnel-3-2.pcap` → `p4-basic-tunnel-3-0.pcap` (Switch 0 → Switch 2 → Switch 1)

```bash
# Quick packet count check
tcpdump -r p4-basic-tunnel-0-0.pcap -n | wc -l   # total sent (1873)
tcpdump -r p4-basic-tunnel-2-0.pcap -n | wc -l   # total received (should be equal)
```

> **Why updated (2026-12):** the old list gave the normal flow as `1-0 → 3-1 → 1-2`. In the recorded PCAPs, `3-1` holds only the 374 tunnel packets, and the normal flow passes node 5 (Switch 2). The v1.0.0 rerun gives the same packet counts and the same packet bytes in all 12 PCAPs.

See [examples_test_result/p4-basic-tunnel/Readme.md](examples_test_result/p4-basic-tunnel/Readme.md) for the Wireshark screenshot and packet count breakdown.

---

<a id="priority-queue-test-figure-6"></a>

## QoS Example: Priority Queue Test (not a paper figure)

This experiment demonstrates strict priority queue scheduling. Three flows with different priorities compete for a bottleneck link.

> **Why renamed (2026-12):** this section was called "Priority Queue Test (Figure 6)", but Figure 6 of the paper is the spine-leaf topology, and the paper has no queue experiment. The results below still hold for P4sim v1.0.0. For P4sim 2.x, see [Using P4sim 2.x (main)](#using-p4sim-2x-main).

**Topology:**
```
[ Sender ] ── [ P4 Switch ] ── [ Receiver ]
```

**Traffic:**

| Flow | Dest Port | Priority | TX Rate |
|------|-----------|----------|---------|
| Flow 1 | 2000 | Highest | 3 Mbps (375 pps) |
| Flow 2 | 3000 | Medium | 4 Mbps (500 pps) |
| Flow 3 | 4000 | Lowest | 5 Mbps (625 pps) |

Total input: 1500 pps. Switch dequeue rate: 1200 pps (deliberate congestion). Max queue depth: 1000 packets.

**Step 1 — Run the simulation:**

```bash
./ns3 run p4-queue-test
```

This produces four PCAP files in the working directory.

**Step 2 — Parse PCAPs and generate the figure:**

`plot_3_0.py` reads `p4-queue-test-0-0.pcap` and `p4-queue-test-2-0.pcap` from the current directory. To plot the recorded PCAPs:

```bash
cd examples_test_result/p4-queue-test
python3 plot_3_0.py
```

To plot your own run, call the script from the directory that holds the new PCAPs: `python3 <artifact>/examples_test_result/p4-queue-test/plot_3_0.py`.

Output: `QueueModel.pdf`, plus `packet_A.csv` and `packet_B.csv`. The script needs `dpkt` and `pandas`.

> **Why updated (2026-12):** the old text said the script also writes `queuemodel.png`; it does not (the PNG in the repository was made separately). The first panel (queue occupancy) uses numbers written into the script (`egress_buffer_p_3 = [0, 299, 599, …]`), not data from the run; only the rate and latency panels come from the PCAPs.

**Expected results:**
- Flow 1 and Flow 2: zero queue depth, latency < 1 ms
- Flow 3: queue saturates at ~1000 packets after 3 s, max latency **3.076 s**
- Received rate for Flow 3: ~325 pps (versus 625 pps sent)

The v1.0.0 rerun reproduced these exactly: its four PCAPs are byte-identical to the recorded ones.

![Queue status, packet flow rate, and E2E latency](examples_test_result/p4-queue-test/queuemodel.png)

See [examples_test_result/p4-queue-test/Readme.md](examples_test_result/p4-queue-test/Readme.md) for a detailed walkthrough.

---

## Generating Paper Figures

All figures can be regenerated from the pre-collected data in `raw_result/` without rerunning the simulations.

```bash
pip install numpy matplotlib pandas dpkt   # if not already installed

# Figure 4: Network throughput comparison (Mininet vs p4sim vs ns-3)
cd plot
python3 ipv4_forwarding_v1.py
# → network_throughput_comparison.pdf

# Figure 5: Simulation execution time comparison
python3 ipv4_time_usage_v1.py
# → network_simulation_time_comparison.pdf

# Figure 7: Load balancing throughput (spine-leaf)
# Reads traffic_data.txt from the current directory
cd ../raw_result/load_balance
python3 ../../plot/throughput_lb.py
# → load_balancing.pdf

# QoS example (priority queue, not a paper figure)
cd ../../examples_test_result/p4-queue-test
python3 plot_3_0.py
# → QueueModel.pdf, packet_A.csv, packet_B.csv
```

Figures 4 and 5 use the numbers written into the scripts (from `raw_result/print_ipv4_forwarding/`, recorded in January 2025 on ns-3.35).

> **Why updated (2026-12):** the old block ran `throughput_lb.py` in `plot/`, where it stops with `FileNotFoundError: traffic_data.txt not found.`; it now runs in `raw_result/load_balance`. The queue plot was labelled "Figure 6", needed `pandas`, and does not write `queuemodel.png`.

See [plot/Readme.md](plot/Readme.md) for descriptions of all scripts and their data sources.

---

## Using P4sim 2.x (main)

P4sim 2.x (the `main` branch, v2.0.0 and later) is the maintained version. Use it for new work; use v1.0.0 to reproduce the paper.

> **Why added (2026-12):** a plain `git clone` gives 2.x. All examples of this artifact run on 2.x, but several numbers and defaults differ from the paper. This section lists what to expect, so that a different number is not mistaken for a broken setup.

**Setup.** Follow [installation.md](https://github.com/RoboNets-Dresden/p4sim/blob/main/doc/installation.md) (ns-3.39 to 3.49). 2.x finds its P4 programs and flow tables in the P4sim folder it was built from, so the path fix above is not needed, and `--enable-modules="p4sim;nix-vector-routing"` is enough.

**What changed.** Each example now checks its own result, prints `[PASS]` or `[FAIL]`, and exits with a non-zero code on `[FAIL]`. The table lists the measurements of the 2026-12-02 rerun (P4sim `main` at `96b230b`, ns-3.39, debug build, one run each).

| Experiment | Command on 2.x | Result and reason |
|---|---|---|
| Quick Start | `./ns3 run p4-v1model-ipv4-forwarding` | `[PASS] received 1124000 of 1124000 bytes`. New output format and PCAP names (`p4-v1model-ipv4-forwarding-host-0-1.pcap`, …) |
| Figures 4 / 5 | `--model=0` or `--model=1`, `--appDataRate=<r>Mbps --pktSize=1000 --pcap=false`; for the bridge add `--linkDelay=0ms`; for 10 Gbps add `--linkRate=10Gbps` | No `SwitchRate` override is needed (the default 0 means unlimited). At 1000 Mbps: P4 959.7 Mbps (different Ethernet framing), bridge 945.18 Mbps. With a 10 Gbps link: P4 9596.9 Mbps, bridge 9445.1 Mbps. P4sim / ns-3 time ratio about 1.4–2× (1.62× at 10 Gbps) instead of about 3×, because the traffic manager is now event-driven. At 1 Gbps and above the example prints `[FAIL]`, because the offered load plus headers exceeds the link rate |
| Bridge baseline | add `--linkDelay=0ms` | In 2.x the CSMA link really has the default 10 µs delay, and the half-duplex CSMA bridge then reaches only 312 Mbps at 1 Gbps. In v1.0.0, `MilliSeconds(0.01)` was truncated to 0, so the paper's bridge baseline had no delay |
| Spine-leaf (Fig. 7) | `./ns3 run p4-spine-leaf-topo` | Default: 100 flows × 1 Mbps × 10 s, ports 9000–9099, independent on/off per flow: ratio 0.868 (Path A 47.4%). With `--numFlows=1000 --appDataRate=0.1Mbps --duration=60`: ratio 1.034 (Path A 50.7%), 272 s. The paper's load would be `--numFlows=1000 --appDataRate=10Mbps --duration=40 --switchRate=1300000` (not run) |
| Queue test | `./ns3 run p4-queue-test` | The default `switchRate` is now 1500 pps, equal to the total input, so nothing congests and no priority effect shows. `--switchRate=1200` makes Flow 1 lose 45% and ends with `[FAIL]`: in 2.x `SwitchRate` limits the ingress pipeline, which drops packets in arrival order before they are classified. For strict priority use the new example `p4-priority-queues`, which congests an egress port |
| Fat tree | `./ns3 run "p4-topo-fattree --podnum=6 --pcap=true"` | `[PASS] received 27000 of 27000 bytes`, 0.5 s instead of 55 s. Most likely because v1.0.0 polls every switch's egress queue at `SwitchRate` even when it is idle (45 switches, only 27 packets); 2.x is event-driven. We did not profile this |
| Tunnel | `./ns3 run "p4-basic-tunnel --pcap=true"` | `[PASS] received 1873000 of 1873000 bytes`. Same packet counts per PCAP; the Ethernet MAC addresses differ |
| Calculator | `./ns3 run p4-calc` | `[PASS] 1 + 2 = 3`. Exists only in 2.x |

---

## References

Blog: [P4 Developer Days](https://p4.org/event/p4-developer-days-p4sim-protocol-independent-packet-processors-in-ns-3/) – P4sim: Protocol-Independent Packet Processors in ns-3

> Some of the documents were written with the assistance of DeepSeek and Claude.

- [1] `basic_tunnel` based on [p4lang/tutorials/basic_tunnel](https://github.com/p4lang/tutorials/tree/master/exercises/basic_tunnel)
- [2] `firewall` based on [p4lang/tutorials/firewall](https://github.com/p4lang/tutorials/tree/master/exercises/firewall)
- [3] `load_balance` based on [p4lang/tutorials/load_balance](https://github.com/p4lang/tutorials/tree/master/exercises/load_balance)
- [4] `p4_basic` based on [p4lang/tutorials/basic](https://github.com/p4lang/tutorials/tree/master/exercises/basic)
