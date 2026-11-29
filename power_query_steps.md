# Power Query steps (Level 4)

Source: `data/Finance_Master_Data.xlsx` (Transactions, Categories, Merchants, Subscriptions, Goals).

## Merchants query
1. Trim the **Merchant** column.
2. Add custom column `Merchant_Key`: `Text.Lower([Merchant])`

## Transactions query
1. Remove the automatic **Changed Type** step, so the mixed Date column is not forced to one type.
2. Add custom column `Date_Clean`:

```
if Value.Is([Date], type text)
then #date(Number.FromText(Text.End([Date],4)), Number.FromText(Text.Middle([Date],3,2)), Number.FromText(Text.Start([Date],2)))
else Date.From([Date])
```

3. Remove the original **Date** column.
4. Trim **Merchant**, then add `Merchant_Key` = `Text.Lower([Merchant])`.
5. Remove duplicates on **Txn ID** (503 rows become 497).
6. Merge with **Merchants** on `Merchant_Key` (Left Outer). Expand **Category** and rename it `Category_Map`.
7. Add custom column `Category_Clean`:

```
if [Category] = null or [Category] = "" then [Category_Map] else [Category]
```

8. Remove `Merchant_Key`, `Category_Map` and the original `Category`.
9. Set data types: Debit and Credit as Decimal Number, Date_Clean as Date, the rest as Text.
10. Check: **Category_Clean** shows 100% valid, 0% empty.

## Loading
- All queries are loaded with **Only Create Connection** and **Add this data to the Data Model**.

## Why a lowercase key?
Power Query matches text with case sensitivity. Messy merchant names such as ` swiggy ` and `SWIGGY` would not match `Swiggy` otherwise.
