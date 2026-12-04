# A Comparative Study on the Impact of Local Search Choice in Memetic Algorithms

A controlled ablation study benchmarking **2-opt**, **3-opt**, and **Or-opt** local search operators within a fixed Lamarckian Memetic Algorithm (MA) framework on Travelling Salesman Problem (TSP) instances from TSPLIB.

> **BSc (Hons) Computer Science Final Year Project** — Covenant University (June 2026) | **Grade: A**

---

## Overview

While Memetic Algorithms consistently outperform standard evolutionary algorithms on combinatorial optimisation problems, existing literature often compares entire hybrid systems rather than isolating the local search component under identical computational budgets.

This project isolates **local search operator choice** as the sole independent variable across **450 controlled experiments** (3 operators × 5 TSPLIB instances × 30 independent runs), evaluating how neighbourhood complexity interacts with a fixed proportional evaluation budget ($1,000 \times N$ function evaluations) across small, medium, and large problem scales.

### Key Findings
* **2-opt consistently and significantly outperformed both 3-opt and Or-opt** across every problem size category ($p < 0.0001$ in all 10 pairwise Wilcoxon signed-rank comparisons at $\alpha = 0.05$).
* **Performance divergence widens with problem scale:** On `eil51` (51 cities), 2-opt achieved a 3.13% mean gap to the Best Known Solution (BKS) vs. ~6.5% for 3-opt and Or-opt. On `d198` (198 cities), 2-opt maintained a **4.93%** mean gap while 3-opt and Or-opt degraded to **58.96%** and **62.57%**, respectively.
* **Evaluation efficiency beats neighbourhood depth under tight budgets:** Because all operators consumed nearly identical wall-clock runtimes under the $1,000 \times N$ budget, 2-opt's lighter $O(n^2)$ neighbourhood completed far more improvement passes and allowed more evolutionary generations—preserving population diversity and preventing the catastrophic stagnation observed with 3-opt on larger instances.

---

## Experimental Design & Methodology

### Fixed Memetic Algorithm Framework
All evolutionary parameters were held strictly constant across runs, with only the local search module swapped:

| Parameter | Configuration |
| :--- | :--- |
| **Learning Paradigm** | Lamarckian learning (offspring genome updated post-refinement) |
| **Population Size** | 50 |
| **Selection** | Tournament selection (size = 3) |
| **Crossover** | Order Crossover (OX) |
| **Mutation** | Swap mutation (rate = 0.10) |
| **Acceptance Policy** | First-improvement at the move level |
| **Total Evaluation Budget** | $1,000 \times N$ function evaluations per run |
| **Per-Call Local Search Cap** | $\min(\text{remaining\_budget},\ 10 \times N^2)$ |
| **Reproducibility** | 30 independent runs per configuration using 30 fixed random seeds |

### Benchmark Instances (TSPLIB)

| Instance | Cities ($N$) | Size Category | Best Known Solution (BKS) | Evaluation Budget |
| :--- | :---: | :---: | :---: | :---: |
| `eil51` | 51 | Small | 426 | 51,000 |
| `kroA100` | 100 | Medium (Clustered) | 21,282 | 100,000 |
| `ch130` | 130 | Medium (Uniform) | 6,110 | 130,000 |
| `d198` | 198 | Large | 15,780 | 198,000 |
| `rat575` | 575 | Large | 6,773 | 575,000 |

---

## Summary of Results

### Mean Gap to BKS (%) & Runtime Across 30 Runs

| Instance | Size | 2-opt Mean Gap | 3-opt Mean Gap | Or-opt Mean Gap | Mean Runtime / Run |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `eil51` | Small | **3.13%** | 6.46% | 6.51% | ~1.35 s |
| `kroA100` | Medium | **5.87%** | 10.35% | 23.31% | ~5.06 s |
| `ch130` | Medium | **7.09%** | 15.40% | 25.92% | ~8.50 s |
| `d198` | Large | **4.93%** | 58.96% | 62.57% | ~19.72 s |
| `rat575` | Large | **14.38%** | 261.50%* | 324.80%* | ~179.42 s |

*\*On `rat575`, 3-opt and Or-opt exhausted the 575,000-evaluation budget before reaching local optima due to $O(n^3)$ and $O(3n^2)$ neighbourhood pass costs, whereas 2-opt continued converging competitively.*

### Statistical Validation
* Pairwise **Wilcoxon signed-rank tests** ($\alpha = 0.05$) across all 15 method-instance pairs confirmed that **2-opt was statistically superior in all 10 comparisons involving 2-opt** ($p < 0.0001$).
* Between 3-opt and Or-opt, differences were non-significant on `eil51` ($p = 0.9590$) and `d198` ($p = 0.0961$), while 3-opt outperformed Or-opt on `kroA100`, `ch130`, and `rat575` ($p \le 0.0001$).

---

## Tech Stack & Repository Structure

* **Language & Libraries:** Python 3, NumPy, SciPy (Wilcoxon signed-rank tests), Pandas, Matplotlib
* **Environment:** Google Colaboratory

```text
├── notebooks/          # Experimental notebooks for baseline verification & 450 benchmark runs
├── results/            # Raw run logs, statistical test outputs, Convergence curves, boxplots, runtime & BKS gap scalability charts.
├── datasets/           # dataset used
└── README.md
