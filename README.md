# 🧾 Retail Vendor Performance & Profitability Analytics

Analyzing vendor efficiency, profitability, and inventory performance to support strategic purchasing and inventory decisions using SQL, Python, and Power BI.

## 📌 Table of Contents
- [Overview](#overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Tools & Technologies](#tools--technologies)
- [Project Structure](#project-structure)
- [Data Cleaning & Preparation](#data-cleaning--preparation)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Research Questions & Key Findings](#research-questions--key-findings)
- [Dashboard](#dashboard)
- [How to Run This Project](#how-to-run-this-project)
- [Final Recommendations](#final-recommendations)
- [Author & Contact](#author--contact)

## Overview

This end-to-end data analytics project evaluates vendor performance and retail inventory trends to uncover actionable insights for purchasing, pricing, and inventory optimization. The workflow integrates SQL for ETL and data aggregation, Python for exploratory data analysis and hypothesis testing, and Power BI for interactive reporting.

## Business Problem

Effective inventory and sales management are essential for retail profitability. This project aims to:

- Identify underperforming brands that require pricing or promotional adjustments.
- Evaluate vendor contributions to overall sales and profitability.
- Assess the cost benefits of bulk purchasing.
- Identify inventory turnover inefficiencies and slow-moving stock.
- Statistically validate differences in vendor profit margins.

## Dataset

- Multiple CSV files containing sales, vendor, and inventory records, stored in the `data/` directory.
- An aggregated vendor summary table generated from the ingested data for further analysis.

## Tools & Technologies

| Tool | Application |
|---|---|
| SQL | ETL, Common Table Expressions (CTEs), joins, filtering, and aggregation |
| Python | Data cleaning, exploratory analysis, and statistical testing |
| Pandas | Data manipulation and transformation |
| Matplotlib & Seaborn | Data visualization and correlation analysis |
| SciPy | Hypothesis testing |
| Power BI | Interactive dashboards and business reporting |
| GitHub | Version control and project documentation |

## Project Structure

```text
retail-vendor-performance-analytics/
├── README.md
├── .gitignore
├── requirements.txt
├── Vendor Performance Report.pdf
├── data/                         # Source CSV files
├── notebooks/
│   ├── exploratory_data_analysis.ipynb
│   └── vendor_performance_analysis.ipynb
├── scripts/
│   ├── ingestion_db.py
│   └── get_vendor_summary.py
└── dashboard/
    ├── vendor_performance_dashboard.pbix
    └── vendor_performance_dashboard.png
```

## Data Cleaning & Preparation

- Excluded records with gross profit ≤ 0, profit margin ≤ 0, or sales quantity = 0 from the filtered profitability analysis.
- Created aggregated summary tables containing vendor-level performance metrics.
- Converted data types, handled outliers, and merged relevant lookup tables.

## Exploratory Data Analysis (EDA)

### Negative and Zero Values
- **Gross Profit:** Minimum of -52,002.78, indicating loss-making sales.
- **Profit Margin:** Minimum of negative infinity (-∞), indicating an undefined margin associated with a zero denominator.
- **Unsold Inventory:** Identified stock that may indicate slow-moving products.

### Outlier Detection
- High freight costs reaching approximately 257K.
- Unusually high purchase and actual prices.

### Correlation Analysis

| Variables | Observation |
|---|---|
| Purchase Price & Profit | Weak correlation |
| Purchase Quantity & Sales Quantity | Strong positive correlation (0.999) |
| Profit Margin & Sales Price | Weak negative correlation (-0.179) |

## Research Questions & Key Findings

| Research Question | Key Finding |
|---|---|
| Which brands require promotional support? | 198 brands with low sales and high profit margins. |
| How concentrated is vendor procurement? | The top 10 vendors account for 65.69% of purchases, indicating dependency risk. |
| Does bulk purchasing reduce costs? | Large orders showed 72% per-unit cost savings. |
| How much capital is tied up in unsold inventory? | Approximately $2.71 million. |
| How do vendor profitability groups compare? | High-performing vendor group: 31.17% mean margin; low-performing vendor group: 41.55% mean margin. |
| Are differences in vendor margins statistically significant? | Hypothesis testing indicated a statistically significant difference, supporting differentiated vendor strategies. |

## Dashboard

The Power BI dashboard summarizes retail sales, procurement, profitability, and inventory performance.

![Retail Vendor Performance & Profitability Analytics Dashboard](dashboard/vendor_performance_dashboard.png)

### Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Sales | $441.41M |
| Total Purchase | $307.34M |
| Gross Profit | $134.07M |
| Profit Margin | 38.7% |
| Unsold Capital | $2.71M |

### Dashboard Visuals

- Purchase contribution by the top 10 vendors (65.7%, rounded).
- Top vendors and brands by sales.
- Low-performing vendors.
- Low-performing brands identified through sales and profit margin analysis.

[View Power BI Dashboard File](dashboard/vendor_performance_dashboard.pbix)

## How to Run This Project

1. Clone the repository (replace `yourusername` with your GitHub username):

   ```bash
   git clone https://github.com/yourusername/retail-vendor-performance-analytics.git
   cd retail-vendor-performance-analytics
   ```

2. Install the required Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Place the source CSV files in the `data/` folder and run the ingestion script:

   ```bash
   python scripts/ingestion_db.py
   ```

4. Generate the vendor summary table:

   ```bash
   python scripts/get_vendor_summary.py
   ```

5. Open and execute the Jupyter notebooks in order:
   - `notebooks/exploratory_data_analysis.ipynb`
   - `notebooks/vendor_performance_analysis.ipynb`

6. Open `dashboard/vendor_performance_dashboard.pbix` in Power BI Desktop.

## Final Recommendations

- Diversify the vendor base to minimize procurement dependency risk.
- Optimize bulk purchasing strategies while considering inventory demand.
- Review pricing and promotional strategies for slow-moving, high-margin brands.
- Clear unsold inventory strategically to release tied-up working capital.
- Improve targeted marketing for underperforming vendors and brands.

## Author & Contact

**Poonam Dongre**  
Aspiring Data Analyst | Microsoft Certified: PL-300 & DP-900

<https://www.linkedin.com/in/poonam-suvarnakar-870a343b8/>
<img width="849" height="492" alt="image" src="https://github.com/user-attachments/assets/c3e6c4e4-8a57-410e-ac7b-a07d544ab1e8" />


