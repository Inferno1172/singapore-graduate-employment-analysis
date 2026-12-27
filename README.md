# Singapore Graduate Employment Analysis

A collaborative data analysis project comparing employment outcomes and economic trends for computing and non-computing graduates in Singapore. It combines graduate employment survey data (2012–2022) with supplementary industry employment change, GDP and recruitment analyses.

**Technologies:** Python, pandas, NumPy, Matplotlib, Seaborn

**Academic module:** Programming for Data Analytics (Singapore Polytechnic)

## Approach

- Integrate two survey tables, correct inconsistent data types and university names, and handle missing employment or salary information.
- Use degree-name classification rules to distinguish computing, non-computing, hybrid and selected prestigious non-computing programmes.
- Compare gross monthly salary and employment outcomes using distribution plots, time series, university-level comparisons and heatmaps.
- Analyse supplementary industry employment change, GDP and recruitment-rate series to contextualise graduate outcomes.

## Findings

- The cleaned survey dataset contains 4,540 records spanning 2012–2022.
- The median of reported programme-level gross monthly median salaries is SGD 4,285 for computing and SGD 3,450 for the general non-computing category, a difference of SGD 835 (24.2%). The separately classified prestigious non-computing category has a median of SGD 5,000.
- Industry-level notebooks explore the impact of economic disruptions and longer-term growth patterns alongside graduate salary and employment trends.

Results are descriptive, not causal. Programme-level salary statistics are not individual graduate earnings, and the underlying survey coverage and rule-based programme classifications affect the comparisons.

## Repository structure

- [`surveys.ipynb`](surveys.ipynb) — graduate employment and salary analysis.
- [`Industry_employment.ipynb`](Industry_employment.ipynb) — industry employment change.
- [`Industry_gdp.ipynb`](Industry_gdp.ipynb) — GDP comparisons.
- [`Industry_recruitment.ipynb`](Industry_recruitment.ipynb) — recruitment-rate comparisons.
- `datasets/` — the five CSV inputs used by the notebooks.

## Getting started

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn
jupyter notebook
```

Start Jupyter from the repository root, keep the supplied `datasets/` directory in place, and open the notebook for the analysis you wish to reproduce. Run all cells in order.
