# Olist E-Commerce Analytics — Customer Satisfaction & Delivery Performance

End-to-end BI/analytics project on the [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (~100k real orders, 2016–2018): from raw data integration in Python, through exploratory data mining, to an interactive Power BI dashboard used to answer one business question — **what drives bad customer reviews, and what can the company do about it?**

![Dashboard overview](powerbi/screenshots/dashboard_overview.png)

## What this project demonstrates

- **Data preparation (Python / pandas):** integration of 9 relational source tables into a single analytical master table (1 row = 1 order), data quality checks, geolocation pre-aggregation, feature engineering (delivery delay, distance bands, review flags) and export of a clean star-schema-ready dataset for BI.
- **Reporting (Power BI):** a 4-page interactive dashboard (Overview, Brazil map, Product categories, Logistics) built on a dimensional model with conditional/calculated columns — designed for non-technical users, with KPI cards, drill-down and regional filtering.
- **Data mining (CleverMiner — GUHA method):** association rule mining (4ft-Miner, SD4ft-Miner, CF-Miner) to find interpretable patterns behind bad reviews and late deliveries, including region-to-region comparison (São Paulo vs Rio de Janeiro).
- **Predictive modelling (scikit-learn):** interpretable decision trees for bad-review risk scoring, including a pre-delivery variant usable before the order is shipped (AUC ≈ 0.69).
- **Communicating results:** every analysis ends with a plain-language interpretation and a recommended business action.

## Key findings

| # | Finding | Evidence | Suggested action |
|---|---------|----------|------------------|
| 1 | Delivery delay over 30 days massively increases bad reviews | confidence 63 %, lift 4.9× | Alerting at T+25 days |
| 2 | Short distance + long delay = systemic fulfilment failure | confidence 73 % | Root-cause diagnostics |
| 3 | Rio de Janeiro + single product photo is a hidden risk profile | confidence 21 %, lift 1.6× | Require ≥ 2 photos for RJ listings |
| 4 | Regional asymmetry between SP and RJ customers | ratio-confidence > 1.5 | Region-specific expectations management |
| 5 | Categories such as `office_furniture` show anomalous review distributions | RelMax < 0.55 | Category QA review |
| 6 | Decision tree enables order-level risk scoring | AUC ≈ 0.69 | Score every order at checkout |

## Dashboard

| Page | Focus |
|------|-------|
| [Overview](powerbi/screenshots/dashboard_overview.png) | KPIs (99k orders, avg. rating 4.09, 8.1 % late, 14.7 % bad reviews), order trend, category table |
| [Brazil map](powerbi/screenshots/dashboard_brazil_map.png) | Regional distribution of orders and satisfaction |
| [Categories](powerbi/screenshots/dashboard_categories.png) | Product category performance |
| [Logistics](powerbi/screenshots/dashboard_logistics.png) | Delivery times, delays and distance effects |

Data model: [powerbi/screenshots/data_model.png](powerbi/screenshots/data_model.png) · Source file: [powerbi/Olist_Project.pbix](powerbi/Olist_Project.pbix)

## Repository structure

```
├── notebooks/
│   ├── 01_data_preparation.ipynb   # 9 raw tables → master table + BI exports
│   └── 02_data_mining.ipynb        # GUHA rule mining + decision trees
├── data/
│   ├── raw/                        # place Kaggle CSVs here (not tracked)
│   └── processed/                  # small lookup/summary outputs (tracked)
├── powerbi/
│   ├── Olist_Project.pbix          # Power BI report
│   ├── screenshots/                # dashboard pages + data model
│   └── TRANSLATION_GUIDE.md        # SK → EN label mapping for the dashboard
└── requirements.txt
```

## Reproducing the analysis

1. Download the [Kaggle dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and place the 9 CSV files in `data/raw/`.
2. Install dependencies: `pip install -r requirements.txt`
3. Run `notebooks/01_data_preparation.ipynb` — regenerates all processed outputs, including the large `orders_master.csv` and `ds_matrix.csv` (excluded from the repo for size).
4. Run `notebooks/02_data_mining.ipynb` for the mining and modelling part.
5. Open `powerbi/Olist_Project.pbix` in Power BI Desktop (data source: `data/processed/`).

*The Power BI dashboard labels are currently in Slovak — [`powerbi/TRANSLATION_GUIDE.md`](powerbi/TRANSLATION_GUIDE.md) contains the full English mapping for renaming in Power BI Desktop.*

## Tech stack

Python (pandas, NumPy, scikit-learn, seaborn, matplotlib) · CleverMiner (GUHA data mining) · Power BI · Jupyter

---

**Tomáš Virba** · [github.com/virbatom](https://github.com/virbatom)
