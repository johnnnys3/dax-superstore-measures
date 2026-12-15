# DAX Measures: Superstore

A Power BI assessment from the Blossom Academy data analytics programme. It builds DAX measures on the Global Superstore dataset and answers a 30-question practice test on aggregates, `CALCULATE` and `IF`.

## Skills demonstrated

- Aggregate measures: `SUM`, `AVERAGE`, `COUNT`, `DISTINCTCOUNT`, `MAX`, `MIN`
- Changing filter context with `CALCULATE` (by discount, ship mode, year, category, state, order priority)
- Conditional logic with `IF` in measures and calculated columns
- Presenting measures with card visuals and a pivot-table style matrix in Power BI

## The practice test

`Corrected_DAX_Practice_Test.docx` has three sections of 10 questions each:

| Section | Focus | Example |
| --- | --- | --- |
| 1: Aggregates | `SUM`, `AVERAGE`, `COUNT`, `MAX`, `MIN` | Average profit per order, based on Order ID |
| 2: `CALCULATE` | Filtered measures | Total profit for orders shipped via Standard Class |
| 3: `IF` | Classification | Label orders as High Profit or Low Profit |

The document also lists the corrections made to the original test, such as using 2014 instead of 2022 because the dataset only covers 2011-2014.

## Report

`JOHNBELOVED KESSIE DAX Measures.pbix` has two pages:

- **Aggregates**: the measures from Section 1.
- **Calculate Function**: a card and a pivot-table visual using `CALCULATE` measures.

Open it in Power BI Desktop.

## Dataset

`SuperstoreDataset.xlsx` (sheet `Data`): about 51,000 order lines with Row ID, Order ID, Order Date, Ship Date, Ship Mode, Customer ID and Name, Segment, City, State, Country, Postal Code, Market, Region, Product ID, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit, Shipping Cost and Order Priority.

## Files

| File | Purpose |
| --- | --- |
| `JOHNBELOVED KESSIE DAX Measures.pbix` | Power BI model with my measures |
| `Corrected_DAX_Practice_Test.docx` | The practice test and its corrections |
| `SuperstoreDataset.xlsx` | Source data |
