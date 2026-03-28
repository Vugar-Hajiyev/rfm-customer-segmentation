# Customer Segmentation Analysis · RFM Model

**Author:** Vugar Hajiyev · Data Analyst  
**Period:** January 2025 – December 2025  
**Stack:** GoogleSQL · BigQuery · Power BI  
**Dataset:** 287 unique customers · 994 transactions · 12 months  

---

## Overview

This project implements an end-to-end customer segmentation pipeline using the RFM (Recency, Frequency, Monetary) framework. Raw transactional data from 12 monthly CSV files was consolidated in Google BigQuery, scored using window functions, and visualized in an interactive Power BI dashboard connected to BigQuery via live connection.

The goal was to identify high-value customer segments, detect churn risk, and produce actionable business recommendations based on purchasing behavior patterns.

---

## Dashboard Preview

![RFM Dashboard](dashboard_screenshot.png)

---

## Architecture

```
12 monthly CSV files
        ↓
Google BigQuery
ETL via GoogleSQL (UNION ALL)
        ↓
RFM Scoring Pipeline
CTEs · ROW_NUMBER · NTILE(10)
        ↓
Segment Classification
CASE WHEN · 8 segments
        ↓
Power BI Dashboard
Live BigQuery connection
```

---

## SQL Pipeline

The pipeline consists of 6 sequential steps, each building on the previous:

| Step | Object               | Type  | Description                                                               |
| ---- | -------------------- | ----- | ------------------------------------------------------------------------- |
| 1    | `sales_2025`         | TABLE | UNION ALL of 12 monthly CSV tables                                        |
| 2    | `rfm_metrics`        | VIEW  | Recency (DATE_DIFF), Frequency (COUNT), Monetary (SUM) + ROW_NUMBER ranks |
| 3    | `rfm_scores`         | VIEW  | NTILE(10) decile scoring per RFM dimension                                |
| 4    | `rfm_total_scores`   | VIEW  | Composite score (r_score + f_score + m_score, max = 30)                   |
| 5    | `rfm_segments_final` | TABLE | CASE WHEN segment classification, BI-ready output                         |
| 6    | `monthly_revenue`    | VIEW  | Monthly revenue aggregation for trend analysis                            |

### Key SQL Techniques

- **CTEs** — modular query structure for readability and maintainability
- **DATE_DIFF** — recency calculation against a fixed analysis date
- **ROW_NUMBER()** — ranking customers per RFM dimension before decile assignment
- **NTILE(10)** — decile scoring ensuring equal-sized score buckets (1 = worst, 10 = best)
- **CASE WHEN** — business logic translating composite scores into named segments

### Scoring Logic

Each customer is evaluated across three behavioral dimensions:

| Dimension     | Definition                    | Direction       |
| ------------- | ----------------------------- | --------------- |
| **Recency**   | Days since last purchase      | Lower = better  |
| **Frequency** | Total number of transactions  | Higher = better |
| **Monetary**  | Total spend across all orders | Higher = better |

Customers are first ranked within each dimension using `ROW_NUMBER()`, then assigned a decile score via `NTILE(10)` — producing a score from 1 (worst) to 10 (best) per dimension. The three scores are summed into a single composite:

```
RFM Score = r_score + f_score + m_score  (range: 3–30)
```

Segment thresholds were set by dividing the 3–30 range into 8 roughly equal bands, with Champions requiring near-perfect scores across all three dimensions (≥ 28):

| Segment             | Score Range | Customers  | Revenue Share |
| ------------------- | ----------- | ---------- | ------------- |
| Champions           | ≥ 28        | 22 (7.67%) | 16.00%        |
| Loyal VIPs          | ≥ 24        | 41 (14.3%) | 23.85%        |
| Potential Loyalists | ≥ 20        | 41 (14.3%) | 18.59%        |
| Promising           | ≥ 16        | 45 (15.7%) | 16.53%        |
| Engaged             | ≥ 12        | 61 (21.3%) | 14.44%        |
| Requires Attention  | ≥ 8         | 32 (11.1%) | 5.97%         |
| At Risk             | ≥ 4         | 38 (13.2%) | 4.17%         |
| Lost/Inactive       | < 4         | 7 (2.4%)   | ~0.5%         |

---

## Key Business Findings

