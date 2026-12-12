# SQL JOIN Interactive Demo

An interactive, AI-assisted learning project exploring how SQL JOINs can influence data analysis and business decisions.

## 🚀 Live Demo

[Explore the Interactive SQL JOIN Demo](https://bfn100.github.io/sql-join-demo/)

## Project Overview

While revisiting SQL fundamentals, I became particularly interested in understanding how the choice of a JOIN could influence the results of a data analysis.

Through discussions with ChatGPT, I explored different scenarios and asked questions about table relationships, query logic, and data interpretation.

This led to the creation of an interactive demonstration where users can switch between different JOIN types and observe how the results change.

## Business Question

What percentage of our customers have placed at least one order?

The demonstration uses two fictional tables:

- Customers
- Orders

The dataset includes customers with multiple orders, customers without orders, and an optional order without an assigned customer.

## Interactive Features

- Switch between four SQL JOIN types.
- Visualize changes in query results.
- Explore NULL values and unmatched records.
- Compare different calculation outcomes.
- View the corresponding SQL queries.
- Explore the impact of an unassigned order.

## SQL Concepts Explored

- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- FULL OUTER JOIN
- Primary Keys and Foreign Keys
- NULL values
- DISTINCT and COUNT
- Data integrity
- Table relationships
- Data interpretation

## Analytical Results

The current dataset contains eight customers, five of whom have placed at least one order.

| Metric | Result |
|---|---:|
| Total customers | 8 |
| Customers with orders | 5 |
| Customers without orders | 3 |
| Actual purchase rate | 62.5% |
| Misleading rate using only customers returned by INNER JOIN | 100% |

This example illustrates how excluding relevant records from the denominator can lead to misleading conclusions, even when the SQL query executes successfully.

Understanding the business question, the structure of the data, and the relationships between tables is essential for obtaining meaningful analytical results.

## Learning Through Experimentation

During this project, I modified the sample dataset, added customers and orders, and tested different scenarios.

Along the way, I encountered and investigated:

- A JavaScript syntax error caused by a missing comma.
- A duplicated primary key value in the sample dataset.
- Differences between customers without orders and orders without assigned customers.
- Changes in analytical results after modifying the dataset.

These experiments helped me better understand the importance of data integrity, validation, and the relationship between technical implementation and business requirements.

## Technologies Used

- HTML
- CSS
- JavaScript
- SQL concepts and query examples

The interactive demonstration simulates SQL JOIN behavior using JavaScript. It does not require a database connection.

## How to Use

1. Open the [interactive demonstration](https://bfn100.github.io/sql-join-demo/).
2. Select a JOIN type.
3. Observe the resulting records.
4. Enable or disable the optional unassigned order.
5. Compare the calculated percentages.
6. Review the corresponding SQL query.

## AI Assistance and Transparency

This project was developed as part of my personal SQL learning journey, with the assistance of ChatGPT.

The concept emerged through collaborative discussions about SQL, data relationships, and business analysis.

ChatGPT generated the HTML, CSS, and JavaScript implementation. I explored the code, modified the dataset, tested different scenarios, investigated errors, and reviewed the analytical results with AI assistance.

The purpose of this project is to document my learning process and demonstrate how AI can support practical experimentation, curiosity, and technical development.

## Future Improvements

- Explore additional SQL scenarios.
- Implement data integrity validation.
- Integrate the demonstration with a relational database.
- Expand the interactive learning experience.

## References

- [PostgreSQL Documentation - Table Expressions](https://www.postgresql.org/docs/current/queries-table-expressions.html)
- [PostgreSQL Documentation - Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)

## Author

**Bianca Fernandes Nascimento**

[LinkedIn](https://www.linkedin.com/in/bianca-fernandes-nascimento/) | [GitHub](https://github.com/BFN100)

---

All data used in this project is fictional and intended for educational purposes.
