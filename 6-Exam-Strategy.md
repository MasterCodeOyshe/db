# Topic 6: Final Review & Exam Strategy

To pass with a high grade, use this "cheat sheet" of logic patterns.

## 1. Relational Algebra Basics (The Theory)
- **Select (σ):** Filters rows.
- **Project (π):** Chooses columns.
- **Join (⨝):** Combines tables.

## 2. Integrity Constraints
- **Primary Key:** Must be unique and NOT NULL.
- **Foreign Key:** Must match a Primary Key in another table (Referential Integrity).
- **Check Constraint:** e.g., `CHECK (salary > 0)`.

## 3. Study Checklist
1. [ ] Can I define every letter in **ACID**?
2. [ ] Can I convert an M:N relationship to a table structure?
3. [ ] Can I spot a **Transitive Dependency** (for 3NF)?
4. [ ] Do I know when to use **HAVING** instead of **WHERE**?
5. [ ] Do I understand that **INDEXES** speed up reading but slow down writing?

## 4. Exam Day Strategy
1. **Practical First:** Solve the SQL and Normalization questions first. They are objective and have clear right/wrong answers.
2. **Use the University DB Logic:** Most exams use a similar schema. Use what you learned in the labs as your mental model.
3. **Double Check Semicolons:** If writing code by hand, don't forget `;` and proper quotes `'text'`.

---
**GOAL:** You need 20 points out of 40 to pass. Secure 15 from SQL and 10 from Normalization, and you've already passed! 🦾
