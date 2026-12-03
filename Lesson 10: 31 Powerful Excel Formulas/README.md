# Lesson 10: 31 Powerful Excel Formulas

In this lesson I practised many useful Excel formulas. They are used to look up data, add and count with conditions, work with text, and calculate loans.

## What I Learned

- **Lookup:** `VLOOKUP`, `HLOOKUP`, `LOOKUP`, and `INDEX` with `MATCH`
- **Add and count with conditions:** `SUMIF`, `SUMIFS`, `COUNTIF`, `COUNTIFS`
- **Averages:** `AVERAGEIF` and `AVERAGEIFS`
- **Counting cells:** `COUNTA` and `COUNTBLANK`
- **Totals:** `SUBTOTAL` and `SUMPRODUCT`
- **Frequency:** `FREQUENCY` with `UNIQUE`
- **Logic:** `IF`, `IF` with `AND` and `OR`, and Nested `IF`
- **Text:** `LEFT`, `MID`, `RIGHT`, `FIND`, `REPT` and `SUBSTITUTE`
- **Loans:** `PMT`, `IPMT`, `PPMT`, `PV` and `FV`

## Files in This Folder

- **Lesson_10_31_Powerful_Formulas.xlsx**: One sheet for each formula group, with sample data and working examples (20 sheets).

## Examples

Find a value with INDEX and MATCH:

```
=INDEX(A2:E9,MATCH(J4,A2:A9,0),MATCH(K4,A2:E2,0))
```

Add with two conditions:

```
=SUMIFS($D$2:$D$13,$B$2:$B$13,$F2,$C$2:$C$13,G$1)
```

## Practice

1. Look up an account number with `VLOOKUP` and then with `INDEX` and `MATCH`.
2. Find the total salary for each designation with `SUMIF`.
3. Split an address into city and pin code with `LEFT` and `RIGHT`.
4. Calculate a monthly loan payment with `PMT`.

## Next Lesson

[Lesson 11: Sort and Filter Formulas in Excel](../Lesson%2011%3A%20Sort%20and%20Filter%20Formulas%20in%20Excel/)
