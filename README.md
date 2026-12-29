# Closing the SDG 7 Gap: Where Should Energy Investment Go?

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20wrangling-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-K--means-F7931E?logo=scikitlearn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-dashboard-3F4F75?logo=plotly&logoColor=white)
![Data: CC BY 4.0](https://img.shields.io/badge/data-CC%20BY%204.0-lightgrey)

An end-to-end analytics project on **UN Sustainable Development Goal 7** (affordable and clean energy). It ranks 173 countries by how far they are from SDG 7, explains what the hardest-hit countries have in common, projects who will miss universal electricity access in 2030, and recommends where clean-energy investment should go first.

**Business question:** which countries face the greatest challenges in achieving SDG 7, what factors are linked to them, and where should investment go first? The analysis takes the point of view of an impact fund or a development bank.

![Priority matrix: need versus finance received](figures/fig09_priority.png)

## Key findings

- **The challenge is concentrated.** 44 countries are "high challenge" on a four-part SDG 7 Challenge Index. 13 of the 15 furthest from SDG 7 are in Sub-Saharan Africa, led by South Sudan, Liberia, Guinea-Bissau, Somalia and Niger.
- **Low income and tropical location go with high challenge.** The index correlates with GDP per capita at ρ = −0.70 (Spearman), 71% of low-income countries are high challenge, and 38 of the 44 are tropical. These are associations, not causes.
- **Four profiles need four different levers.** K-means (k = 4) separates countries with full access and low-carbon power, full access and fossil power, partial access, and deep energy poverty. The deep-energy-poverty group (25 countries) holds 59% of the people without electricity.
- **47 countries are off track for 2030.** A per-country linear trend, back-tested with a mean absolute error of 4.1 points (against 12.2 for a naive forecast), projects 47 countries short of universal access in 2030 and 11 still below 50%.
- **Finance has not followed need.** High-challenge countries hold 69% of the people without electricity but received 26% of recorded international clean-energy finance. The ten top-priority countries hold 239 million people without electricity and received 6.7%.

## Approach

| Step | What was done | Tools |
|---|---|---|
| Data engineering | 3,649 country-year rows (176 countries, 2000–2020): logged cleaning decisions, a 30% missing-value rule, IQR outlier capping, KNN imputation for clustering only | pandas, NumPy, scikit-learn |
| Feature design | **SDG 7 Challenge Index**: four gaps (no electricity, no clean cooking, non-low-carbon electricity, energy intensity), min–max scaled and averaged to a 0–100 score; robustness checks on the design choices | pandas |
| Descriptive | Ranking, distributions and 2000–2019 trends | Matplotlib |
| Diagnostic | Spearman correlation, Mann-Whitney and Kruskal-Wallis tests | SciPy |
| Segmentation | K-means in a `StandardScaler` pipeline, k chosen with the elbow method | scikit-learn |
| Predictive | Least-squares trend per country (2010–2020) projected to 2030, back-tested on 2000–2009 → 2019 | NumPy |
| Prescriptive | Priority score (need, scale, trajectory) compared with finance received → three investment tiers and a lever per profile | pandas |
| Communication | Three-page interactive dashboard with filters by tier and profile | Plotly |

## Visuals

| Who is furthest from SDG 7 | Four energy profiles (K-means) |
|---|---|
| ![Top 15 countries](figures/fig02_top15.png) | ![K-means profiles](figures/fig07_clusters.png) |
| **Who will miss universal access in 2030** | **Dashboard: where to invest first** |
| ![2030 projection](figures/fig08_projection.png) | ![Dashboard page 3](figures/fig12_dashboard_page3.png) |

The **interactive dashboard** is a single HTML file: [`docs/index.html`](docs/index.html). Download it and open it in a web browser (it needs an internet connection for the map).

## Recommendations

1. **Where:** concessional finance first for the ten Tier 1 countries (Niger, South Sudan, Chad, Burkina Faso, Mozambique, Burundi, Madagascar, Nigeria, Somalia, Malawi), project preparation in the 44 Tier 2 countries, monitoring for the rest.
2. **How:** the lever that fits each profile: solar home systems, mini-grids and clean cooking for deep energy poverty; grid extension with renewables for partial access; commercial finance where access is already universal.
3. **Watch:** one KPI, the yearly gain in access needed against the gain actually achieved. Tier 1 countries need 4.4 to 9.2 points a year; on recent trends they add between −0.2 and 2.3.

## Repository structure

```
closing-the-sdg7-gap/
├── data/
│   ├── global-data-on-sustainable-energy.csv   original Kaggle dataset
│   └── README.md                               source and licence
├── notebooks/
│   └── sdg7_analysis.ipynb                     full analysis, with findings after each step
├── figures/                                    charts produced by the notebook
├── outputs/                                    dashboard tables and the dashboard (HTML)
├── docs/
│   └── index.html                              interactive dashboard
├── report/
│   ├── sdg7_report.pdf                         full written report
│   └── sdg7_slides.pdf                         presentation slides
├── requirements.txt
└── LICENSE
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/sdg7_analysis.ipynb
```

Run all cells. The notebook reads `data/global-data-on-sustainable-energy.csv` and writes the charts to `figures/` and the dashboard to `outputs/`. It also runs in **Google Colab**: open the notebook there and choose the CSV when the first code cell shows an upload button.

## Data

[Global Data on Sustainable Energy (2000–2020)](https://www.kaggle.com/datasets/anshtanwar/global-data-on-sustainable-energy) by anshtanwar on Kaggle, shared under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) licence. It covers all six official SDG 7 indicators.

**Limitations:** the DR Congo and Tanzania are missing from the dataset, the series end in 2020, population is estimated from density and land area, the projection is a straight line, and the finance variable covers international public flows only.

## About

Completed for the Business Analytics & Intelligence module at Atlantic Technological University (ATU), Ireland, in December 2026, building on an earlier descriptive project on the same dataset. The full method, robustness checks and references are in the [report](report/sdg7_report.pdf).

**Author:** Hebert Frangiotti
