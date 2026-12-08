# Supply Chain — Delivery Performance Analysis

## Project Overview

An end-to-end data analysis and visualization project investigating supply chain delivery performance to identify delay patterns, evaluate shipping methods, and uncover opportunities for operational improvement.

The project covers data preparation, exploratory analysis, performance evaluation, time-series analysis, and interactive dashboard development.

## Interactive Dashboard

**[Explore the Live Dashboard](https://ruba-almns.github.io/Supply-Chain-Delivery-Performance-Analysis/)**

![Dashboard Preview](dashboard.png)

The dashboard features interactive reporting filters, key performance indicators, shipping method comparisons, geographic market performance, shipping duration distribution, and historical trends.

## Analytical Objectives

- Evaluate overall delivery performance.
- Identify shipping methods and markets with high late delivery rates.
- Investigate the relationship between order volume and delivery delays.
- Examine shipping duration and seasonal demand patterns.
- Assess delivery performance over time.

## Dataset

The analysis uses the publicly available DataCo SMART Supply Chain dataset.

| Dataset Information | Details |
|---|---|
| Original records | 180,519 |
| Analysis period | 2015–2017 |
| Unique orders within scope | 63,629 |
| Non-canceled orders analyzed | 60,860 |

The data was cleaned, validated, and transformed from order-item level to order level. Personal customer information was excluded.

Canceled orders were excluded from delivery performance calculations but retained for demand analysis.

**Source:** [Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) | [Original Dataset](https://doi.org/10.17632/8gx2fvg2k6.5)

Constante, F., Silva, F., & Pereira, A. (2019). DataCo SMART Supply Chain for Big Data Analysis. Mendeley Data, V5.

The original dataset is licensed under CC BY 4.0. The included cleaned dataset is a modified version of the original.

## Key Findings

| Performance Indicator | Result |
|---|---:|
| Orders analyzed | 60,860 |
| Late orders | 34,853 |
| Late delivery rate | 57.3% |
| Average shipping duration | 3.5 days |

- **Shipping performance:** First Class recorded the highest late delivery rate (100%), while Standard Class contributed the largest number of late orders.
- **Market performance:** Late delivery rates were relatively consistent across geographic markets.
- **Order volume:** Daily order volume showed virtually no linear correlation with late delivery rates.
- **Demand patterns:** October and December recorded approximately 7% higher demand than the overall monthly average.
- **Historical trends:** Annual late delivery rates remained relatively stable throughout the analysis period.

## Business Recommendations

- Investigate shipping processes and scheduled delivery targets, particularly for First Class and Second Class.
- Prioritize Standard Class improvements due to its high contribution to total late orders.
- Monitor potential seasonal demand increases to support operational planning.
- Track both late delivery counts and rates when evaluating performance.

## Limitations

The dataset's real-world authenticity has not been independently verified. Differences in geographic market coverage and the limited historical period should be considered when interpreting results.

The analysis identifies patterns and associations rather than causal relationships.

## Tools & Technologies

Python · Pandas · NumPy · Matplotlib · Seaborn · Plotly · Google Colab · GitHub Pages

## Repository Structure

| File | Description |
|---|---|
| analysis_code.ipynb | Complete analytical workflow and dashboard code |
| cleaned_data.csv | Prepared order-level dataset |
| index.html | Interactive dashboard |
| dashboard.png | Dashboard preview |
| README.md | Project documentation |

## How to Run

1. Download the original CSV from the dataset source.
2. Open analysis_code.ipynb in Google Colab.
3. Run the notebook and upload the original CSV when prompted.
4. Export and open the generated HTML dashboard.

Alternatively, access the live dashboard directly without running the code.

## Acknowledgments

Developed as a capstone project for the Data Visualization and Storytelling program at SDAIA Academy, applying analytical and visualization techniques to a supply chain business case.
