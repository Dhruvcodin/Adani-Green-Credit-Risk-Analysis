# Adani Green Energy – Credit Risk Analysis

## Overview

A quantitative credit risk assessment of Adani Green Energy Ltd. (NSE: ADANIGREEN), estimating its one-year Probability of Default (PD) through four complementary approaches using the Merton structural credit risk model.

**Evaluation Date:** 30 September 2026

## Methodology

- **Option-Implied Volatility:** Black-Scholes-Merton pricing, Newton-Raphson solver and volatility smile analysis.
- **Statistical Modelling:** GARCH(1,1) with Student-t distribution for volatility forecasting.
- **Machine Learning:** Random Forest regression for realised volatility prediction.
- **Credit Rating Analysis:** Reverse-engineered equity volatility using CARE Ratings default probabilities.
- **Accounting-Based Analysis:** Altman Z-score and Emerging Market Score for financial distress assessment.

## Key Results

| Approach | Equity Volatility | Distance to Default | PD (bps) |
|---|---:|---:|---:|
| Implied Volatility | 30.9% | 6.43 | 3.0 |
| GARCH(1,1) | 87.3% | 1.96 | 252.0 |
| Random Forest | 56.8% | 3.34 | 4.2 |
| CARE Rating (AA) | 64.9% | 2.86 | 21.0 |
| Altman Z-score | 93.1% | 1.78 | 374.0 |

## Key Findings

- Estimated one-year default probabilities ranging from 3 to 374 basis points across methodologies.
- Random Forest outperformed GARCH on out-of-sample volatility forecasting, with RMSE of 0.113 against 0.297.
- Identified volatility estimation as the primary driver of differences in structural default probabilities.
- Compared point-in-time and through-the-cycle credit risk measures.
- Identified model limitations arising from market illiquidity, leverage and historical price shocks.

## Data Sources

- National Stock Exchange (NSE)
- NSE F&O Bhavcopy Archives
- Financial Benchmarks India (FBIL)
- CARE Ratings (CareEdge)
- Adani Green Energy Annual Reports

## Tools and Technologies

Python | NumPy | Pandas | SciPy | Scikit-learn | ARCH | Statsmodels | Matplotlib | Jupyter Notebook

## Project Files

- [Jupyter Notebook](notebooks/Credit_Risk_Analysis.ipynb)
- [Python Source Code](src/credit_risk_analysis.py)
- [Technical Report](reports/Technical_Report.pdf)
- [Executive Summary](reports/Executive_Summary.pdf)

---

*Disclaimer: This project is intended for educational and research purposes only and does not constitute investment advice or a formal credit rating.*
