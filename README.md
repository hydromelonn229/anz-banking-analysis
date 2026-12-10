# ANZ Banking Data Analysis

## Overview

This project analyzes 3 months of synthetic ANZ banking transaction data in Power BI (`ANZ_Banking_Analysis.pbip`) using a Power Query data-cleaning pipeline, a Star Schema semantic model, and a 4-page dashboard aligned to four core banking business questions.

- **Dataset:** `prateekmaj21/anz-banking-data` (`data/ANZ.csv`)
- **Scope:** 12,043 transactions across 100 unique customers (ages 18 to 78) in Australia (AUD)
- **Time Period:** August 1, 2018 to October 31, 2018 (91 active transaction days; August 16, 2018 had no transactions)

---

## Business Requirements

1. **Customer Spending and Channel Behavior (Product and Retail Strategy)**
   - How do transaction volume and average/median spend vary across transaction channels, age brackets, and gender?
   - When do transactions peak by day of week and hour of day?
   - How does card-present vs. card-not-present (online) usage differ across age groups?

2. **Annual Salary Estimation and Cash-Flow Health (Credit, Lending, and Personal Finance)**
   - What is each customer's pay frequency (weekly, fortnightly, monthly) and estimated annual salary?
   - What is each customer's spend-to-income ratio and average account balance, and which segments are saving vs. stretched?

3. **Regional and Merchant Footprint Analysis (Partnerships and Marketing)**
   - Which Australian states and suburbs generate the highest total POS spend vs. highest average ticket size?
   - What is the typical distance between a customer's home coordinates and the merchant, and how does it compare between in-person and online purchases?

4. **Anomaly and Potential Fraud Signal Detection (Risk and Fraud Analytics)**
   - Which transactions stand out as amount outliers relative to each customer's baseline spending?
   - Which transactions trigger geographic distance or late-night high-spend signals, and what share of total debit volume is flagged?

---

## Data Preparation and Model Summary

- **Power Query Repairs:**
  - Dropped empty and single-value columns (`bpay_biller_code`, `merchant_code`, `currency`, `country`).
  - Set invalid coordinates for customer `CUS-1617121891` (`255.00 -573.00`) to null.
  - Split composite coordinate text fields (`long_lat`, `merchant_long_lat`) into numeric Longitude and Latitude columns.
  - Parsed `date` with `en-US` locale, extracted `extraction_hour`, standardized `merchant_suburb` casing, and mapped `card_present_flag` to readable labels.
  - Computed `signed_amount`, estimated annual salary, and Haversine `distance_km`.
- **Semantic Model:** Star Schema (`Fact_Transactions`, `Dim_Date`, `Dim_Customer`, `Dim_Channel`, `Dim_Merchant`, `_Measures`, `Param_Distance_KM`, `Param_Spend_Multiplier`) with 41 DAX measures organized into 4 display folders.

---

## Findings and Dashboard Pages

### Page 1: Customer Spending and Channel Behavior

![Page 1 - Spending and Channels](imgs/page1.png)

- **Overall Spending:** Customers made 11,160 debit transactions totaling A\$586,707.35. The average debit was A\$52.57 while the median was A\$26.93, showing that most purchases are small everyday transactions with a right tail of larger payments.
- **Channel Breakdown:**
  - `PAYMENT` drove the highest total debit value at A\$201,794.00 (2,600 transactions, average A\$77.61).
  - `SALES-POS` (A\$157,005.11 across 3,934 transactions) and `POS` (A\$152,861.24 across 3,783 transactions) accounted for the highest transaction frequency, with a median ticket size near A\$20.
  - `PHONE BANK` had the fewest transactions (101) but the highest average ticket size (A\$106.10).
- **Timing Patterns:**
  - Activity peaked mid-to-late week, led by Wednesday (1,891 debits, A\$94,959), Friday (1,872 debits, A\$89,240), and Saturday (1,709 debits, A\$93,003). Monday was the quietest day (1,153 debits).
  - Hourly volume peaked at 9:00 AM (1,106 debits), 11:00 AM (837), and 9:00 PM (741).
  - Weekend spending represented 29.9% of total debit volume.
- **Card-Not-Present (Online) Usage:**
  - Online / card-not-present transactions made up 20.0% of card spend overall.
  - Usage was highest among ages 35-44 (23.2%) and 25-34 (20.6%), and lowest among ages 45-54 (12.5%) and 55+ (13.0%).

