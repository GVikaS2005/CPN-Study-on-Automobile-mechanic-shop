# Simulation Study of an Auto Repair Workshop (Coloured Petri Nets)

> **Modelling and Simulation — Semestral Project**  
> Technical University of Košice, Faculty of Electrical Engineering and Informatics (Academic Year 2026/2027)  
> **Authors:** Jerald Victor Balapuram John, Ganesh Vikas Sadhish Prabhu, Danylo Cherednychenko

---

## Overview

This repository contains a **timed Coloured Petri Net (CPN)** simulation study of a small auto repair workshop operating over an **8-hour (480-minute) working day**, built in **CPN Tools 4.0.1**.

All arriving vehicles first pass through **reception** (FIFO) and are then routed to one of three dedicated **FIFO repair streams**:
- **Regular cars (70%)** — serviced in regular car bays
- **Towed cars / emergency repairs (15%)** — serviced in a dedicated tow bay
- **Motorbikes (15%)** — serviced on a dedicated bike lift

The study compares the **baseline configuration** against two capacity-allocation alternatives, each evaluated over **10,000 replications**:
1. **Q1 (`v2`):** Does adding a second reception desk reduce delays enough to justify extra reception capacity?
2. **Q2 (`v3`):** What happens to regular-car service if the workshop operates with two regular bays instead of three?

---

## Key Results (10,000 Replications, 480-Minute Horizon)

| Measure | Original (`Task 7.cpn`)<br>1 desk, 3 regular bays | Experiment 1 (`v2`)<br>2 desks, 3 regular bays | Experiment 2 (`v3`)<br>1 desk, 2 regular bays |
| :--- | :---: | :---: | :---: |
| **Wait before reception (min)** | `0.912 ± 0.019` | `0.025 ± 0.002` | `0.921 ± 0.019` |
| **Arrival to regular repair (min)** | `19.422 ± 0.310` | `18.899 ± 0.311` | `42.228 ± 0.670` |
| **Arrival to towed repair (min)** | `24.382 ± 0.646` | `23.570 ± 0.647` | `25.022 ± 0.664` |
| **Arrival to motorbike repair (min)** | `17.392 ± 0.438` | `16.729 ± 0.434` | `17.401 ± 0.452` |
| **Arrivals per run** | `12.326 ± 0.059` | `12.284 ± 0.059` | `12.342 ± 0.059` |
| **Regular repair starts per run** | `8.048 ± 0.045` | `8.050 ± 0.045` | `6.958 ± 0.036` |

*Values are reported means ± 95% confidence half-lengths. Repair times represent elapsed time from arrival until repair starts (including reception).*

### Conclusions
- **Keep the third regular repair bay:** Reducing regular bays from 3 to 2 more than doubles the mean time from arrival until regular repair starts (`19.42` → `42.23` min) and reduces regular repair starts by `~1.09` vehicles per run.
- **A second reception desk is a lower priority:** While it cuts mean reception wait from `~55` seconds to `~2` seconds, it only reduces arrival-to-regular-repair time by `~31` seconds and leaves repair starts virtually unchanged.

---

## Input Distributions

Synthetic datasets (`n = 200` arrivals, `200` reception times, `140` regular repairs, `30` emergency repairs, `30` motorbike repairs) were fitted and implemented in CPN Tools:

| Activity | Distribution & Parameters | Mean Before Rounding (min) |
| :--- | :--- | :---: |
| **Interarrival** | Gamma (`shape = 1.2535`, `rate = 0.03024/min`) | `41.452` |
| **Reception** | Discrete Uniform (`5, ..., 15`) | `10.000` |
| **Regular repair** | Lognormal (`meanlog = 4.5816`, `sdlog = 0.6639`) | `121.751` |
| **Emergency repair** | Inverse Gaussian (`mean = 154.9667`, `shape = 583.0843`) | `154.967` |
| **Motorbike repair** | Inverse Gaussian (`mean = 96.6`, `shape = 218.871`) | `96.600` |

---

## Repository Structure

```text
auto-repair-workshop-cpn/
├── README.md
├── .gitignore
├── docs/
│   └── Simulation_Study_Auto_Repair_Workshop.pdf   # Full 12-page project report
├── models/
│   ├── final/
│   │   ├── Task 7.cpn                              # Baseline (1 desk, 3 regular bays)
│   │   ├── Task 7 (v2).cpn                         # Experiment 1 (2 desks, 3 regular bays)
│   │   └── Task 7 (v3).cpn                         # Experiment 2 (1 desk, 2 regular bays)
│   └── iterations/
│       ├── Task 2.cpn                              # Earlier model iterations
│       ├── Task 3.cpn
│       ├── Task 4.cpn
│       ├── Task 5.cpn
│       └── Task 6.cpn
├── data/
│   ├── Autoshop Dataset Analysys CPN.xlsx          # Generated samples & empirical/fitted bins
│   ├── Information about data (NEW).xlsx           # System assumptions & source notes
│   └── fitting/
│       └── dft_tbl1*.png                           # Distribution fitting rankings (AIC/BIC/GoF)
└── results/
    ├── PerfReportIID (v1).html                     # Baseline 10,000-rep performance report
    ├── PerfReportIID(v2).html                      # Experiment 1 performance report
    └── PerfReportIID(v3).html                      # Experiment 2 performance report
```

---

## How to Use

1. **Read the report:** Open [`docs/Simulation_Study_Auto_Repair_Workshop.pdf`](docs/Simulation_Study_Auto_Repair_Workshop.pdf) for the full methodology, model declarations, validation checks, and conclusions.
2. **View simulation outputs:** Open any `.html` file in [`results/`](results/) in a web browser to inspect the raw CPN Tools IID statistics.
3. **Run or inspect the models:** Open the `.cpn` files in [`models/final/`](models/final/) using **CPN Tools 4.0.1**.
