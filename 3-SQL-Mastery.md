# Topic 3: Proficient SQL

SQL (Structured Query Language) is how we talk to the database. You need to master both retrieval and advanced manipulation.

## 1. The Basic SELECT Structure
```sql
SELECT column_names
FROM table_name
WHERE condition (filters rows before grouping)
GROUP BY column_name (aggregates data)
HAVING condition (filters groups after calculation)
ORDER BY column_name (sorts result);
```

## 2. Joins (Linking Tables)
- **INNER JOIN:** Only rows with a match in BOTH tables.
- **LEFT JOIN:** All rows from the left table + matches from the right. If no match, right side is `NULL`.
- **NATURAL JOIN:** Automatically joins based on columns with the same name (careful: can be risky).

## 3. Aggregate Functions
- `COUNT(*)`: Total rows.
- `SUM(col)`, `AVG(col)`, `MIN(col)`, `MAX(col)`.

## 4. Subqueries
A query inside another query.
- **IN:** `WHERE id IN (SELECT id FROM ...)` - checks if value exists in a set.
- **EXISTS:** Checks if a subquery returns *any* rows.
- **Correlated Subquery:** The inner query depends on the outer query (slower but powerful).

## 5. Advanced: Views & Procedures
- **View:** A saved query used like a table.
    - `CREATE OR REPLACE VIEW view_name AS SELECT...`
- **Stored Procedure:** Reusable block of code.
    - `DELIMITER // CREATE PROCEDURE p() BEGIN ... END // DELIMITER ;`

---
**EXAM TIP:** If a query uses an aggregate function (SUM, AVG) AND regular columns, you **MUST** include those regular columns in a `GROUP BY` clause.
