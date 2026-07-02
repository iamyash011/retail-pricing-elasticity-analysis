# Price Elasticity & Promotion Effectiveness Analysis for Retail Sales

A portfolio-quality data analytics project measuring **category-level price elasticity of demand** and **causal promotional lift** using the [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) dataset. The analysis combines econometric modeling (log-log OLS regression) with quasi-causal inference (Difference-in-Differences) to produce actionable pricing and promotion strategy recommendations for a UK-based online retailer.

---

## Business Problem

The retailer uses discounts and promotions but does not know:
- **Which categories are truly price-sensitive** (elastic vs. inelastic demand)
- **Whether promotions generate incremental sales** or merely coincide with already high-demand periods (e.g., holiday season)

**Goal:** Build a pricing analytics framework that measures category-level price elasticity and causal promotional lift to support smarter discount allocation and margin protection.

---

## Key Findings

| Metric | Value |
|--------|-------|
| Transactions analyzed | 956,080 |
| Product categories | 15 |
| Time span | Dec 2009 – Dec 2011 |
| Significantly elastic categories | Identified via log-log regression |
| Average promotional lift | Estimated via DiD with seasonal controls |

### Strategy Matrix

Categories are classified into four strategic buckets based on their elasticity and promotional effectiveness:

| Bucket | Meaning | Action |
|--------|---------|--------|
| **Discount-Friendly Growth** | High elasticity + high promo lift | Aggressively promote |
| **Margin Protectors** | Low elasticity + low promo lift | Stop broad discounting |
| **Broken Promos** | High elasticity + low promo lift | Redesign promo mechanics |
| **Visibility Winners** | Low elasticity + high promo lift | Reduce discount depth, maintain marketing |

---

## Methodology

### Price Elasticity (Log-Log OLS)

```
log(Q_it) = β₀ + β₁·log(P_it) + β₂·Holiday_it + β₃·Month_FE + ε_it
```

- **β₁** = price elasticity of demand (key coefficient)
- Controls for month fixed effects and holiday seasonality
- Categories with < 30 weeks of data excluded for reliability
- Robustness check: with vs. without seasonal controls

### Promotion Proxy

No explicit promotion flag exists in the dataset. Promotions are **inferred** using a rolling price-drop rule:

> If a product's weekly average price is **>15% below** its 4-week rolling average, the week is flagged as promotional.

### Promotional Lift (Difference-in-Differences)

```
log(Q_it) = α + β₁·Promo_Active + β₂·Holiday + β₃·Month_FE + ε_it
```

- Controls for seasonality to isolate true incremental lift from coincidental holiday demand
- Pooled model (all categories) + individual category-level estimates
- Compares raw promo uplift vs. controlled incremental lift

---

## Project Structure

```
project_05/
│
├── data/
│   ├── raw/                          # Original UCI dataset
│   ├── processed/                    # Cleaned & aggregated data
│   │   ├── clean_transactions.csv
│   │   ├── analytical_category_week.csv
│   │   └── category_reference.csv
│   └── dashboard_exports/            # Power BI-ready CSVs
│       ├── category_elasticity_summary.csv
│       ├── promo_effect_summary.csv
│       ├── category_strategy_matrix.csv
│       ├── dashboard_timeseries.csv
│       └── dashboard_kpis.csv
│
├── notebooks/
│   ├── 01_data_cleaning_and_prep.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_price_elasticity_modeling.ipynb
│   ├── 04_promotion_effectiveness_did.ipynb
│   └── 05_business_strategy_synthesis.ipynb
│
├── outputs/
│   └── figures/                      # 15 publication-quality charts
│
├── venv/                             # Python virtual environment
├── requirements.txt
└── README.md
```

---

## How to Run

```bash
# 1. Create and activate virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS/Linux

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download dataset
# Place online_retail_II.xlsx in data/raw/

# 4. Run notebooks in order
jupyter notebook notebooks/
```

---

## Dashboard (Power BI)

Import the CSVs from `data/dashboard_exports/` into Power BI. The dashboard is designed as 3 pages:

**Page 1 — Executive Summary:** KPI cards, strategy scatter plot (elasticity × promo lift × revenue), recommendation table, revenue by strategy bucket.

**Page 2 — Price Elasticity Analysis:** Elasticity ranking bar chart, elasticity band breakdown, price vs. demand scatter, category summary table with significance.

**Page 3 — Promotion Effectiveness:** Promo lift by category, treated vs. control trend chart, promo frequency vs. lift scatter, effectiveness summary table.

---

## Technologies

- **Python 3.13** — pandas, numpy, statsmodels, scipy, matplotlib, seaborn, scikit-learn
- **Jupyter Notebooks** — reproducible analysis with inline visualizations
- **Power BI** — interactive executive dashboard (built separately from exported CSVs)

---

## Limitations

1. **Inferred promotions:** The promo flag is a price-drop proxy; real promotions include marketing campaigns and displays not captured in transaction data.
2. **Missing margin data:** Cannot compute profit impact of discount strategies.
3. **Substitution effects:** Cross-category cannibalization is not modeled.
4. **UK-only scope:** Results filtered to UK transactions to avoid currency confounders.
5. **2-year sample:** External validity to other periods should not be assumed.

---

## Resume Bullets

> - Built a category-level price elasticity framework using log-log OLS regression on 1M+ retail transactions, identifying elastic vs. inelastic product segments to guide discount allocation and protect margins.
> - Designed a Difference-in-Differences causal inference model to measure true incremental promotional lift, isolating seasonal confounders and quantifying promotional ROI across 15 product categories.
> - Developed a 4-quadrant pricing strategy matrix combining elasticity and promotional effectiveness, delivering actionable recommendations for merchandising discount strategy.
> - Created an interactive Power BI dashboard with executive KPIs, strategy scatter plots, and drill-through category analytics.

---

## Author

Built as a portfolio project for Data Analyst / Product Analyst roles.  
Dataset: [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
