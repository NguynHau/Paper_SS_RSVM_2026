# Gap Safe Screening Rules for Fast Training of Robust Support Vector Machines under Feature Noise

This repository contains the source code, experimental implementations,
results, statistical analyses, and figures associated with the study of
**Dynamic Safe Screening for Robust Support Vector Machines (SS-RSVM)**.

Three versions of the computational study are preserved in this repository:

- **Version 1.0**: Original implementation and exploratory experiments (Breast Cancer, Spambase).
- **Version 2.0**: Revised implementation, expanded multi-dataset/multi-solver benchmark (`4,320` runs), and TOST equivalence analyses.
- **Version 3.0**: Latest study with DPP-cached formulations, duality-gap tracking, updated iteration ceilings, and the **normalized uncertainty-radius sweep** ($\rho = t \cdot \rho_{\text{crit}}$, `1,080` additional runs).

All versions are preserved to support transparency, historical reference,
and full reproducibility.

---

## Repository Structure

```text
Paper_SS_RSVM_2026/
│
├── v1.0/
│   ├── images/                     # Original figures (Breast Cancer, Spambase)
│   ├── src/
│   │   ├── notebooks/              # Original Colab/Jupyter notebooks
│   │   └── python/                 # Standalone Python scripts
│   ├── requirements.txt
│   └── README.md                   # Documentation for Version 1.0
│
├── v2.0/
│   ├── Paper_SS-RSVM_final.ipynb   # Version 2.0 experimental pipeline
│   ├── results/                    # 4,320-run CSV results & TOST summaries
│   ├── figures/                    # Version 2.0 PDF figures
│   ├── requirements.txt
│   └── README.md                   # Documentation for Version 2.0
│
├── v3.0/
│   ├── Paper_SS_RSVM_final.ipynb   # Latest pipeline (main benchmark + rho sweep)
│   ├── results/
│   │   ├── master_results.csv
│   │   ├── fastness_results.csv
│   │   ├── objective_accuracy_results.csv
│   │   ├── objective_accuracy_results_summary.csv
│   │   ├── rho_sweep_results.csv
│   │   ├── rho_sweep_summary.csv
│   │   ├── rho_sweep_fastness_results.csv
│   │   └── rho_sweep_metrics_summary.csv
│   ├── figures/
│   │   ├── performance_analysis.pdf
│   │   ├── objective_difference.pdf
│   │   ├── accuracy_difference.pdf
│   │   ├── rho_sweep_performance.pdf
│   │   └── combined_rho_sweep_analysis.pdf
│   ├── requirements.txt
│   └── README.md                   # Documentation for Version 3.0
│
├── README.md                       # Overview of the complete repository
├── LICENSE                         # Repository license
└── .gitignore                      # Ignored files and directories
```

---

# Version 1.0

Version 1.0 preserves the original SS-RSVM implementation and exploratory
experimental study on the **Breast Cancer** and **Spambase** datasets,
evaluating screening rates, computational time, and repeated-run behavior.

- Directory: `v1.0/`
- Documentation: [`v1.0/README.md`](v1.0/README.md)

---

# Version 2.0

Version 2.0 contains the revised experimental study across `svmguide1`,
`phishing`, and `ijcnn1` with `SCS` and `CVXOPT`, cold/warm starts, multiple
regularization ($C$) and uncertainty ($\rho$) settings, paired Wilcoxon tests,
and TOST predictive equivalence analyses.

- Directory: `v2.0/`
- Documentation: [`v2.0/README.md`](v2.0/README.md)

---

# Version 3.0 (Primary / Latest)

Version 3.0 is the current primary version of the repository. Building upon
Version 2.0, it adds:

- DPP-cached CVXPY problem construction (`_PROBLEM_CACHE`) and higher solver
  iteration limits (`max_iters = 20,000`)
- Explicit normalized duality-gap recording (`Baseline_GAP_N`, `Screening_GAP_N`,
  `Gap_Delta`)
- Full **Normalized Uncertainty-Radius Sweep** ($\rho = t \cdot \rho_{\text{crit}}$
  for $t \in \{0.0, 0.1, 0.3, 0.5, 0.7, 0.9\}$) across `svmguide1`, `phishing`,
  and `ijcnn1` (`1,080` paired runs)
- Updated statistical summaries (`72/72 = 100.0%` TOST equivalence across
  Objective, Accuracy, AUC, and F1) and combined sweep figures

- Directory: `v3.0/`
- Documentation: [`v3.0/README.md`](v3.0/README.md)

---

# Version Comparison

| Feature | Version 1.0 | Version 2.0 | Version 3.0 |
|:--|:--|:--|:--|
| Purpose | Original study | Revised study | Final extended study |
| R-SVM | Yes | Yes | Yes (DPP-cached) |
| Safe Screening | Yes | Dynamic Safe Screening | Dynamic Safe Screening |
| Datasets | Breast Cancer, Spambase | `svmguide1`, `phishing`, `ijcnn1` | `svmguide1`, `phishing`, `ijcnn1` |
| Solvers | SCS | SCS, CVXOPT | SCS, CVXOPT |
| Cold-start & Warm-start | Original experiments | Yes | Yes |
| Main Benchmark Runs | Exploratory | 4,320 | 4,320 |
| Normalized $\rho$-Sweep | No | No | Yes (1,080 runs) |
| Duality-Gap Telemetry | No | No | Yes (`GAP_N`, `Gap_Delta`) |
| Statistical Analysis | Original analysis | Paired Wilcoxon + TOST | Paired Wilcoxon + TOST |
| Predictive Equivalence | No | Yes | Yes (100.0% across 72 groups) |
| Stored CSV Results | Limited | Complete | Complete + $\rho$-Sweep |
| Generated Figures | Yes | Yes | Yes + Combined Sweep |
| Current Primary Version | No | No | **Yes** |

---

# Reproducibility

- **Version 1.0**: Follow [`v1.0/README.md`](v1.0/README.md) and install `v1.0/requirements.txt`.
- **Version 2.0**: Follow [`v2.0/README.md`](v2.0/README.md) and install `v2.0/requirements.txt`.
- **Version 3.0 (Recommended)**: Follow [`v3.0/README.md`](v3.0/README.md) and install `v3.0/requirements.txt`.

The CSV files stored under `v3.0/results/` (and `v2.0/results/`) allow all
reported tables, statistical tests, and publication figures to be reproduced
directly without re-running the multi-hour optimization suite.

---

# Getting Started

```bash
# Navigate to Version 3.0
cd v3.0
pip install -r requirements.txt
```

Then open `v3.0/Paper_SS_RSVM_final.ipynb` in Jupyter or Google Colab.

---

# Computational Environment

The Version 2.0 and Version 3.0 benchmarks were executed on Google Colab
(Python CPU runtime, ~12.7 GB RAM) and verified locally on:

- CPU: Intel Core i5-12500H (2.50 GHz)
- RAM: 8 GB

---

# Citation

If you use the implementation, experimental results, or figures from this
repository, please cite the corresponding paper. Bibliographic details will be
updated upon publication.

---

# License

This repository is distributed under the license specified in [`LICENSE`](LICENSE).
