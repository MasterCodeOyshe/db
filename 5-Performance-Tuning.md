# Topic 5: Performance & Optimization

How do we make the database run fast when there are millions of rows?

## 1. Indexing
An **Index** is like the index at the back of a textbook. It tells the database where the data is so it doesn't have to scan every single page.
- **Clustered Index:** The actual order of data on the disk (usually the Primary Key). Only 1 per table.
- **Non-Clustered Index:** A separate list that points to the data. You can have many.
- **Pros:** Makes `SELECT` much faster.
- **Cons:** Makes `INSERT`, `UPDATE`, and `DELETE` slower because the index must be updated too.

## 2. Query Optimization
The **Query Optimizer** decides the best path to find data.
- **Full Table Scan:** Checking every single row (slow).
- **Index Seek:** Using an index to jump to the right row (fast).

## 3. Basic Tuning Tips
- Don't use `SELECT *` if you only need 2 columns.
- Ensure all Foreign Keys have indexes.
- Use `JOIN` instead of nested subqueries where possible.

---
**EXAM TIP:** If asked "When should you NOT use an index?", the answer is "On a table that is updated constantly" or "On a very small table where scanning everything is faster anyway."
