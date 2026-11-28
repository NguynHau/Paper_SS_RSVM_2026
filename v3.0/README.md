# Dynamic Safe Screening for Robust Support Vector Machines — Version 3.0

This directory contains the Version 3.0 implementation, experimental results,
normalized uncertainty-radius sweep ($\rho$-sweep) study, statistical analyses,
and figures for **Dynamic Safe Screening for Robust Support Vector Machines (R-SVM)**.

Version 3.0 extends Version 2.0 with:

- Normalized duality-gap tracking (`Baseline_GAP_N`, `Screening_GAP_N`, `Gap_Delta`)
- Updated DPP-cached CVXPY formulations and higher iteration ceilings (`max_iters = 20,000`)
- A dedicated **Normalized Uncertainty-Radius Sweep** ($\rho = t \cdot \rho_{\text{crit}}$)
  evaluating screening scalability and robustness trade-offs across $t \in \{0.0, 0.1, 0.3, 0.5, 0.7, 0.9\}$
- Expanded result tables and combined sweep visualizations

The supplied experimental CSV files allow all reported statistical analyses and
figures to be reproduced without rerunning the full optimization benchmark.

---

## Version 3.0 Structure

```text
v3.0/
├── README.md
│   └── Documentation and reproduction instructions for Version 3.0.
│
├── Paper_SS_RSVM_final.ipynb
│   └── Complete Version 3.0 notebook containing DPP-cached R-SVM,
│       Dynamic Safe Screening, main benchmark, rho-sweep benchmark,
│       statistical analyses, and figure generation.
│
├── requirements.txt
│   └── Python dependencies required to run the Version 3.0 notebook.
│
├── results/
│   ├── master_results.csv
│   │   └── Complete 4,320-run main benchmark across datasets, solvers,
│   │       warm-start modes, C, rho, methods, and 30 random seeds
│   │       (including Baseline_GAP_N and Screening_GAP_N).
│   │
│   ├── fastness_results.csv
│   │   └── Aggregated computational-efficiency and speedup results
│   │       across 72 paired configurations with Wilcoxon p-values.
│   │
│   ├── objective_accuracy_results.csv
│   │   └── Paired TOST predictive-equivalence comparisons (Objective,
│   │       Accuracy, AUC, F1) and Gap_Delta between baseline and screened R-SVM.
│   │
│   ├── objective_accuracy_results_summary.csv
│   │   └── Summary of predictive-equivalence pass rates (72/72 = 100.0%).
│   │
│   ├── rho_sweep_results.csv
│   │   └── Raw 1,080-run uncertainty-radius sweep results across
│   │       3 datasets × 6 t-values × 30 seeds × 2 methods.
│   │
│   ├── rho_sweep_summary.csv
│   │   └── Aggregated rho-sweep summary with screening rates, speedups,
│   │       Wilcoxon p-values, and relative metric differences.
│   │
│   ├── rho_sweep_fastness_results.csv
│   │   └── Computational efficiency and iteration-reduction table
│   │       for the normalized rho-sweep study.
│   │
│   └── rho_sweep_metrics_summary.csv
│       └── Mean ± Std predictive metrics (Objective, Accuracy, AUC, F1)
│           and paired differences across all rho-sweep settings.
│
└── figures/
    ├── performance_analysis.pdf
    ├── objective_difference.pdf
    ├── accuracy_difference.pdf
    ├── rho_sweep_performance.pdf
    └── combined_rho_sweep_analysis.pdf
        └── Publication figures generated from Version 3.0 results.
```

---

# 1. Method

Version 3.0 implements the **Robust Support Vector Machine (R-SVM)** under
$\ell_2$-ball feature perturbations ($\|\Delta x_i\|_2 \le \rho$) together with
the **Dynamic Safe Screening** algorithm (`SS-RSVM`).

Using the primal-dual gap $G(w, \alpha) = P(w) - D(\alpha)$ and safe ball
radius $R = \sqrt{2 G(w, \alpha)}$, each training sample $i \in \mathcal{F}$ is
evaluated against upper and lower margin bounds:

- $LB_i = y_i (x_i^\top w) - \rho_i (\|w\|_2 + R) - R \|x_i\|_2$
- $UB_i = y_i (x_i^\top w) - \rho_i \max(\|w\|_2 - R, 0) + R \|x_i\|_2$

Samples with $LB_i > 1$ are safely eliminated ($\alpha_i^* = 0$, set $\mathcal{R}$),
and samples with $UB_i < 1$ are safely fixed at their upper box constraint
($\alpha_i^* = C$, set $\mathcal{S}$), leaving only the undecided boundary set
$\mathcal{F}$ for free optimization.

In Version 3.0, the CVXPY problem structure is parameterized and cached via
Disciplined Parametrized Programming (DPP) (`_PROBLEM_CACHE`) to minimize
canonicalization overhead across repeated subproblem solves.

---

# 2. Main Benchmark Setup

## 2.1 Datasets

