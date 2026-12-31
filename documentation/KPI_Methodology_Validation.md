# NexaTel Customer Churn Analytics
## KPI Methodology and Validation Notes

### 1. Purpose

This document records the calculation methodology, validation results, and data limitations associated with the ten KPIs developed for the NexaTel Customer Churn Analytics project.

All monetary values are expressed in Indian Rupees (INR).

---

### 2. KPI Definitions and Calculation Methods

| KPI | Calculation Method | Final Result |
|---|---|---:|
| Customer Churn Rate | (Churned Customers / Total Customers) × 100 | 18.45% |
| Customer Retention Rate | (Active Customers / Total Customers) × 100 | 81.55% |
| Average Monthly ARPU | Arithmetic mean of monthly revenue per billed customer across billing months | ₹1,284.10 |
| Historical CLV Proxy | Average cumulative historical billed revenue per customer with billing records | ₹16,828.45 |
| Revenue Associated with Churned Customers | Sum of available historical customer revenue for churned customers | ₹18,682,650.26 |
| Monthly Recurring Revenue | Sum of monthly-normalised revenue from active subscriptions | ₹14,920,323.00 |
| First Contact Resolution | (Tickets Resolved at First Contact / Eligible Tickets) × 100 | 40.41% |
| Average Resolution Time | Mean recorded ticket resolution time | 16.04 hours |
| Contract Renewal Rate | (Successful Renewals / Contracts with Recorded Renewal Outcomes) × 100 | 80.10% |
| Average Customer Tenure | Mean customer tenure in months | 84.72 months |

---

### 3. Data Coverage and Methodological Limitations

#### KPI 3 – Average Monthly ARPU

- The billing dataset contains 146 billing months.
- Simple average monthly ARPU: ₹1,284.10.
- Weighted monthly ARPU across all billed customer-months: ₹1,744.82.
- The simple average gives each billing month equal weight, whereas the weighted measure gives more weight to months with more billed customers.
- The project KPI uses the simple average monthly ARPU.

#### KPI 4 – Historical Customer Lifetime Value Proxy

- The calculated value is ₹16,828.45.
- The calculation covers 10,169 customers with available billing records, compared with 19,000 customers in the customer dataset.
- This metric represents average cumulative historical billed revenue per customer with billing records.
- It is a historical revenue proxy, not a predictive customer lifetime value model.

#### KPI 5 – Revenue Associated with Churned Customers

- Total churned customers: 3,506.
- Churned customers with available revenue records: 1,773.
- Churned customers without matched revenue records: 1,733.
- Revenue coverage: 50.57%.
- The reported ₹18,682,650.26 represents historical billed revenue associated with churned customers with available billing data.
- It should not be interpreted as confirmed future revenue loss.

#### KPI 6 – Monthly Recurring Revenue

- Active subscription records: 16,930.
- Unique customers with active subscriptions: 15,674.
- Customers with multiple active subscriptions: 1,256.
- MRR is calculated at the subscription level, with recurring revenue expressed on a monthly basis.
- Multiple active subscriptions are counted separately to avoid excluding legitimate subscription revenue.
- Thirty-four active subscriptions have unmatched plan IDs. Their recorded monthly charges were included in the calculation, and the mapping limitation should be considered when interpreting the result.

#### KPI 8 – Average Resolution Time

- Average recorded resolution time: 16.04 hours.
- Tickets with recorded resolution times: 18,124.
- Tickets with missing resolution times: 13,366.
- The average is calculated using tickets with available resolution-time values.
- Missing values are not treated as zero.

#### KPI 9 – Contract Renewal Rate

- Contracts with recorded renewal outcomes: 7,418.
- Successful renewals: 5,942.
- Unsuccessful renewals: 1,476.
- The renewal rate uses contracts with recorded renewal outcomes as its denominator.
- Pending and unresolved contract statuses are excluded.

---

### 4. Validation Summary

The KPI summary CSV was independently checked for structural integrity.

| Validation Check | Result |
|---|---:|
| Total KPI records | 10 |
| Unique KPI IDs | 10 |
| Duplicate KPI IDs | 0 |
| Missing values | 0 |
| KPI IDs covered | 1–10 |
| Summary CSV existence | Confirmed |

Additional numerical validation confirmed:

- Customer churn and retention rates reconcile with the 19,000-customer population.
- Historical CLV proxy was independently recalculated and matched the original result.
- Churned customer revenue was independently summed and matched the original result.
- First Contact Resolution, Average Resolution Time, Contract Renewal Rate, and Average Customer Tenure matched their existing notebook calculations.
- KPI 3 was corrected in the final summary CSV from ₹16,828.45 to ₹1,284.10.

---

### 5. Conclusion

The ten KPI calculations have been reviewed and the summary dataset has passed structural integrity checks.

The identified coverage limitations and methodological definitions should be retained when interpreting the results and designing the Power BI dashboard.

The final KPI summary is stored in:

`reports/nexatel_kpi_summary.csv`

