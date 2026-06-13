# 🎯 Multi-Table Merge & RFM Customer Segmentation
### End-to-End Customer Intelligence Pipeline using Python & Pandas

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical-orange?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Charts-red?logo=python)
![OpenPyXL](https://img.shields.io/badge/OpenPyXL-Excel%20Export-brightgreen)
![Status](https://img.shields.io/badge/Status-Complete-success)

---

## 📌 Project Overview

This project builds a **production-grade RFM Customer Segmentation pipeline** by merging
3 separate data tables — customers, orders, and products — cleaning each one independently,
joining them into a master DataFrame, and scoring every customer using the
**Recency · Frequency · Monetary (RFM)** framework.

The final output is a **colour-coded 5-sheet Excel report** with 3 embedded Matplotlib
charts and a business narrative identifying Champions, Loyal, At-Risk, Needs Attention,
and Lost customers — ready to hand to a marketing or sales team.

---

## 🎯 Business Problem

Every retail or e-commerce business needs to answer:

> **"Who are my best customers — and who is about to leave?"**

RFM answers that question quantitatively. This pipeline takes raw, messy data from
3 separate sources and produces a segmentation report that tells you exactly:

- Which customers to reward with VIP treatment (Champions)
- Which customers to re-engage before they churn (At Risk)
- Which customers signed up but never bought (Inactive)
- Which product categories generate the most revenue
- How monthly revenue has trended over time

---

## 🗂️ Dataset — 3 Input Tables

### Table 1 — customers.csv (20 rows × 6 columns)
| Column | Type | Known Issues |
|---|---|---|
| customer_id | str | Clean — primary key |
| customer_name | str | Mixed casing, whitespace (`"  bob CHEN"`, `"CAROL White"`) |
| email | str | 1 invalid email (no `@` symbol) |
| signup_date | str | Needs datetime parsing |
| country | str | 5 variants: `USA`, `US`, `UK`, `GB`, `FR`, `France`, `United States` |
| segment | str | Retail / Wholesale — needs standardisation |

### Table 2 — orders.csv (~45 rows × 6 columns)
| Column | Type | Known Issues |
|---|---|---|
| order_id | int | 1 duplicate |
| customer_id | str | 1 null, 1 orphan (C099 not in customers) |
| product_id | str | Foreign key to products table |
| order_date | str | Needs datetime parsing |
| quantity | float | 1 null value |
| status | str | Inconsistent casing |

### Table 3 — products.csv (10 rows × 5 columns)
| Column | Type | Notes |
|---|---|---|
| product_id | str | Primary key — lookup/dimension table |
| product_name | str | 10 tech products |
| category | str | 6 categories |
| unit_price | float | Clean |
| cost_price | float | Used to calculate gross margin % |

---

## 🔧 Full Pipeline Breakdown

### Phase 1 — Data Generation & Loading
Simulate realistic messy data across 3 tables and load with validation.
- `np.random.seed(99)` — reproducible dataset
- `Path.mkdir(parents=True, exist_ok=True)` — safe folder creation
- `pd.Timestamp("2024-04-30")` — pinned snapshot date for reproducible recency
- Custom `load_table()` function — wraps `pd.read_csv()` with `try/except` for `FileNotFoundError` and `EmptyDataError`
- `sys.exit(1)` — fail fast with readable message instead of cryptic traceback

### Phase 2 — Clean Each Table Independently
**Rule: Always clean before merging — never merge then clean**

**customers table:**
- `.str.strip().str.title()` — fix casing and whitespace on `customer_name` and `segment`
- `dict.map().fillna()` — normalise 5 country variants to 3 clean names
- `.str.contains("@", na=False)` — flag invalid email with `email_valid` column
- `pd.to_datetime()` — parse `signup_date`

**orders table:**
- `dropna(subset=["customer_id"])` — remove unattributable rows
- `.isin()` filter — remove orphan orders (customer C099 not in customers table)
- `drop_duplicates(subset=["order_id"], keep="first")` — remove duplicate orders
- `fillna(median).astype(int)` — fill null quantity
- `pd.to_datetime(errors="coerce")` — parse order dates
- `.str.strip().str.title()` — standardise status column

**products table:**
- `.str.strip()` and `.str.title()` — clean text columns
- `margin_pct = (unit_price - cost_price) / unit_price × 100` — derive gross margin

### Phase 3 — Multi-Table Merge (The Core Skill)

Understanding all 4 join types:
```
INNER  → only rows where key exists in BOTH tables
LEFT   → ALL rows from left + matching from right
RIGHT  → ALL rows from right + matching from left
OUTER  → ALL rows from BOTH tables, NaN where no match
```

**Merge 1: orders LEFT JOIN products**
- `pd.merge(df_orders, df_products, on="product_id", how="left", validate="m:1")`
- `validate="m:1"` — raises `MergeError` if product_id has duplicates in products table
- Brings `unit_price`, `category`, `margin_pct` onto every order row

**Merge 2: customers LEFT JOIN enriched_orders**
- `pd.merge(df_customers, df_orders_enriched, on="customer_id", how="left", validate="1:m", indicator=True)`
- `validate="1:m"` — one customer to many orders
- `indicator=True` — adds `_merge` column (`"both"`, `"left_only"`, `"right_only"`)
- `_merge == "left_only"` — identifies customers who never ordered

### Phase 4 — Window Functions with `.transform()`

**The key distinction:**
```
.groupby().agg()       → REDUCES: one row per group (summary table)
.groupby().transform() → BROADCASTS: keeps all original rows, adds group value
```

4 window columns added:
- `customer_total_revenue` — each customer's total spend, broadcast to every order row
- `order_pct_of_customer` — what % of customer's total this single order represents
- `cumulative_revenue` — running cumulative spend per customer (time-ordered)
- `country_revenue_share_pct` — each order's % of its country's total revenue

### Phase 5 — RFM Scoring

**RFM Framework:**
```
R = RECENCY    : Days since last order   → Lower = better (bought recently)
F = FREQUENCY  : Number of orders total  → Higher = better (buys often)
M = MONETARY   : Total spend             → Higher = better (spends more)
```

- `groupby().agg(last_order_date=("order_date","max"), frequency=..., monetary=...)` — raw RFM values
- `(SNAPSHOT_DATE - last_order_date).dt.days` — recency in days
- `pd.cut(bins=5, labels=[5,4,3,2,1])` — Recency scored **reversed** (recent = 5)
- `pd.cut(bins=5, labels=[1,2,3,4,5])` — Frequency and Monetary scored normally
- `rfm_score = r_score + f_score + m_score` — concatenated score string (`"555"`, `"432"`)
- `rfm_total = r×100 + f×10 + m` — weighted numeric score for sorting

### Phase 6 — Segment Assignment

Custom `assign_rfm_segment(row)` function applied with `df.apply(axis=1)`:

| Segment | Rule | Business Action |
|---|---|---|
| **Champion** | R≥4, F≥4, M≥4 | Reward with VIP treatment |
| **Loyal** | R≥3, F≥3 | Upsell and cross-sell |
| **At Risk** | R≤2, F≥3 | Launch re-engagement campaign |
| **Needs Attention** | R≥3, F≤2 | Nurture with targeted content |
| **Lost** | Low R and F | Re-engage or accept churn |
| **Inactive** | Never ordered | Trigger welcome-discount email |

### Phase 7 — KPI Summaries (4 Business Tables)
- Segment summary — count, avg recency, avg frequency, avg monetary, total revenue, revenue share %
- Top 10 customers by total spend with segment and RFM score
- Revenue by product category — total revenue, order count, units sold
- Monthly revenue trend — revenue and orders per month

### Phase 8 — Charts (3 Matplotlib Visualisations)
- Horizontal bar — Total revenue by customer segment (colour-coded by segment health)
- Vertical bar — Customer count per segment
- Line with fill — Monthly revenue trend with value labels
- `BytesIO()` buffer — all charts saved in-memory before embedding
- `make_chart_buffer(fig, dpi=150)` — reusable chart-to-buffer helper function

### Phase 9 — Excel Export (5 Sheets, Colour-Coded)
- `pd.ExcelWriter` with `openpyxl` engine — 5-sheet workbook
- `format_worksheet()` — reusable formatting function (headers, freeze, currency, alternating rows)
- `color_rfm_rows()` — per-segment row colour coding (Champions dark blue, At Risk orange, Lost red)
- `openpyxl.drawing.image.Image` — 3 charts embedded on dedicated Charts sheet
- `writer.book.move_sheet()` — reorder sheets so Charts appears first
- Timestamped filename: `rfm_report_YYYY_MM_DD_HHMM.xlsx`

---

## 📊 Key Functions Used

| Function | Purpose |
|---|---|
| `pd.merge(validate="m:1")` | Validated many-to-one join |
| `pd.merge(validate="1:m", indicator=True)` | One-to-many join with match indicator |
| `df[df["_merge"] == "left_only"]` | Find customers who never ordered |
| `.groupby().transform("sum")` | Broadcast group total to all rows |
| `.groupby().transform("cumsum")` | Running cumulative total per group |
| `pd.cut(bins=5, labels=..., duplicates="drop")` | Bin values into scored quintiles |
| `df.apply(func, axis=1)` | Apply function row-by-row |
| `(Timestamp - date_col).dt.days` | Recency in integer days |
| `df.nlargest(10, "monetary")` | Top 10 customers by spend |
| `BytesIO()` | In-memory chart buffer |
| `openpyxl.drawing.image.Image` | Embed chart into Excel |
| `PatternFill(fgColor=hex)` | Colour-code rows by segment |
| `writer.book.move_sheet()` | Reorder Excel sheets |
| `sys.exit(1)` | Fail fast with readable error |
| `Path.mkdir(parents=True)` | Safe folder creation |

---

## 📁 Project Structure

```
rfm-customer-segmentation/
│
├── Multi-table_merge_and_RFM_customer_segmentation.ipynb  ← Main notebook
├── requirements.txt                                         ← Dependencies
├── README.md                                                ← Documentation
│
├── data/
│   └── rfm/
│       ├── customers.csv    ← Auto-generated (run Cell 1)
│       ├── orders.csv       ← Auto-generated (run Cell 1)
│       └── products.csv     ← Auto-generated (run Cell 1)
│
└── output/
    └── rfm/
        └── rfm_report_YYYY_MM_DD_HHMM.xlsx  ← Generated report
```

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/amanupa786/rfm-customer-segmentation.git
cd rfm-customer-segmentation

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook "Multi-table_merge_and_RFM_customer_segmentation.ipynb"

# 4. Run all cells top to bottom
# Kernel → Restart & Run All

# Cell 1 generates the 3 CSV files automatically
# Final cell produces the Excel report in output/rfm/
```

---

## 📦 Requirements

```
pandas
numpy
matplotlib
openpyxl
jupyter
```

---

## 📈 Results

| Metric | Value |
|---|---|
| Tables merged | 3 (customers + orders + products) |
| Join types used | LEFT JOIN × 2 (with validation and indicator) |
| Data problems fixed | 6 (orphan order, duplicate, null qty, null customer_id, casing, country variants) |
| Window columns added | 4 (customer total, order %, cumulative, country share) |
| RFM segments assigned | 6 (Champion, Loyal, At Risk, Needs Attention, Lost, Inactive) |
| Charts generated | 3 (segment revenue, segment count, monthly trend) |
| Excel sheets | 5 (RFM Profiles, Segment Summary, Top 10, Category Revenue, Charts) |
| Output | Colour-coded Excel with embedded charts |

---

## 💡 Skills Demonstrated

- Multi-table merge with join type selection and validation (`validate=`, `indicator=True`)
- Identifying customers with no orders via `left_only` merge indicator
- Window functions with `.transform()` vs aggregation with `.agg()`
- RFM framework implementation from scratch using `pd.cut()` quintile scoring
- Custom segmentation function with `df.apply(axis=1)`
- Reusable helper functions (`load_table`, `format_worksheet`, `make_chart_buffer`)
- Segment-aware colour coding in Excel with `PatternFill`
- Production-grade error handling with `try/except` and `sys.exit(1)`

---

## 👤 Author

**Aman Kumar Upadhyay** — Data Analyst
Python | SQL | Power BI | DAX | Excel | Data Visualization

[![GitHub](https://img.shields.io/badge/GitHub-amanupa786-black?logo=github)](https://github.com/amanupa786)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-amanupa786-blue?logo=linkedin)](https://www.linkedin.com/in/amanupa786)

---

> 💬 *"Every customer has a story in your data. RFM helps you read it."*