| Dataset | Samples ($n$) | Features ($d$) | Positive Fraction |
|:--|--:|--:|--:|
| `svmguide1` | 3,089 | 4 | 0.647 |
| `phishing` | 11,055 | 68 | 0.557 |
| `ijcnn1` | 49,990 | 22 | 0.097 |

## 2.2 Data Preprocessing & Splits

- Features are standardized using `StandardScaler` fit on the training split.
- Each of the 30 random seeds (`1..30`) partitions the dataset into:
  - Training set: **64%**
  - Validation set: **16%** (used for decision threshold tuning via F1)
  - Test set: **20%** (used for final Objective, Accuracy, AUC, and F1 evaluation)

## 2.3 Experimental Grid

- **Solvers**: `SCS`, `CVXOPT`
- **Initialization Strategies**: Cold-start (`WarmStart=False`), Warm-start (`WarmStart=True`)
- **Regularization ($C$)**: $\{0.01, 0.05, 0.1\}$
- **Uncertainty Radius ($\rho$)**: $\{0.0, 0.05\}$
- **Methods**: `Baseline` (full R-SVM), `Screening` (Dynamic Safe Screening)
- **Random Seeds**: 30 matched paired splits (`1..30`)

Total main benchmark runs:
$$3 \times 2 \times 2 \times 3 \times 2 \times 2 \times 30 = 4,320 \text{ runs}$$

---

# 3. Normalized Uncertainty-Radius Sweep ($\rho = t \cdot \rho_{\text{crit}}$)

To systematically characterize how screening efficiency behaves as feature noise
uncertainty grows from nominal ($\rho = 0$) toward the critical collapse regime,
Version 3.0 introduces a normalized $\rho$-sweep experiment.

## 3.1 Critical Radius Definition

For each training split $(X_{\text{tr}}, y_{\text{tr}})$, the critical radius
is computed as:
$$\rho_{\text{crit}} = \frac{\|X_{\text{tr}}^\top y_{\text{tr}}\|_2}{n_{\text{tr}}}$$
Using the median $\rho_{\text{crit}}$ across the 30 seeds, $\rho$ is swept
over $t \in \{0.0, 0.1, 0.3, 0.5, 0.7, 0.9\}$ with $\rho = t \cdot \rho_{\text{crit}}$:

| Dataset | Tuned $C$ | Median $\rho_{\text{crit}}$ | Swept $\rho$ Values ($t \in \{0.0, 0.1, 0.3, 0.5, 0.7, 0.9\}$) |
|:--|--:|--:|:--|
| `svmguide1` | 0.05 | 1.865 | `0.0, 0.1865, 0.5596, 0.9326, 1.306, 1.679` |
| `phishing` | 0.01 | 2.269 | `0.0, 0.2269, 0.6807, 1.134, 1.588, 2.042` |
| `ijcnn1` | 0.001 | 1.857 | `0.0, 0.1857, 0.5571, 0.9284, 1.300, 1.671` |

## 3.2 Sweep Configuration

- **Solver**: `SCS` with `WarmStart = True`
- **Methods**: `Baseline`, `Screening`
- **Random Seeds**: 30 (`1..30`)
- **Total Sweep Runs**: $3 \times 6 \times 2 \times 30 = 1,080$ runs

---

# 4. Evaluation & Statistical Analysis

## 4.1 Computational Efficiency (`fastness_results.csv`, `rho_sweep_fastness_results.csv`)

- **Speedup**:
  $$\text{Speedup} = \frac{\text{Baseline Time}}{\text{Screening Solve Time} + \text{Screening Overhead Time}}$$
- **Statistical Test**: Two-sided paired Wilcoxon signed-rank test across the
  30 matched seeds per configuration.

## 4.2 Predictive Equivalence (`objective_accuracy_results.csv`, `objective_accuracy_results_summary.csv`)

- Paired **Two One-Sided Tests (TOST)** on Objective, Accuracy, AUC, and F1
  across all 72 experimental configurations ($\alpha = 0.05$, margin $\pm 0.01$).
- Version 3.0 achieves **72 / 72 (100.0%) statistical equivalence** across all
  four metrics.

---

# 5. Reproducing Version 3.0

## Step 1: Install Dependencies

```bash
pip install -r v3.0/requirements.txt
```

## Step 2: Reproduce Analyses & Figures from Stored CSVs

The precomputed CSV files in `v3.0/results/` contain all 4,320 main benchmark
records and 1,080 $\rho$-sweep records, allowing immediate regeneration of all
statistical summaries and publication figures without re-running the full
CVXPY optimization suite.

## Step 3: Re-run the Complete Benchmark

Open `v3.0/Paper_SS_RSVM_final.ipynb` in Google Colab or Jupyter and execute
all cells sequentially. Note that running all 5,400 optimization experiments
end-to-end is computationally intensive; the notebook includes checkpointing
and resume support.

---

# 6. License

Distributed under the license specified in the repository root `LICENSE`.
