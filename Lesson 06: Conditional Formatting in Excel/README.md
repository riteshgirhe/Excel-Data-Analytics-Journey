# Lesson 06: Conditional Formatting in Excel

In this lesson I learned how to use Conditional Formatting to change the look of cells automatically, based on rules. It helps to find and compare important data quickly.

## What I Learned

- What Conditional Formatting is and why it is useful
- Highlight Cells Rules: greater than, less than, equal to and duplicate values
- Using Data Bars, Color Scales and Icon Sets
- Using a formula rule to highlight a full row
- Applying more than one rule to the same data

## Files in This Folder

- **Lesson_06_Conditional_Formatting_Notes.xlsx**: 10 questions and answers, with examples on a small student marks table.
- **Lesson_06_Practice_Employee_Data.xlsx**: 10 practice tasks on data of 50 employees (salary, sales, marks, attendance, city and status).
- **Lesson_06_Practice_Sales_Data.xlsx**: Icon Sets on student marks, and row highlighting for Pune and Mumbai orders in a sales dataset of 1,287 rows.

## Formula Rule Example

This rule highlights the full row when the city is Pune:

```
=$D2="Pune"
```

The `$` keeps the column fixed on D, while the row number changes.

## Practice

1. Change a salary or a mark and watch the color change.
2. Add a new rule to highlight Delhi orders.
3. Open **Manage Rules** to edit or delete a rule.

## Next Lesson

[Lesson 07: Sort Data in Excel](../Lesson%2007%3A%20Sort%20Data%20in%20Excel/)