### 1. Champions are disproportionately valuable
22 Champions (7.67% of base) generate 16% of total revenue — a revenue-to-size ratio of **2.08x**. By comparison, Engaged customers represent 21.3% of the base but produce only 14.44% of revenue (ratio: 0.68x). This is consistent with the Pareto principle observed in customer analytics: a small top tier generates a disproportionate share of value. Losing one Champion has approximately **3x the revenue impact** of losing one Engaged customer.

### 2. Champions are underrepresented relative to scoring model expectations
With `NTILE(10)` scoring under a uniform customer distribution, approximately 10–15% of customers would statistically reach the top decile across all three dimensions simultaneously. Our Champions rate of 7.67% falls below this theoretical baseline — indicating the base is concentrated in mid-tier behavior. The business acquires customers effectively but has not yet built strong loyalty infrastructure to push them toward top-tier scores.

### 3. At-Risk segment is a near-term churn threat
38 customers (13.4% of base) have low recency scores but sufficient historical frequency and monetary value to avoid Lost/Inactive classification. Per established CRM research (Kumar & Reinartz, *Customer Relationship Management*, 3rd ed.), reactivating a lapsed customer costs 3–5x less than acquiring a new one. Even a 25% reactivation rate on this segment would recover ~9–10 customers at a fraction of acquisition cost.

### 4. Promising segment is the highest-growth opportunity
45 Promising customers (score 16–19) are 5–8 points away from Loyal VIPs (score ≥ 24) — achievable through 2–3 additional purchases. A 30% conversion rate would add ~13 new Loyal VIPs, increasing that segment by **32%** without any new customer acquisition spend.

### 5. August–October revenue decline requires root cause investigation
The Monthly Revenue Trend shows three consecutive months of decline (August → September → October). A single-month drop could be seasonal; three consecutive months indicates a structural issue — possibly reduced marketing activity, supply constraints, or a customer satisfaction problem during that period. This pattern cannot be explained by seasonality alone and warrants further investigation using order-level and campaign data.

---

## Strategic Recommendations

| Priority | Action                             | Segment        | Rationale                                                                                   |
| -------- | ---------------------------------- | -------------- | ------------------------------------------------------------------------------------------- |
| 1        | Loyalty program / VIP treatment    | Champions (22) | Highest revenue-per-customer ratio (2.08x). Retention cost is minimal vs. replacement cost. |
| 2        | Second-purchase incentive campaign | Promising (45) | Closest to Loyal VIP threshold. 30% conversion = +32% growth in top segments.               |
| 3        | Personalized win-back campaign     | At Risk (38)   | Reactivation costs 3–5x less than new acquisition. 25% success rate recovers ~10 customers. |
| 4        | Cross-sell / upsell campaign       | Engaged (61)   | Large segment, low revenue ratio (0.68x). Monetization opportunity without new acquisition. |

---

## Dashboard Features

- **4 KPI Cards:** Total Customers · Champions Count · At-Risk Count · Avg RFM Score
- **Segment Distribution:** Horizontal bar chart with conditional segment colors
- **Revenue Share by Segment:** Donut chart showing monetary contribution per segment
- **Monthly Revenue Trend:** Line chart showing full-year revenue dynamics (Jan–Dec 2025)
- **Live Connection:** Power BI connected directly to BigQuery — no manual data refresh required

---

## How to Reproduce

1. Upload monthly CSV files to Google BigQuery as separate tables (`sales202501` … `sales202512`)
2. Run SQL scripts in order: Step 1 → Step 6
3. Open Power BI Desktop → Get Data → Google BigQuery
4. Connect to `rfm_segments_final` and `monthly_revenue` views
5. Recreate visuals using `rfm_segment`, `monetary`, `recency`, `frequency` fields

---

## Files

```
rfm-customer-segmentation/
├── README.md
├── rfm_pipeline.sql        ← Full GoogleSQL pipeline (Steps 1–6)
├── dashboard_screenshot.png
```

---

## Author

**Vugar Hajiyev** · Data Analyst · Baku, Azerbaijan  
[LinkedIn](https://www.linkedin.com/in/vugar-hajiyev-a49a1a205/) · [GitHub](https://github.com/Vugar-Hajiyev)  
`Oracle SQL` · `PostgreSQL` · `BigQuery` · `Python` · `Power BI` · `DAX`
