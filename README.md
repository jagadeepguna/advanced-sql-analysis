# Advanced SQL Analysis Using Window Functions, CTEs and CASE

## 📌 Project Overview

This project focuses on solving 10 advanced business questions using MySQL. It demonstrates the practical application of Window Functions, Common Table Expressions (CTEs), and CASE statements to analyze sales data and customer purchasing behaviour.

The project helps understand customer rankings, sales trends, customer cohorts, retention rates, and customer segmentation.

## 🎯 Project Objectives

- Perform advanced sales analysis using SQL.
- Identify top-performing customers.
- Calculate running totals and monthly sales growth.
- Analyze customer purchasing patterns.
- Perform customer cohort and retention analysis.
- Categorize customers based on spending and purchase frequency.
- Understand the use of Window Functions and CTEs.

## 🛠️ Tools and Technologies

- MySQL 8.0
- MySQL Workbench
- SQL Window Functions
- Common Table Expressions (CTEs)
- CASE Statements

## 📂 Database Structure

### 1. Customers Table

| Column | Description |
|---|---|
| CustomerID | Unique customer ID |
| CustomerName | Customer name |
| Region | Customer region |

### 2. Orders Table

| Column | Description |
|---|---|
| OrderID | Unique order ID |
| CustomerID | Customer reference ID |
| OrderDate | Date of purchase |
| Amount | Order amount |

## 📊 10 Advanced SQL Questions Solved

1. **Customer Sales Ranking:** Rank customers based on total sales using RANK().
2. **Regional Top Customers:** Find the top two customers in each region.
3. **Running Total:** Calculate cumulative monthly sales.
4. **Month-over-Month Growth:** Compare current sales with previous-month sales.
5. **First Purchase Analysis:** Identify each customer's first purchase.
6. **Customer Cohort Analysis:** Group customers based on their first purchase month.
7. **Customer Retention Analysis:** Calculate customer retention across different months.
8. **Purchase Frequency Segmentation:** Categorize customers as frequent, regular, or occasional buyers.
9. **Customer Spending Segmentation:** Identify high-value, medium-value, and low-value customers.
10. **Purchase Gap Analysis:** Calculate the number of days between customer purchases.

## 📚 SQL Concepts Practiced

| SQL Concept | Application |
|---|---|
| RANK() | Customer ranking |
| ROW_NUMBER() | First purchase identification |
| PARTITION BY | Group-based ranking |
| LAG() | Previous row comparison |
| SUM() OVER() | Running total |
| CTE | Simplifying complex queries |
| CASE | Customer categorization |
| DATEDIFF() | Purchase gap calculation |
| TIMESTAMPDIFF() | Month difference calculation |
| GROUP BY | Sales aggregation |

## 📁 Project Files

```text
Advanced-SQL-Analysis/
│
├── Advanced_SQL_Queries.sql
├── README.md
└── Screenshots/
    ├── Query_Results_1.png
    ├── Query_Results_2.png
    ├── Query_Results_3.png
    └── Query_Results_10.png
```

## 💡 Key Learnings

- Improved knowledge of advanced SQL queries.
- Practiced ranking and analytical functions.
- Learned to organize complex queries using CTEs.
- Understood customer cohort and retention analysis.
- Developed customer segmentation techniques.
- Improved problem-solving skills using real-world business scenarios.

## 🏆 Project Outcome

Successfully developed and executed 10 advanced SQL queries using MySQL to analyze sales performance, customer behaviour, rankings, cohorts, and retention.

## 👨‍💻 Author

Created as part of my Data Analytics learning journey.

## 📌 Conclusion

This project strengthened my practical understanding of advanced SQL techniques and demonstrated how SQL can be used to solve business problems and generate meaningful insights from sales data.
