# SQL Developer Internship - Task 3: Writing Basic SELECT Queries

## Objective
The goal of this task was to demonstrate proficiency in fundamental data retrieval using the SQL `SELECT` statement and its primary supporting clauses: `WHERE`, `ORDER BY`, and `LIMIT`. This fulfills the requirement for a clear understanding of data retrieval (Projection and Filtering).

## Database and Tools
* **Database**: `e_commerce` (Structure and data provided in the DML/DDL script).
* **Tools**: DB Browser for SQLite / MySQL Workbench (or any standard SQL environment).

## Execution Summary

The `SQL_Script.sql` file contains a variety of examples covering all required concepts, using the `e_commerce` tables (`Customers`, `Products`, `Orders`).

### Key Operations Demonstrated:

| Concept | Demonstrated Operations |
| :--- | :--- |
| **Projection & Aliasing** | `SELECT *`, selecting specific columns, and renaming a column using `AS`. |
| **Filtering** | Using `=` for exact matches, `AND`/`OR` for compound conditions, `LIKE` for pattern matching (e.g., product name starts with 'L'), `BETWEEN` for range checking (e.g., price range), and `IN` for checking against a list of values. |
| **Sorting** | Arranging results by date (`ORDER BY order_date`) and price (`ORDER BY price`), in both default ascending and explicit `DESC` (descending) orders. |
| **Limiting** | Used `LIMIT 1` and `LIMIT 2` in combination with `ORDER BY DESC` to find the most and least expensive/recent records. |

### Deliverables Included
* `SQL_Script.sql`: The primary deliverable containing all executable queries and logic explanations.
* `Interview_Questions_Answers.md`: Detailed answers to the ten conceptual questions.
* `README.md`: This summary document explaining what was done and what was used.
