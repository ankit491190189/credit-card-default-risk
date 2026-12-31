# credit-card-default-risk (Part 1, 2)

# Credit Card Default Analysis (Python, pandas)

Part 1 of a risk-monitoring analysis of the UCI "Default of Credit Card Clients" dataset
(30,000 customers, Taiwan, 2005). Built in Google Colab with pandas and matplotlib.

## Key finding
Repayment status in September is the strongest signal of default next month:

| Status | Customers | Default rate |
|---|---|---|
| 0 (not late) | 14,737 | 12.8% |
| 1 month late | 3,688 | 33.9% |
| 2 months late | 2,667 | 69.1% |
| 3+ months late | 463 | 71.9% |

Overall default rate: 22.1%.

## Data checks
- The file has two header rows, so it is loaded with header=1.
- Status codes -2 and 0 are not explained in the documentation, so they are kept as separate groups.
- Statuses 4 to 8 have 9 to 76 customers each, so they are grouped with 3 as "3 or more".

## Limits
This shows what goes with default, not what causes it. It is descriptive analysis, not a prediction model.

## Part 2: Share of bill repaid
For the 26,825 customers with a positive August bill, I compared the September payment with the August bill.

| Share repaid | Customers | Default rate |
|---|---|---|
| Nothing | 2,220 | 52.5% |
| Up to 10% | 12,696 | 21.3% |
| 10-50% | 4,344 | 22.1% |
| 50-100% | 4,808 | 16.1% |
| Over 100% | 2,757 | 10.4% |

Assumption: the September payment is treated as paying the August bill. The dataset does not state this.

## Still to come
Utilisation, credit limit, age, education, marital status and a Tableau dashboard.

## Data and credit
UCI Machine Learning Repository: Default of Credit Card Clients. Yeh and Lien (2009). CC BY 4.0.

 https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients
