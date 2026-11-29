# Formulas used (Levels 1 to 3)

All formulas are written for Excel 2016. The data is an Excel Table named `tblTx`.

## Level 1: Basic

| Purpose | Formula |
|---|---|
| Count rows | `=COUNTA(A:A)-1` |
| Total debit | `=SUM(tblTx[Debit])` |
| Average debit | `=AVERAGE(tblTx[Debit])` |
| Number of debit entries | `=COUNT(tblTx[Debit])` |
| Largest credit | `=MAX(tblTx[Credit])` |
| Smallest debit | `=MIN(tblTx[Debit])` |
| Flag large debits | `=IF([@Debit]>=Basic!$B$10,"Large","Normal")` |

## Level 2: Intermediate (new columns in the table)

| Column | Formula |
|---|---|
| Merchant_Clean | `=PROPER(TRIM([@Merchant]))` |
| Date_Clean | `=IF(ISTEXT([@Date]),DATE(RIGHT([@Date],4),MID([@Date],4,2),LEFT([@Date],2)),[@Date])` |
| Month | `=MONTH([@Date_Clean])` |
| Month_Name | `=TEXT([@Date_Clean],"mmm")` |
| Category_Clean | `=IF([@Category]<>"",[@Category],IFERROR(INDEX(Merchants!$B:$B,MATCH(TRIM([@Merchant]),Merchants!$A:$A,0)),"Unknown"))` |
| Type | `=INDEX(Categories!$B:$B,MATCH([@Category_Clean],Categories!$A:$A,0))` |
| Spend | `=IF([@Type]="Expense",[@Debit],0)` |
| Income | `=IF([@Type]="Income",[@Credit],0)` |

Summary formulas:

| Purpose | Formula |
|---|---|
| Spend per category | `=SUMIFS(tblTx[Spend],tblTx[Category_Clean],A11)` |
| Spend per month | `=SUMIFS(tblTx[Spend],tblTx[Month],D11)` |
| Unplanned wants | `=COUNTIFS(tblTx[Planned],"No",tblTx[Need or Want],"Want")` |
| Stressed wants average | `=AVERAGEIFS(tblTx[Debit],tblTx[Mood],"Stressed",tblTx[Need or Want],"Want")` |

## Level 3: Advanced

| Purpose | Formula |
|---|---|
| Budget for the year | `=INDEX(Categories!$D:$D,MATCH(A2,Categories!$A:$A,0))*12` |
| Over or OK | `=IF(B2>C2,"Over","OK")` |
| Days since last use | `=$J$1-D2` |
| Unused flag | `=IF(E2>90,"Unused","Active")` |
| Charged after last use | `=SUMIFS(tblTx[Debit],tblTx[Merchant_Clean],A2,tblTx[Date_Clean],">"&D2)` |
| Goal progress | `=C2/B2` |
| Months needed | `=ROUNDUP(F2/E2,0)` |
| Projected finish | `=EDATE(Subscriptions!$J$1,H2)` |
| Goal status | `=IF(I2<=D2,"On track","Behind")` |
| Dashboard card | `=GETPIVOTDATA("Sum of Income",Pivots!$A$25)` |
