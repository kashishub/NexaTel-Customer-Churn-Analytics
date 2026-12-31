
cat > README.md <<'EOF'
# NexaTel Customer Churn Analytics

## Project Overview

NexaTel Customer Churn Analytics is an end-to-end data analytics project focused on understanding customer churn, retention, revenue performance, subscription behaviour, and customer experience for a telecommunications business.

The project uses Python, SQL, Jupyter Notebook, and Microsoft Power BI to clean and analyse datasets, calculate business KPIs, identify churn patterns, and present actionable insights through an interactive dashboard.

## Business Objectives

- Measure customer churn and retention.
- Identify customer segments and tenure groups with higher churn.
- Analyse subscription and billing performance.
- Understand the relationship between customer experience and churn.
- Evaluate retention campaign outcomes.
- Present key business metrics through an interactive dashboard.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and analysis |
| Pandas, NumPy | Data manipulation |
| Jupyter Notebook | Analysis workflow |
| SQL | Database schema and data analysis |
| Microsoft Power BI | Dashboard development and visualisation |
| Excel / CSV | Data storage and reporting |

## Project Workflow

1. Data Collection – Organised the original source datasets.
2. Data Cleaning – Processed datasets and addressed data-quality issues using Python.
3. Exploratory Data Analysis – Investigated churn, tenure, customer segments, billing, network quality, and retention campaigns.
4. KPI Analysis – Calculated and validated business performance metrics.
5. Dashboard Development – Built a five-page interactive Power BI dashboard.
6. Documentation – Prepared the project requirements, data dictionary, ERD, EDA observations, and KPI methodology.

## Key Business KPIs

| KPI | Result |
|---|---:|
| Total Customers | 19,000 |
| Customer Churn Rate | 18.45% |
| Customer Retention Rate | 81.55% |
| Monthly Recurring Revenue | ₹14,920,323 |
| Average Monthly ARPU | ₹1,284.10 |
| Historical CLV Proxy | ₹16,828.45 |
| First Contact Resolution Rate | 40.41% |
| Average Resolution Time | 16.04 hours |
| Contract Renewal Rate | 80.10% |

### KPI Interpretation Notes

- Historical CLV Proxy represents historical cumulative billed revenue per customer with billing records; it is not predictive customer lifetime value.
- Revenue associated with churned customers is historical billed revenue associated with matched churned customers, not confirmed future revenue loss.
- Retention campaign results are record-level observations and do not establish causal campaign effectiveness.
- KPI definitions, calculations, denominators, and validation limitations are documented in `documentation/KPI_Methodology_Validation.md`.

## Power BI Dashboard

The dashboard contains five report pages:

1. Executive Overview
2. Customer Churn Analysis
3. Revenue & Subscription Analysis
4. Customer Experience & Service Quality
5. Retention & Campaign Performance

Dashboard files:

- `dashboard/NexaTel_Customer_Churn_Analytics.pbix`
- `dashboard/NexaTel_Customer_Churn_Analytics.pdf`

The PBIX file requires Microsoft Power BI Desktop to open and interact with the report.

## Repository Structure

```text
NexaTel-Customer-Churn-Analytics/
├── charts/
├── dashboard/
├── data/
│   ├── raw/
│   └── cleaned/
├── documentation/
├── notebooks/
├── reports/
├── sql/
├── README.md
└── .gitignore
```

## Project Documentation

The `documentation/` folder contains:

- Project Requirements Document (PRD)
- Data Dictionary
- Entity Relationship Diagram (ERD)
- EDA Observations
- KPI Methodology and Validation

## Repository Contents

- Original and cleaned datasets
- Three Jupyter notebooks covering cleaning, EDA, and KPI calculations
- EDA visualisations
- SQL schema
- KPI summary reports
- Interactive Power BI dashboard and PDF export

## Disclaimer

This is an analytical project developed for learning and portfolio purposes. Findings represent patterns and associations in the available datasets and should not automatically be interpreted as causal relationships or future predictions.
EOF
