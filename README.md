# Olist E-Commerce Analytics: Customer Satisfaction & Delivery Performance

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.x-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-F7931E?logo=scikit-learn&logoColor=white)
![CleverMiner](https://img.shields.io/badge/CleverMiner-GUHA%20mining-3D5A80)
![Power BI](https://img.shields.io/badge/Power%20BI-4--page%20dashboard-F2C811?logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

End-to-end BI/analytics project on the [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (~100k real orders, 2016–2018): from raw data integration in Python, through exploratory data mining, to an interactive Power BI dashboard used to answer one business question — **what drives bad customer reviews, and what can the company do about it?**

> **Author:** Tomáš Virba — Econometrics & Operations Research, Prague
> University of Economics and Business (VŠE)

![Dashboard overview](powerbi/screenshots/dashboard_overview.png)

---

## Project at a Glance

| Detail | Value |
|---|---|
| **Dataset size** | 99,441 orders (2016–2018), 9 relational tables |
| **Data source** | [Kaggle — Brazilian E-Commerce by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) |
| **Targets** | `bad_review` (score ≤ 2), `late_flag` (delivered after estimate) |
| **Reporting** | 4-page interactive Power BI dashboard on a dimensional model |
| **Data mining** | GUHA method — 4ft-Miner, SD4ft-Miner, CF-Miner (CleverMiner) |
| **Models** | Interpretable decision trees (post-delivery + pre-delivery variant) |
| **Best result** | **Delay > 30 days → 63 % bad reviews (lift 4.9×)**; risk-scoring tree AUC ≈ 0.69 |

---

## Objective

Answer one business question — what drives bad customer reviews, and what can the company do about it — through three deliverables:

1. **Reporting** — build a clean analytical master table (1 row = 1 order) and a 4-page Power BI dashboard for management, designed for non-technical users
2. **Data mining** — find interpretable patterns behind bad reviews and late deliveries with GUHA association rules, including region-to-region comparison (São Paulo vs Rio de Janeiro)
3. **Predictive modelling** — build interpretable decision trees for bad-review risk scoring, including a pre-delivery variant usable before the order is shipped

---

## Repository Structure

```
olist-ecommerce-analytics/
├── notebooks/
│   ├── 01_data_preparation.ipynb   # 9 raw tables → master table + BI exports
│   └── 02_data_mining.ipynb        # GUHA rule mining + decision trees
├── data/
│   ├── raw/                        # place Kaggle CSVs here (not tracked)
│   └── processed/                  # small lookup/summary outputs (tracked)
├── powerbi/
│   ├── Olist_Project.pbix          # Power BI report
│   └── screenshots/                # dashboard pages + data model
├── requirements.txt
└── README.md
```

---

## Dataset

The Kaggle dataset consists of 9 linked tables (orders, order items, payments, reviews, products, sellers, customers, geolocation, category translation). The preparation notebook integrates them into analysis-ready outputs:

| Output file | Rows | Usage |
|---|---|---|
| `orders_master.csv` | 99,441 | Power BI fact table (1 row = 1 order) |
| `zip_geo_lookup.csv` | 19,015 | Power BI dimension (maps) |
| `state_summary.csv` | 27 | State-level descriptive statistics |
| `ds_matrix.csv` | 95,346 | Categorized matrix for CleverMiner |

Engineered features include `delivery_days`, `delay_vs_estimate_days`, `late_flag`, `bad_review`, haversine `distance_km`, `same_state` and `freight_ratio`.

---

## Methodology

### 1. Data preparation (Python / pandas)
Integration of 9 relational source tables into a single analytical master table (1 row = 1 order), data quality checks, geolocation pre-aggregation (1 M → 19 k rows), feature engineering (delivery delay, distance bands, review flags) and export of a clean star-schema-ready dataset for BI.

### 2. Reporting (Power BI)
A 4-page interactive dashboard (Overview, Brazil map, Product categories, Logistics) built on a dimensional model with a dedicated `DimDate` date dimension and conditional/calculated columns — designed for non-technical users, with KPI cards, drill-down and regional filtering.

### 3. Data mining (CleverMiner — GUHA method)
Association rule mining (4ft-Miner, SD4ft-Miner, CF-Miner) to find interpretable patterns behind bad reviews and late deliveries, including region-to-region comparison (São Paulo vs Rio de Janeiro).

### 4. Predictive modelling (scikit-learn)
Interpretable decision trees for bad-review risk scoring, including a pre-delivery variant usable before the order is shipped (AUC ≈ 0.69). Every analysis ends with a plain-language interpretation and a recommended business action.

---

## Power BI Dashboard

| Page | Focus |
|------|-------|
| [Overview](powerbi/screenshots/dashboard_overview.png) | KPIs (99k orders, avg. rating 4.09, 8.1 % late, 14.7 % bad reviews), order trend, category table |
| [Brazil map](powerbi/screenshots/dashboard_brazil_map.png) | Regional distribution of orders and satisfaction |
| [Categories](powerbi/screenshots/dashboard_categories.png) | Product category performance |
| [Logistics](powerbi/screenshots/dashboard_logistics.png) | Delivery times, delays and distance effects |

Data model: [powerbi/screenshots/data_model.png](powerbi/screenshots/data_model.png) · Source file: [powerbi/Olist_Project.pbix](powerbi/Olist_Project.pbix)

---

## Results

| # | Finding | Evidence | Suggested action |
|---|---------|----------|------------------|
| 1 | Delivery delay over 30 days massively increases bad reviews | confidence 63 %, lift 4.9× | Alerting at T+25 days |
| 2 | Short distance + long delay = systemic fulfilment failure | confidence 73 % | Root-cause diagnostics |
| 3 | Rio de Janeiro + single product photo is a hidden risk profile | confidence 21 %, lift 1.6× | Require ≥ 2 photos for RJ listings |
| 4 | Regional asymmetry between SP and RJ customers | ratio-confidence > 1.5 | Region-specific expectations management |
| 5 | Categories such as `office_furniture` show anomalous review distributions | RelMax < 0.55 | Category QA review |
| 6 | Decision tree enables order-level risk scoring | AUC ≈ 0.69 | Score every order at checkout |

---

## Tech Stack

- **Python 3.10+**
- **pandas**, **NumPy** — data manipulation
- **matplotlib**, **seaborn** — visualization
- **scikit-learn** — decision trees, train/test split, ROC AUC
- **CleverMiner** — GUHA data mining (4ft-Miner, SD4ft-Miner, CF-Miner)
- **Power BI** — dimensional model, DAX date dimension, interactive dashboard

---

## How to Run

### Option 1 — explore without running
Browse the notebooks directly on GitHub and the dashboard via the [screenshots](powerbi/screenshots), or open [`powerbi/Olist_Project.pbix`](powerbi/Olist_Project.pbix) in Power BI Desktop.

### Option 2 — reproduce the analysis locally

```bash
# 1. Clone the repository
git clone https://github.com/virbatom/olist-ecommerce-analytics.git
cd olist-ecommerce-analytics

# 2. Download the Kaggle dataset and place the 9 CSVs in data/raw/
#    https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

# 3. (Recommended) create a virtual environment
python -m venv .venv
source .venv/bin/activate          # on Windows: .venv\Scripts\activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Run the notebooks in order
jupyter notebook notebooks/01_data_preparation.ipynb
```

Running `01_data_preparation.ipynb` regenerates all processed outputs, including the large `orders_master.csv` and `ds_matrix.csv` (excluded from the repo for size). Then run `02_data_mining.ipynb` for the mining and modelling part.

---

## Key Takeaways

1. **Delay is the dominant driver of dissatisfaction.** Delivery over 30 days generates 63 % bad reviews (4.9× baseline); when the distance is short at the same time, the rate rises to 73 % — a systemic failure, not a geographic constraint.
2. **Non-logistics risk factors exist too.** Rio de Janeiro combined with a single product photo forms a hidden risk profile (+60 % over baseline) that Olist can act on through listing policies.
3. **Regions behave differently under identical conditions.** For the same order profile, RJ customers are up to 1.66× more likely to leave a bad review than SP customers.
4. **Risk can be scored before dispatch.** The pre-delivery tree (AUC 0.58) identifies risky orders from region + freight ratio + category alone; the post-delivery tree (AUC 0.69) confirms delay explains almost everything.
5. **Findings translate into actions** — alerting at T+25 days, minimum photo requirements for RJ listings, and category-level QA reviews.

---

## Contact

Built by **Tomáš Virba**

- GitHub: [@virbatom](https://github.com/virbatom)

If you find issues or have suggestions, feel free to open an Issue or PR.

---

*This project was developed for educational and portfolio purposes. The data
is a public Kaggle dataset; findings are illustrative and not affiliated with
Olist.*
