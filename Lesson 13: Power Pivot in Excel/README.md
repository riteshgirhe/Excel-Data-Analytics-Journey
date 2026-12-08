# Lesson 13: Power Pivot in Excel

In this lesson I learned how to use Power Pivot. It lets me load several tables into one Data Model, connect them with relationships, and build Pivot Tables from all of them together. It can handle far more rows than a normal Pivot Table.

## What I Learned

- What Power Pivot and the Data Model are
- Loading several tables into the Data Model
- Fact tables and dimension tables (a star schema)
- Creating relationships between tables using ID columns
- Building a Pivot Table from more than one table
- Writing simple DAX measures, such as total revenue and total profit
- Why a separate Date table is useful

## Files in This Folder

The data is a retail sales model with one fact table and four dimension tables.

- **Lesson_13_Sales_Fact.csv**: The fact table with 20,000 orders (quantity, price, discount, net revenue, cost, profit, payment method, ship mode and returns).
- **Lesson_13_Customers.csv**: 2,500 customers with segment, state, city and preferred channel.
- **Lesson_13_Products.csv**: 180 products with brand, category, list price and cost.
- **Lesson_13_Stores.csv**: 45 stores with region, state, channel and store type.
- **Lesson_13_Date.csv**: A Date table for the year 2025.
- **Lesson_13_Power_Pivot_Working.xlsx**: The finished practice workbook with the Data Model and 4 Pivot Tables.

## How the Tables Connect

| Fact table column | Dimension table |
|---|---|
| `CustomerID` | Customers |
| `ProductID` | Products |
| `StoreID` | Stores |
| `OrderDateKey` | Date (`DateKey`) |

## Example DAX Measure

```
Total Revenue = SUM(Sales_Fact[NetRevenue])
```

## Practice

1. Load the five CSV files into the Data Model.
2. Create the four relationships in **Diagram View**.
3. Build a Pivot Table of net revenue by region and category.
4. Add a measure for total profit.

## Next Lesson

[Lesson 14: Time Intelligence DAX in Power Pivot](../Lesson%2014%3A%20Time%20Intelligence%20DAX%20in%20Power%20Pivot/)
