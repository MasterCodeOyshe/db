# Topic 2: Relational Model & Normalization

Normalization is the process of organizing data to reduce **redundancy** (repetition) and improve **data integrity**.

## 1. Functional Dependencies (FD)
If attribute A determines attribute B (A → B), it means if you know A, you can find exactly one value of B.
- **Example:** `Student_ID → Student_Name`.

## 2. Normal Forms (The Ladder)

### First Normal Form (1NF)
- **Rule:** All attributes must be **atomic** (no lists or sets in a single cell).
- **Fix:** Expand the table so every cell has exactly one value.

### Second Normal Form (2NF)
- **Rule:** Must be in 1NF AND have **no partial dependencies**. 
- **Partial Dependency:** A non-key attribute depends on only *part* of a composite Primary Key.
- **Fix:** Move the partial dependency to a new table.

### Third Normal Form (3NF)
- **Rule:** Must be in 2NF AND have **no transitive dependencies**.
- **Transitive Dependency:** A non-key attribute depends on another non-key attribute (A → B → C).
- **Fix:** Move the relationship (B → C) to its own table.

### Boyce-Codd Normal Form (BCNF)
- **Rule:** For every dependency X → Y, X must be a **Super Key**.
- **Simplified:** Every determinant must be a candidate key.

## 3. Lossless Decomposition
When you split one table into two, you must be able to `JOIN` them back together to get the *exact* same data. If you get extra "ghost" rows, the split was "lossy."

---
**EXAM TIP:** Memorize this sentence: "The attributes must depend on the Key (1NF), the Whole Key (2NF), and Nothing but the Key (3NF), so help me Codd (BCNF)."
