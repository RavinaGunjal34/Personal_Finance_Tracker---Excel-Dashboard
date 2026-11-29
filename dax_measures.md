# DAX measures (Level 4)

Model: `Transactions` (many) to `Categories` (one) on Category_Clean and Category. `Calendar` (one) to `Transactions` (many) on Date and Date_Clean.

| Measure | DAX | Expected |
|---|---|---|
| Total Income | `CALCULATE(SUM(Transactions[Credit]),Categories[Type]="Income")` | ₹11,04,100 |
| Total Expenses | `CALCULATE(SUM(Transactions[Debit]),Categories[Type]="Expense")` | ₹7,56,248 |
| Net Savings | `[Total Income]-[Total Expenses]` | ₹3,47,852 |
| Savings Rate | `DIVIDE([Net Savings],[Total Income])` | 31.5% |
| Total Invested | `CALCULATE(SUM(Transactions[Debit]),Categories[Type]="Investment")` | ₹60,000 |
| Expenses Last Month | `CALCULATE([Total Expenses],DATEADD('Calendar'[Date],-1,MONTH))` | |
| Expenses MoM % | `DIVIDE([Total Expenses]-[Expenses Last Month],[Expenses Last Month])` | about 1.9% (March) |
| Expenses YTD | `TOTALYTD([Total Expenses],'Calendar'[Date])` | ₹7,56,248 (December) |
| Yearly Budget | `CALCULATE(SUM(Categories[Monthly Budget]),Categories[Type]="Expense")*12` | ₹8,04,000 |
| Avg Want Purchase | `CALCULATE(AVERAGE(Transactions[Debit]),Transactions[Need or Want]="Want")` | |
| Avg Stressed Want | `CALCULATE(AVERAGE(Transactions[Debit]),Transactions[Mood]="Stressed",Transactions[Need or Want]="Want")` | about ₹1,487 |
| Avg Other Want | `CALCULATE(AVERAGE(Transactions[Debit]),Transactions[Mood]<>"Stressed",Transactions[Need or Want]="Want")` | about ₹887 |
| Stress Premium % | `DIVIDE([Avg Stressed Want],[Avg Other Want])-1` | about 68% |

Credit card payments (Transfer) and SIP (Investment) are excluded from expenses by filtering on `Categories[Type]`.
