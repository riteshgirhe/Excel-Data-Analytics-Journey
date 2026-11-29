# Lesson 05: Nested IF and IFS in Excel

In this lesson I learned how to check many conditions in Excel. I used Nested IF (an IF inside another IF) and the IFS function to give grades, classes and discounts.

## What I Learned

- The difference between IF and Nested IF
- How to use the IFS function
- The difference between Nested IF and IFS
- Giving grades based on marks and percentage
- Using Nested IF with a Pass/Fail condition
- Giving a discount based on order quantity

## Files in This Folder

- **Lesson_05_Nested_IF_Notes.xlsx**: 10 questions and answers, with Nested IF and IFS examples on marks, salary and experience.
- **Lesson_05_Practice_Nested_IF_IFS.xlsx**: Practice with student grades, customer discounts and a rating list.

## Examples

Nested IF:

```
=IF(B2>=90,"A",IF(B2>=75,"B",IF(B2>=60,"C","D")))
```

IFS:

```
=IFS(C2>=10,20%,C2>=5,10%,C2<5,0)
```

Note: IFS works in Excel 2019, Excel 2021 and Microsoft 365.

## Practice

1. Change the marks and check how the grade changes.
2. Write the discount formula again using Nested IF.
3. Use IFS to give a remark for each rating from 1 to 5.

## Next Lesson

[Lesson 06: Conditional Formatting in Excel](../Lesson%2006%3A%20Conditional%20Formatting%20in%20Excel/)
