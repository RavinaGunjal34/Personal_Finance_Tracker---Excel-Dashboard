# Personal Finance Dashboard in Excel (Basic to Expert)

An end-to-end Excel project that turns a messy year of personal transactions into a clean, interactive finance dashboard. It is built level by level: formulas first, then PivotTables and a dashboard, then Power Query, a Data Model and DAX.

![Dashboard](screenshots/03_dashboard.png)

> **Data note:** All data is synthetic, created for practice. No real accounts, people or companies are involved.

---

## Business questions

1. Where does my money go each month, and which categories go over budget?
2. What is my real savings rate, without double-counting credit card payments and investments?
3. Does my mood affect how much I spend on things I want?
4. How much am I paying for subscriptions I no longer use?
5. Am I on track for my savings goals?

## Dataset

`data/Finance_Master_Data.xlsx` has five tables:

| Sheet | What it holds |
|---|---|
| Transactions | 503 rows from three accounts (bank, credit card, cash): date, narration, merchant, category, debit, credit, payment mode, mood, need or want, planned |
| Categories | Category type (Income, Expense, Investment, Transfer), fixed or variable, monthly budget |
| Merchants | Merchant to category mapping |
| Subscriptions | Six services with start and last-used dates |
| Goals | Five savings goals with targets and deadlines |

**Data problems I had to fix:** inconsistent merchant names, 59 blank categories, 6 duplicate rows, 12 dates stored as text, and bank narration with several fields in one cell.

## Tools and skills

Excel 2016 · Tables · PivotTables, slicers and timeline · Charts · IF, SUMIFS, COUNTIFS, AVERAGEIFS, INDEX and MATCH, text and date functions · Power Query · Power Pivot Data Model · DAX · VBA macro

---

## How I built it

### Level 1: Basic
- Converted the raw data to an Excel Table (`tblTx`), froze the header, applied filters.
- Used SUM, AVERAGE, COUNT, MIN, MAX and an IF flag for large debits.

### Level 2: Intermediate
- Cleaned merchant names with TRIM and PROPER.
- Converted text dates into real dates.
- Filled blank categories with INDEX and MATCH against the Merchants sheet.
- Labelled each row as Income, Expense, Investment or Transfer.
- Summarised spend with SUMIFS and COUNTIFS.

### Level 3: Advanced
- Removed the 6 duplicates using the Txn ID.
- Built PivotTables, slicers and a timeline.
- Compared actual spend with budget by category.
- Found subscriptions charged after their last-used date.
- Tracked goals: progress, months needed and projected finish.
- Designed an interactive dashboard with KPI cards and charts.

### Level 4: Expert
- Rebuilt the cleaning in **Power Query** so the whole workflow refreshes with one click (steps in [`docs/power_query_steps.md`](docs/power_query_steps.md)).
- Loaded the tables into a **Data Model** with relationships and a Calendar table.
- Wrote **DAX measures** (see [`docs/dax_measures.md`](docs/dax_measures.md)) that exclude transfers and investments.
- Added a **macro** that resets all slicers and a **VBA function** for savings rate.

---

## Key findings

| Finding | Result |
|---|---|
| Total income | ₹11,04,100 |
| Total expenses (excluding transfers and investments) | ₹7,56,248 |
| Net savings | ₹3,47,852 |
| Savings rate | 31.5% |
| Average "want" purchase when stressed | about ₹1,487 vs about ₹887 in other moods |
| Subscription charges after last use | ₹11,683 (Hotstar, Gym, Audible) |
| Categories over yearly budget | Dining Out, Shopping, Subscriptions |

**Why the savings rate needs care:** credit card payments and SIP investments leave the bank account but are not new spending. Counting them as expenses double-counts money and understates savings.

---

## Repository structure

```
excel-personal-finance-dashboard/
├── README.md
├── data/
│   └── Finance_Master_Data.xlsx       # original, untouched
├── workbook/
│   └── Personal_Finance_Dashboard_Expert.xlsm
├── screenshots/
│   ├── 01_raw_data.png               # the original messy data
│   ├── 02_cleaned_data.png           # sample of the cleaned table
│   ├── 03_dashboard.png              # final dashboard screenshot
│   ├── 04_power_query_steps.png      # diagram of the Power Query steps
│   └── 05_data_model.png             # diagram of the Data Model
└── docs/
    ├── formulas.md
    ├── power_query_steps.md
    └── dax_measures.md
```

> **About the pictures:** `03_dashboard.png` is a screenshot of the finished dashboard. `01_raw_data.png` and `02_cleaned_data.png` show the data before and after cleaning. `04_power_query_steps.png` and `05_data_model.png` are diagrams that summarise the Power Query steps and the Data Model.

## How to use

1. Download `workbook/Personal_Finance_Dashboard_Expert.xlsm` and `data/Finance_Master_Data.xlsx`. Keep them on the same computer.
2. Open the workbook in **Excel for Windows with Power Pivot** and click **Enable Content**.
3. **Point Power Query at your copy of the data:** Data tab, New Query (or Get Data), Data Source Settings, select the file, Change Source, browse to `Finance_Master_Data.xlsx`.
4. Click **Data**, then **Refresh All**.
5. Use the slicers and timeline on `Dashboard_Expert`. Click **Reset** to clear them.

Power Pivot and DAX are not available in Excel for Mac or the web version.

## What I learned

- Cleaning data once in Power Query beats repeating manual fixes.
- A clear business question makes the dashboard better than a pile of charts.
- Small details, such as excluding transfers, change the answer.

## Acknowledgements

Learned from: <!-- list the tutorials and creators you followed, with links -->

## Contact

**[Your Name]** · [LinkedIn profile link]
