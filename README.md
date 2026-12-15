# Copula-modelling-of-PD-and-LGD-models-for-Expected-Loss-analyses

## Dimitar Zhelezov, MSc in Mathematical Modelling in Economics



Are the default rate (PD) and the loss given default (LGD) of a loan portfolio dependent, and how much does this matter for the tail of the loss distribution?

This project measures the dependence between the 12-month default rate and the LGD of quarterly loan cohorts in two P2P consumer loan portfolios (**Estonia** and **Finland**) from Bondora / Go & Grow. It models the dependence with copulas and uses Monte Carlo simulation to compare the loss distribution with the independence assumption. Eurostat unemployment data are used as a second, independent source to check the link with the economy.

Final exam project, Mathematical Foundations of Machine Learning and AI – MSc Applied Mathematics, Sofia University.

---

## Key results

- **Measuring LGD is the hardest part.** The exposure at default is not in the data, so it is reconstructed from the annuity schedule, calibrated on fresh defaults. Using only loans with status "Defaulted" gives a biased sample; written-off and cured loans must be included.
- **The dependence depends on the regime.** Over the full period, Kendall's τ between default rate and LGD is close to zero. Before the 2020 structural break it is positive in both portfolios (τ ≈ 0.31–0.33), in line with the literature.
- **Dependence raises capital, not the mean.** Compared with independence, expected loss changes by about 0.3 percentage points, while economic capital (VaR 99.9% − EL) is 4–46% higher, depending on the copula family.
- **Model risk:** with 23–31 cohorts, AIC cannot clearly separate the Gaussian, Frank, Clayton and survival Clayton copulas, although their tail behaviour, and the resulting capital, differ a lot.
- **Unemployment** explains little of the co-movement: the levels are dominated by trends, and only the change in unemployment is significantly related to LGD (Estonia).

## Methods

1. Data cleaning (mixed Excel date formats), descriptive statistics and visualisation
2. 12-month default rates by quarterly cohort, with binomial standard errors
3. LGD: EAD reconstructed with the annuity formula, lag calibrated on fresh defaults, workout and selection-bias treatment
4. Merging with Eurostat unemployment on (country, quarter); Kendall's τ with macro variables
5. Dependence analysis: Kendall's τ, Spearman, Pearson, regime split, first differences
6. Copulas: pseudo-observations, Gaussian, Frank, Clayton and survival Clayton, fitted by inversion of Kendall's τ, compared by AIC and tail dependence; own implementation of densities and sampling (conditional inverse method)
7. Beta marginals fitted by maximum likelihood, checked with the Kolmogorov–Smirnov test
8. Monte Carlo simulation (200,000 scenarios): EL, VaR 99% / 99.9%, ES 99%, economic capital; analytical check of EL and convergence of the VaR estimate

## Data

| Source | Description | File |
|---|---|---|
| [Go & Grow / Bondora public statistics](https://goandgrow.eu/en/public-statistics/) | Loan-level data, 843,755 loans, 2009–2026 | `data/loan_dataset_investor.parquet` |
| [Eurostat `une_rt_q`](https://ec.europa.eu/eurostat/databrowser/view/une_rt_q/default/table) | Quarterly unemployment rate, seasonally adjusted, 15–74, Estonia and Finland | `data/eurostat_unemployment.csv` |

`loan_dataset_investor.parquet` is a converted copy of the original Excel file (downloaded on [date]), with the mixed date columns fixed (see Section 3.1 of the notebook). The original Excel file (140 MB) is not included because it exceeds GitHub's file size limit; to rebuild from it, put it in `data/` and delete the parquet file.

The loan data are © Go & Grow / Bondora and are included only to make the analysis reproducible. The Eurostat data are reused under Eurostat's reuse policy, with attribution.

## Repository structure

```
├── data/
│   ├── eurostat_unemployment.csv
│   └── loan_dataset_investor.parquet
├── Credit_Risk_Project.ipynb
├── LICENSE
└── README.md
```

## How to run

1. Clone the repository.
2. Install the packages (Python 3.13):

```
pip install numpy pandas scipy matplotlib pyarrow
```

`python-calamine` is only needed if you rebuild the data from the original Excel file.

3. Open `Credit_Risk_Project.ipynb` and run all cells (about 30 seconds).

## Author

Dimitar Zhelezov · [LinkedIn](https://www.linkedin.com/in/dimitarzhelezov) · [GitHub](https://github.com/dimiturzhelezov)