---

### Page 2: Annual Salary Estimation and Cash-Flow Health

![Page 2 - Salary and Cash Flow](imgs/page2.png)

- **Income Profile:** Total 3-month salary inflows were A\$1,676,576.85 across 883 `PAY/SALARY` deposits. Every customer received a consistent deposit amount per pay cycle.
- **Pay Frequency:** 51 customers were paid fortnightly, 40 weekly, and 9 monthly.
- **Estimated Annual Salary:**
  - Average estimated annual salary was A\$66,357 (median A\$59,657), ranging from A\$29,952 to A\$134,577.
  - Average salary peaked in the 35-44 bracket (A\$69,385) and 25-34 bracket (A\$68,482), and was lowest in the 55+ group (A\$41,627).
- **Cash-Flow Health:**
  - Portfolio-wide spend-to-income ratio was 35.0%, indicating strong overall net cash flow.
  - 81 customers fell into the High Saver tier (<50% spend-to-income), 15 were Balanced (50% to 80%), and 4 were Stretched (>80%).
  - Average account balance increased substantially with age, peaking in the 45-54 bracket (A\$54,923 average balance vs. A\$10,420 for ages 18-24).

---

### Page 3: Regional and Merchant Footprint

![Page 3 - Geography and Merchants](imgs/page3.png)

- **POS Scale:** Point-of-sale activity totaled A\$309,866.35 across 5,725 unique merchants.
- **Top States:**
  - New South Wales (A\$102,022 across 2,169 transactions) and Victoria (A\$87,584 across 2,131 transactions) generated 61.2% of total POS spend.
  - Queensland ranked third (A\$53,483), followed by Western Australia (A\$33,992).
  - ACT had the highest average POS ticket size at A\$66.80 despite low volume (73 transactions).
- **Top Suburbs:**
  - Sydney, NSW led in total POS spend (A\$21,856 across 235 transactions, average A\$93.00), followed by Melbourne, VIC (A\$11,944 across 255 transactions, average A\$46.84).
  - South Brisbane, QLD (A\$11,741 from 21 transactions, average A\$559.08) and Mascot, NSW (A\$10,283 from 25 transactions, average A\$411.30) stood out for high-ticket transactions.
- **Customer-to-Merchant Distance:**
  - Median distance between customer home coordinates and merchant location was 29.7 km, with 40.6% of geocoded POS spend occurring locally (<25 km).
  - Median distance was nearly identical for Card Present (29.8 km) and Card Not Present (28.8 km) transactions, and both had high mean distances (~455 km) driven by interstate merchant coordinates in the synthetic dataset.

---

### Page 4: Anomaly and Potential Fraud Signals

![Page 4 - Risk and Anomalies](imgs/page4.png)

- **Rule Calibration:** Using default interactive thresholds of 5.0x a customer's median debit (minimum A\$200) for Amount Outliers, >500 km for Card-Present Geo-Risk, and late-night (00:00-05:59) spend >2.0x median (minimum A\$100):
  - **Critical Alerts (2+ signals triggered):** 64 transactions totaling A\$53,195.30 (9.1% of total debit spend). This provides a focused, high-priority investigation queue.
  - **Elevated Alerts (1 signal triggered):** 1,606 transactions totaling A\$185,122.00 for secondary monitoring.
  - **Combined Flagged Volume:** 1,670 transactions representing 40.6% of total debit spend.
- **Signal Drivers:**
  - Geo-Risk Card Present (>500 km): 1,371 transactions (largest single-rule driver due to interstate merchant coordinates).
  - Amount Outliers (>5.0x customer median and >A\$200): 216 transactions.
  - Late-Night High Spend (00:00-05:59): 149 transactions.
- **High-Priority Investigation Pattern:** The largest critical alerts combine Amount Outlier and Late-Night High Spend (for example, single payments between A\$1,377 and A\$1,956 for customers whose normal median debit is A\$18 to A\$37).

---

## Project Structure

```text
anz banking analysis/
├── ANZ_Banking_Analysis.pbip
├── ANZ_Banking_Analysis.Report/
├── ANZ_Banking_Analysis.SemanticModel/
├── imgs/
│   ├── page1.png
│   ├── page2.png
│   ├── page3.png
│   └── page4.png
├── download_data.py
└── README.md
```
