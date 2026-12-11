# Lesson 15: Office 365 Formulas in Excel

In this lesson I learned the newer formulas that came with Excel 2019 and Microsoft 365. They are shorter and more powerful than older formulas, and many of them return a whole list of results at once.

## What I Learned

- **Conditions:** `SWITCH` and `IFS`
- **Join text:** `TEXTJOIN`
- **Max and min with conditions:** `MAXIFS` and `MINIFS`
- **Dynamic arrays:** `FILTER`, `SORT` and `UNIQUE`
- **Lookup:** `XLOOKUP` and `XMATCH`
- **Number lists:** `SEQUENCE` and `RANDARRAY`
- **Analyze Data:** getting chart and table suggestions automatically
- **Map Chart:** showing data by country or state on a map

## Files in This Folder

- **Lesson_15_Office_365_Formulas.xlsx**: One sheet for each formula (16 sheets), with sample data and working examples. The last sheets show Analyze Data and Map Chart suggestions.

## Examples

Filter rows where marks are above 60:

```
=FILTER(A1:D14,D1:D14>60)
```

Look up a value with XLOOKUP:

```
=XLOOKUP($G$2,$F$2:$F$11,B2:B11)
```

Give a grade with IFS:

```
=IFS(B2>=80,"Best",B2>=60,"Good",B2>=40,"Average",B2<40,"Dull")
```

Note: these formulas work only in Excel 2019, Excel 2021 and Microsoft 365. `FILTER`, `SORT`, `UNIQUE`, `SEQUENCE` and `RANDARRAY` need Microsoft 365 or Excel 2021.

## Practice

1. Use `FILTER` to show only the rows for one region.
2. Sort a list with `SORT`, then remove repeats with `UNIQUE`.
3. Replace an old `VLOOKUP` with `XLOOKUP`.
4. Create a list of numbers from 1 to 10 with `SEQUENCE`.

## Next Lesson

[Lesson 16: AI in Excel](../Lesson%2016%3A%20AI%20in%20Excel/)
