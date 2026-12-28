"# PSM-and-DID-project-marketing-analytics" 
# Causal Lift of an Offline Campaign: PSM + Difference-in-Differences

Lab 8, DS 4115 Marketing Analytics, United International University (Fall 2026)

**Mushfiqur Rahman** · ID 0152330090 · Section BB

## Overview
Offline campaigns are rarely randomised, so exposed customers may already spend more. This project estimates the campaign's effect with 1:1 propensity score matching (PSM) followed by a Difference-in-Differences (DiD) regression.

The data are synthetic: 2,400 customers, four regions, pre- and post-campaign periods, and a true lift of 14.50 per customer.

## Results
| Model | Estimated lift | Error from true 14.50 |
|---|---|---|
| Naive DiD (unmatched) | 15.40 | 0.90 |
| PSM + DiD (matched) | 14.61 (95% CI 12.91 to 16.30) | 0.11 |

- Matching kept 309 pairs. 123 of 432 treated customers were dropped, so the estimate applies to the matched sample.
- All four checked covariates have an absolute SMD below 0.10 after matching.
- Regional lift: East 16.25, West 16.16, South 14.10, North 13.15.

## Dashboards
### Tableau
![Tableau dashboard](tableau_dashboard.png)

### Power BI
![Power BI dashboard](powerbi_dashboard.png)

In this screenshot the trend chart lists Post-Campaign before Pre-Campaign, so read it from right to left.

## Files
| File | Description |
|---|---|
| `Lab8_PSM_DiD_Causal_Inference.ipynb` | Data generation, matching and DiD models |
| `psm_covariate_balance.csv` | Balance before and after matching |
| `did_region_trends.csv` | Average spend by region, group and period |
| `did_regional_lift.csv` | DiD lift by region |
| `PSM_and_DID_project_Marketing_analytics.pbix` | Power BI dashboard |
| `Lab8_Causal_Inference_Tableau.twbx` | Tableau dashboard |
| `Lab8_Report_0152330090.pdf` | Lab report |

## How to run
```bash
pip install pandas numpy scikit-learn statsmodels jupyter
jupyter notebook Lab8_PSM_DiD_Causal_Inference.ipynb
```
Run all cells from top to bottom. The notebook writes the CSV files to the working folder.

## Limitations
Parallel trends cannot be tested with a single pre-campaign period, and the estimate assumes no unmeasured confounding.
