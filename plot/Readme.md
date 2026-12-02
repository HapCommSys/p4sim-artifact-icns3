# Tutorial: Generating Paper Figures

This directory contains all Python scripts used to generate the figures in the paper. This tutorial explains what each script does, what data it needs, and how to run it.

> **Updated 2026-12.** This page now says where the plotted data come from and in which directory to run each script. Each change carries a short **Why** note. See also the [main README](../Readme.md#reproducibility-notes-updated-2026-12).

---

## Directory Structure

```
plot/
├── Readme.md
├── ipv4_forwarding_v1.py       # Figure 4 — throughput comparison (used in paper)
├── ipv4_forwarding_v2.py       # Figure 4 — alternate style using brokenaxes (deprecated)
├── ipv4_time_usage.py          # Figure 5 — simulation time, uniform x-axis style
├── ipv4_time_usage_v1.py       # Figure 5 — simulation time, broken x-axis style (used in paper)
├── read_and_compute_ratio.py   # Helper — compute path ratios from traffic_data.txt
└── throughput_lb.py            # Figure 7 — load balancing throughput
```

---

## Dependencies

Install required Python packages before running any script:

```bash
pip install numpy matplotlib brokenaxes
```

> `brokenaxes` is only needed for `ipv4_forwarding_v2.py` (deprecated). All other scripts use standard `matplotlib`.
>
> The queue-test script `examples_test_result/p4-queue-test/plot_3_0.py` also needs `pandas` and `dpkt`.

---

## Where the Data Come From

- **Figures 4 and 5:** the numbers are written into the scripts. They come from the logs in [`raw_result/print_ipv4_forwarding/`](../raw_result/print_ipv4_forwarding/), which were recorded in January 2025 with the test program `p4-ipv4-forwarding-test` on ns-3.35. The scripts do not read new simulation runs; to plot your own runs, replace the arrays.
- **Figure 7:** `traffic_data.txt`, read from the **current directory**. The recorded data are in [`raw_result/load_balance/traffic_data.txt`](../raw_result/load_balance/traffic_data.txt) (40 s of traffic, from a commit before P4sim v1.0.0).

> **Why added (2026-12):** the old page said "hard-coded" but not where the numbers come from. A rerun with P4sim v1.0.0 on ns-3.39 reproduces the shape of Figures 4 and 5, not the exact numbers.

---

## Figure 4 — Network Throughput Comparison

**Script:** `ipv4_forwarding_v1.py`
**Output:** `network_throughput_comparison.pdf`

This figure compares the measured network throughput of three simulators — **Mininet**, **p4sim**, and **ns-3** — across a range of input bandwidths from 1 Mbps to 10,000 Mbps.

The plot uses a **broken x-axis** to show both the low-bandwidth range (1–100 Mbps) and the high-bandwidth range (1,000–10,000 Mbps) in a single figure, with a logarithmic y-axis.

**Data source:** Hard-coded arrays inside the script (no external file needed).

**Run:**

```bash
python3 ipv4_forwarding_v1.py
```

> **Note:** `ipv4_forwarding_v2.py` generates the same figure using the `brokenaxes` library. It is **not used in the paper** and kept only for reference.

---

## Figure 5 — Simulation Execution Time

**Script:** `ipv4_time_usage_v1.py`
**Output:** `network_simulation_time_comparison.pdf`

This figure compares the **wall-clock execution time** of p4sim and ns-3 across the same bandwidth range as Figure 4. It uses a broken x-axis (left: 1–100 Mbps, right: 1,000–10,000 Mbps) and a logarithmic y-axis. Time values are stored in milliseconds and converted to seconds for display. They are the `Total Running time` values of the logs, which include the start-up of each run (about 5 s for P4sim in January 2025).

**Data source:** Hard-coded arrays inside the script (no external file needed).

**Run:**

```bash
python3 ipv4_time_usage_v1.py
```

> **Note:** `ipv4_time_usage.py` is an alternate version that plots the same data with a uniform (non-broken) x-axis. It produces `network_simulation_time.pdf` and can be useful for a simpler view of the same results.

---

## Figure 7 — Load Balancing Throughput

**Script:** `throughput_lb.py`
**Output:** `load_balancing.pdf`

This figure shows how traffic is distributed across two paths (Path A and Path B) under a load balancer. It combines:

- A **line plot** for total input traffic and received traffic
- A **stacked bar chart** for per-path traffic (Path A and Path B)
- A **dashed reference line** at 50% of the input traffic, indicating ideal equal-split load balancing

All traffic values are read from `traffic_data.txt` in Mbps and converted to Gbps for display.

**Data source:** `traffic_data.txt` in the current directory (the directory you run the script from, not the script's directory)

Expected format — 5 space-separated columns per row:

```
<time>  <input_Mbps>  <pathA_Mbps>  <pathB_Mbps>  <received_Mbps>
```

The spine-leaf example writes these columns to `throughput_log_1.txt`: input at leaf S0 (from h0), Path A at spine S2, Path B at spine S3, and received at leaf S1 (towards h3). Copy that file as `traffic_data.txt` into a directory of your own to plot a new run.

**Run:**

```bash
cd ../raw_result/load_balance
python3 ../../plot/throughput_lb.py
```

> **Why updated (2026-12):** the old text said the file "must be in the same directory" and ran the script in `plot/`, where it stops with `FileNotFoundError: traffic_data.txt not found.` The script opens `traffic_data.txt` relative to the current directory.

---

## Helper — Compute Path Traffic Ratio

**Script:** `read_and_compute_ratio.py`
**Output:** printed to console (no file generated)

This utility script reads `traffic_data.txt` and computes the ratio between Path A traffic (column 3) and Path B traffic (column 4) for each time step. It then prints each ratio and the average across all steps.

Use this to verify that load balancing is distributing traffic evenly before plotting Figure 7.

**Run** (like `throughput_lb.py`, it reads `traffic_data.txt` from the current directory):

```bash
cd ../raw_result/load_balance
python3 ../../plot/read_and_compute_ratio.py
```

For the recorded data the average is 1.0458: Path A (column 3) carries slightly more than Path B. (The paper text says the opposite; see the [main README](../Readme.md#differences-between-the-paper-text-and-the-artifact).)

---

## Quick Reference

| Script | Figure | Output File | Data Source |
|--------|--------|-------------|-------------|
| `ipv4_forwarding_v1.py` | Figure 4 | `network_throughput_comparison.pdf` | Hard-coded (January 2025 logs) |
| `ipv4_forwarding_v2.py` | Figure 4 (deprecated) | `network_throughput_brokenaxes.pdf` | Hard-coded (January 2025 logs) |
| `ipv4_time_usage_v1.py` | Figure 5 | `network_simulation_time_comparison.pdf` | Hard-coded (January 2025 logs) |
| `ipv4_time_usage.py` | Figure 5 (alt style) | `network_simulation_time.pdf` | Hard-coded (January 2025 logs) |
| `throughput_lb.py` | Figure 7 | `load_balancing.pdf` | `traffic_data.txt` in the current directory |
| `read_and_compute_ratio.py` | — | Console output | `traffic_data.txt` in the current directory |
