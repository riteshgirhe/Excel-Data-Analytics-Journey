# Lesson 14: Time Intelligence DAX in Power Pivot

In this lesson I learned how to compare sales across time with DAX in Power Pivot. Time Intelligence functions help me find totals for the year so far, the same period last year, and growth over time.

## What I Learned

- Why a proper Date table is needed for time calculations
- Marking a table as the Date table
- Year-to-date, quarter-to-date and month-to-date totals
- Comparing with the same period last year
- Calculating growth over the previous period
- Using Date and Time columns from the Superstore data

## Files in This Folder

- **Lesson_14_Superstore_Data.xlsx**: The raw Superstore data used for the Date and Time DAX practice.
- **Lesson_14_Time_DAX_Power_Pivot.xlsx**: The working file with the Data Model and 4 Pivot Tables.

## Example DAX Measures

Year to date:

```
Sales YTD = TOTALYTD(SUM(Superstore[Sales]), 'Date'[Date])
```

Same period last year:

```
Sales LY = CALCULATE(SUM(Superstore[Sales]), SAMEPERIODLASTYEAR('Date'[Date]))
```

Note: change the table and column names to match your own Data Model.

## Practice

1. Make a Pivot Table of sales by month, with Sales YTD next to it.
2. Add Sales LY and compare the two columns.
3. Calculate the growth percentage against last year.

## Next Lesson

[Lesson 15: Office 365 Formulas in Excel](../Lesson%2015%3A%20Office%20365%20Formulas%20in%20Excel/)
