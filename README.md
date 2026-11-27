
# Banking Fraud and Risk Intelligence Dashboard

A Power BI dashboard for monitoring banking transactions, fraud alerts and accounts with repeated alerts.

> **Note:** All data in this project is generated for learning and demonstration. It does not represent real customers, accounts or transactions.

![Dashboard](dashboard.png)

## Objective

- Track transaction volume and value over time
- Break down fraud alerts by type and status
- Identify accounts with two or more fraud alerts
- Compare transaction amounts by branch and accounts by account type

## Dashboard Features

| Section | Details |
|---|---|
| KPI cards | Customers, accounts, transaction amount, transactions, fraud resolution rate, fraud alerts |
| Trend | Transaction amount by year |
| Fraud analysis | Alerts by status and by type |
| Business view | Transaction amount by branch, accounts by account type |
| High-Risk Accounts | Accounts with 2 or more fraud alerts |
| Filters | Year, Branch Name, Account Type, Alert Status |

## Dataset

Period of transaction data: **1 January 2023 to 22 July 2026**

| Table | Rows |
|---|---|
| Transactiondata1_fixed | 10,000 |
| audit_log | 3,000 |
| accountsdata | 2,000 |
| customerdatas | 2,000 |
| cardsdata | 2,000 |
| fraudalertsdata | 1,000 |
| loansdata | 800 |
| employeedata | 100 |
| branchdata | 20 |

## Data Model

| From (many) | To (one) | Status |
|---|---|---|
| `accountsdata[CUSTOMER_ID]` | `customerdatas[CUSTOMER_ID]` | Active |
| `accountsdata[BRANCH_ID]` | `branchdata[BRANCH_ID]` | Active |
| `employeedata[BRANCH_ID]` | `branchdata[BRANCH_ID]` | Active |
| `Transactiondata1_fixed[ACCOUNT_ID]` | `accountsdata[ACCOUNT_ID]` | Active |
| `Transactiondata1_fixed[TXN_TIME]` | `DateTable[Date]` | Active |
| `fraudalertsdata[ACCOUNT_ID]` | `accountsdata[ACCOUNT_ID]` | Active |
| `fraudalertsdata[TXN_ID]` | `Transactiondata1_fixed[TXN_ID]` | Inactive |
| `loansdata[ACCOUNT_ID]` | `accountsdata[ACCOUNT_ID]` | Active |
| `cardsdata[ACCOUNT_ID]` | `accountsdata[ACCOUNT_ID]` | Active |
| `audit_log[ACCOUNT_ID]` | `accountsdata[ACCOUNT_ID]` | Active |

Power BI's automatic date tables are not listed.

## DAX Measures

### Transactions

```DAX
Total Transaction =
countrows(Transactiondata1_fixed)

Total Transaction Amount =
sum(Transactiondata1_fixed[AMOUNT])

Average Transaction Amount =
average(Transactiondata1_fixed[AMOUNT])

High Value Transaction =
calculate([Total Transaction],Transactiondata1_fixed[AMOUNT]>400000)
```

### Customers, accounts, loans and cards

```DAX
Total Customers =
distinctcount(customerdatas[CUSTOMER_ID])

Total Accounts =
distinctcount(accountsdata[ACCOUNT_ID])

Total loans =
countrows(loansdata)

Total Loan Value =
SUM(loansdata[LOAN_AMOUNT])

Total_cards =
distinctcount(cardsdata[CARD_ID])
```

### Fraud alerts

```DAX
Total Fraudalerts =
countrows(fraudalertsdata)

Fraudalert Rate =
divide('Measure Table'[Total Fraudalerts],'Measure Table'[Total Transaction],0)

Fraud Resolution Rate =
divide(calculate('Measure Table'[Total Fraudalerts],fraudalertsdata[ALERT_STATUS]="Resolved"),[Total Fraudalerts],0)

Pending Fraudalerts =
calculate([Total Fraudalerts],fraudalertsdata[ALERT_STATUS]="Pending")

Escalated Alerts =
calculate([Total Fraudalerts],fraudalertsdata[ALERT_STATUS]="Escalated")

Fraud Transaction Amount =
CALCULATE(
    SUM(Transactiondata1_fixed[AMOUNT]),
    TREATAS(
        VALUES(fraudalertsdata[TXN_ID]),
        Transactiondata1_fixed[TXN_ID]
    )
)

Average Fraud Transaction =
DIVIDE(
    [Fraud Transaction Amount],
    DISTINCTCOUNT(fraudalertsdata[TXN_ID]),0
)
```

### Risk

```DAX
Risk Score =
([Total Fraudalerts] * 5)+([Fraud Transaction Amount]/100000)+([Escalated Alerts]*3)

High Risk Account =
if([Risk Score]>=10, " high risk","normal")
```

### Other

```DAX
Last Refresh =
"Last Refresh : "
&
FORMAT(NOW(),"dd-MMM-yyyy")
```

### Date table

```DAX
DateTable =
CALENDAR(
    MIN(Transactiondata1_fixed[TXN_TIME]),
    MAX(Transactiondata1_fixed[TXN_TIME])
)

Year = YEAR(DateTable[Date])
Month = FORMAT(DateTable[Date], "MMM")
Month Number = MONTH(DateTable[Date])
Quarter = "Q" & FORMAT(DateTable[Date], "Q")
```

`Risk Score` and `High Risk Account` are in the model but are not used by the High-Risk Accounts table, which filters on alert count.

## Key Figures (no filters applied)

- **Transactions:** 10,000, worth about ₹247.5 crore
- **Fraud alerts:** 1,000, of which 22.2% are resolved and 22.8% are pending
- **Most frequent alert types:** Withdrawal (112), Device Anomaly (111), Suspicious Transfer (110)
- **Accounts with 2 or more alerts:** 192
- **Yearly amount:** ₹69.1 crore (2023), ₹68.8 crore (2024), ₹71.7 crore (2025), ₹38.0 crore (2026, up to 22 July)

## Observations

- Yearly transaction amounts stayed close from 2023 to 2025.
- Alerts are spread fairly evenly across statuses, from 16.4% (Escalated) to 22.8% (Pending).
- Account types are also balanced: 685 Loan, 669 Current and 646 Savings.

## Repository Files

| File | Description |
|---|---|
| `Banking_fraud_and_risk_intelligence_dashboard_by_kanimozhi.pbix` | Power BI report |
| `dashboard.png` | Dashboard screenshot |
| `README.md` | Project documentation |

## Future Improvements

- Use a real account-to-branch mapping
- Generate fraud alerts that match their linked transactions
- Validate the risk score and use it to rank high-risk accounts
- Show the actual data refresh date

## Limitations

- 2026 is a partial year, so do not compare its total directly with earlier years.
- Branch assignment is simulated with a formula, because the source data has no account-to-branch mapping. Branch comparisons are for demonstration only.
- In 999 of 1,000 fraud alerts, the account ID differs from the account on the linked transaction. This comes from the generated data.
- "Last Refresh" on the dashboard shows the current date, not the date the data was refreshed.
- "High-Risk" in the dashboard means 2 or more alerts. It is not a validated risk model.

## Tools Used

Power BI Desktop, Power Query, DAX

## How to Open

1. Download the `.pbix` file.
2. Open it in Power BI Desktop. The imported data is included in the file.
3. Refreshing requires the source CSV files and updating their file paths in Power Query.

## Author

Kanimozhi E