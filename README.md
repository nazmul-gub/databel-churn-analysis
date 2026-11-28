# Databel Customer Churn Analysis

An Excel-based churn analysis of a telecom customer base: data preparation, segmentation, and churn-reason breakdown.

**Workbook:** `databel_churn_analysis.xlsx`

---

## Headline Results

| Metric | Value |
|---|---|
| Total customers | 6,687 |
| Churned customers | 1,796 |
| **Churn rate** | **26.9%** |
| Monthly charges lost to churn | ~$66K of ~$207.5K (about 32%) |
| Avg monthly charge, churned vs. all | $36.80 vs. $31.03 |

---

## Key Findings

| Driver | Segment | Churn rate |
|---|---|---|
| **Contract type** | Month-to-month | 46.3% |
| | One year | 11.3% |
| | Two year | 2.8% |
| **Tenure** | Months 1-12 | 47.7% |
| | Months 13-24 | 29.5% |
| | Months 61-72 | 7.0% |
| **Customer service calls** | 0 calls | 8.9% |
| | 1 call | 31.3% |
| | 2 calls | 36.6% |
| | 3 calls | 87.5% |
| | 4+ calls | ~99.8% |
| **Age** | Senior | 38.2% |
| | Non-senior | 24.3% |
| | Ages 79-85 | 43.8% |
| **Payment method** | Credit card | 14.5% |
| | Direct debit | 34.5% |
| | Paper check | 38.0% |
| **Unlimited data plan** | Yes | 32.1% |
| | No | 16.1% |

**Why customers leave** (1,769 churned customers have a recorded reason):

| Category | Share of churned |
|---|---|
| Competitor (better offer, better devices, more data, faster speeds) | 45.5% |
| Attitude (support/provider) | 16.2% |
| Dissatisfaction (product/service) | 16.2% |
| Price | 11.3% |
| Other | 10.8% |

Top individual reasons: *Competitor made better offer* (303), *Competitor had better devices* (297), *Attitude of support person* (203).

---

## Workbook Structure

| Sheet | Contents |
|---|---|
| `Databel - Customer` | Cleaned customer-level table (6,687 rows, 30 columns), one row per customer |
| `Databel - Aggregate` | Aggregated table (6,669 rows, 23 columns) with `Total Customers`, `Churned Customers` and average-charge fields by segment, used to feed pivots |
| `Churn Analysis` | Pivot tables and charts: churn by demographics, age band, data consumption, state, tenure, contract type, and GB download |
| `Customer Pivots` | Overall totals and churn-reason breakdown, including the competitor sub-split |
| `Overview` | Summary KPIs (total, churned, churn rate) and churn by demographic group |

### Key columns (customer table)

- **Identifiers:** `Customer ID`, `Phone Number`, `State`
- **Target:** `Churn Label` (Yes/No), `Churned` (1/0)
- **Tenure and value:** `Account Length (in months)`, `Monthly Charge`, `Total Charges`, `Contract Type`, `Payment Method`
- **Usage:** `Local Calls/Mins`, `Intl Calls/Mins`, `Avg Monthly GB Download`, `Unlimited Data Plan`, `Intl Plan`
- **Friction signals:** `Customer Service Calls`, `Extra Data Charges`, `Extra International Charges`
- **Demographics:** `Gender`, `Age`, `Under 30`, `Senior`
- **Churn reason (churned customers only):** `Churn Category`, `Churn Reason`

---

## Definitions

- **Churned:** `Churn Label = "Yes"`, encoded as `Churned = 1`.
- **Churn rate:** churned customers ÷ total customers in the segment.
- **Senior / Under 30:** flags derived from `Age`; the `Demographics` field groups customers into Senior, Under 30, or Other.
- **Grouped Consumption:** average monthly GB download banded into *Less than 5 GB*, *Between 5 and 10 GB*, and *10 or more GB*.

---

## Method

1. **Prepare data:** load, clean, and structure the customer table as an Excel Table; derive `Churned`, age bands, tenure bands, and consumption groups.
2. **Aggregate:** build the aggregate table of customer counts and average charges by segment.
3. **Pivot:** calculate churn rate by contract, tenure, age, state, payment method, plan, and consumption.
4. **Explain:** break down churn category and reason among churned customers.
5. **Summarize:** surface headline KPIs on the `Overview` sheet.

---

## Data Quality Notes

- **Pivot aggregation:** several pivots use *Sum of Churn Rate %* over a per-row rate field. Where a pivot shows a single segment's rate, that is fine. Where it nests two dimensions (for example contract type within tenure band), summing can inflate values (month-to-month appears as ~82% in one block). The figures in this README were recomputed as customer-level averages from the raw table. Use *Average* or a calculated field (churned ÷ customers) in pivots.
- **Missing reasons:** `Churn Category` and `Churn Reason` are blank for non-churned customers (expected). 27 churned customers also have no recorded reason.
- **Small samples:** California shows 63.2% churn but on only 68 customers (43 churned). Treat state-level rates as directional, especially for low-volume states.
- **Row count mismatch:** the age-band pivot totals 6,669 customers vs. 6,687 in the customer table, so about 18 customers are missing from that pivot (likely blank or out-of-range ages in the aggregate table).
- **Gender:** 7 customers are recorded as "Prefer not to say".

---

## Caveats and Interpretation

- **Correlation, not causation.** Contract type, tenure and payment method are strong predictors, but the data doesn't prove that changing them reduces churn. Test with a controlled intervention.
- **Possible reverse causality on service calls.** Customers who have already decided to leave may call support more (to cancel or complain), so the 3+ call segment may reflect a symptom rather than a cause. Check call timing relative to the churn date before acting on it.
- **Snapshot data.** The dataset has no event dates, so tenure-based churn is cumulative, not a time-windowed monthly rate. Cohort and survival analysis isn't possible without start and end dates.
- **Confounding.** Segments overlap (for example seniors may skew toward certain contract or payment types). Cross-tab before concluding any single factor is the driver.

---

## Recommended Actions

1. **Contract migration:** offer incentives to move month-to-month customers to annual terms.
2. **First-year onboarding:** target months 1-12, where nearly half of customers leave.
3. **Service escalation:** trigger a retention workflow on a customer's second service call, before they reach three.
4. **Payment method nudges:** encourage credit card or autopay enrollment where appropriate, and investigate why direct debit and paper-check customers churn more.
5. **Competitive response:** review offer and device competitiveness, since competitors drive nearly half of stated reasons.
6. **Senior-focused retention:** design targeted support and offers for the 69+ age groups.

---

## How to Use

1. Open `databel_churn_analysis.xlsx` in Excel.
2. Review `Overview` for headline KPIs, then `Churn Analysis` and `Customer Pivots` for detail.
3. To refresh pivots after changing data: **Data → Refresh All**.
4. To extend the analysis, build new pivots from the `Databel - Customer` table (`Churned` as the value field, averaged).
