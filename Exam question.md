**1. (1.5 M) Which property of database systems ensures that a complex update, such as a fund transfer, either completes in its entirety or does not happen at all?**
- A) Data Isolation
- B) Atomicity
- C) Concurrency
- D) Redundancy

**B) Atomicity**
### **Justification**
**Atomicity** (one of the core ACID properties of a database system) guarantees the "all or nothing" principle for transactions. It treats a complex operation involving multiple steps as a single, indivisible unit of work.

In the context of a fund transfer:
- **Step 1:** Deduct funds from Account A.
- **Step 2:** Add funds to Account B.

If Step 1 succeeds but Step 2 fails (e.g., due to a system crash), atomicity ensures the entire transaction is aborted and rolled back to its original state. This prevents data inconsistency, ensuring money isn't mysteriously lost or created.

### **A) Data Isolation**

Data isolation is a property that ensures concurrent transactions do not interfere with each other. In a multi-user system, many people might be updating the database at the same time; isolation ensures that the "intermediate" state of one transaction is invisible to others until it is finalized.

- **Goal:** To prevent data inconsistency and ensure that transactions appear to run one after the other, even if they are happening simultaneously.
- **Example:** If you are booking a concert seat, isolation prevents someone else from seeing that seat as "available" while your payment is still processing.

### **C) Concurrency**

Concurrency refers to the ability of a database to allow multiple users or applications to access and modify data at the same time without compromising data integrity.

- **Mechanism:** It is managed through **Concurrency Control** techniques like locking (where a record is "locked" while being edited) or timestamping.
- **The Challenge:** Without proper concurrency control, you run into issues like the "Lost Update" problem, where two people edit the same file and one person's changes are accidentally overwritten.

### **D) Redundancy**

Data redundancy occurs when the same piece of data is held in two or more separate places. In traditional file systems, this is often seen as a negative (wasted space and confusion), but in modern systems, it can be intentional.

- **Unintentional Redundancy:** Leads to **Data Inconsistency** (e.g., changing a customer's address in the "Invoices" table but forgetting to change it in the "Shipping" table).
- **Intentional Redundancy:** Used for backup and high availability. If one server fails, the "redundant" copy on another server keeps the system online.

**2. (1.5 M) Which of the following correctly represents the role of the optimizer in query processing?**
- A) It converts an SQL query directly into query output
- B) It translates the SQL query into a relational algebra expression
- C) It chooses an efficient execution plan using statistics about the data
- D) It executes the relational algebra expression on the database

 ### **Answer**
**C) It chooses an efficient execution plan using statistics about the data**
### **Justification**
The **query optimizer** acts as the strategic planner of the database management system. Its sole purpose is to determine the most efficient way to execute a query.

It accomplishes this by:
- Generating multiple, mathematically equivalent **execution plans** for a given query.
- Estimating the cost of each plan using database **statistics** (such as table sizes, available indexes, and data distribution).
- Selecting the plan with the lowest estimated cost (e.g., the one requiring the least disk I/O or CPU time).

_Why the other options are incorrect:_
- **Option B** describes the role of the **parser/translator**, which happens _before_ optimization.
- **Option D** describes the role of the **query execution engine**, which happens _after_ optimization.
- **Option A** incorrectly describes the entire query processing pipeline as a single step.

**3. (1.5 M) Consider a binary relationship $R$ between entity sets $A$ and $B$ with mapping cardinality many-to-one from $A$ to $B$. Which of the following is the minimal primary key for the relationship set $R$?**
- A) Primary key of B
- B) Primary key of A
- C) Union of primary keys of A and B
- D) Any relationship attribute
### **Answer**
**B) Primary key of A**
### **Justification**
In a **many-to-one** relationship from entity set A to entity set B, many entities in A can be associated with a single entity in B. However, each individual entity in A can be associated with _at most one_ entity in B.

Because an entity from A can only ever appear once in the relationship set R, its primary key is entirely sufficient to uniquely identify any specific relationship instance (tuple) within R.

_Why the other options are incorrect:_
- **Option A:** Multiple entities in A can map to the same entity in B, so the primary key of B would not be unique in the relationship set.
- **Option C:** While the union of both primary keys would successfully identify a row (acting as a superkey), it is not the _minimal_ primary key because the primary key of B is redundant for identification purposes.
- **Option D:** Relationship attributes alone are rarely guaranteed to be unique and do not inherently identify the participating entities.

| **Mapping Cardinality** | **Primary Key of Relationship R**    |
| ----------------------- | ------------------------------------ |
| **Many-to-Many**        | Union of primary keys of $A$ and $B$ |
| **Many-to-One**         | Primary key of the "Many" side ($A$) |
| **One-to-Many**         | Primary key of the "Many" side ($B$) |
| **One-to-One**          | Primary key of either $A$ or $B$     |

**4. (1.5 M) Consider the following table definition:**

SQL

```
CREATE TABLE course (
    course_id VARCHAR(10),
    dept_name VARCHAR(20),
    FOREIGN KEY (dept_name) REFERENCES department(dept_name)
    ON DELETE CASCADE
);
```

**What happens if the tuple with `dept_name = 'Physics'` is deleted from the department table?**
- A) The delete operation fails due to referential integrity violation.
- B) The corresponding `dept_name` values in course are set to NULL.
- C) All courses belonging to the Physics department are automatically deleted.
- D) Only the department tuple is deleted; course table is unaffected.
### **Answer**

**C) All courses belonging to the Physics department are automatically deleted.**
### **Justification**
The **`ON DELETE CASCADE`** clause is a referential integrity constraint applied to foreign keys. It specifies that when a row in the parent table (in this case, the `department` table) is deleted, any associated rows in the child table (the `course` table) that reference it should also be automatically deleted.

Therefore, when the 'Physics' department is removed from the system, the database automatically cleans up any orphaned records by deleting all courses that belong to that specific department.

_Why the other options are incorrect:_
- **Option A:** The deletion would only fail if the foreign key was set to `RESTRICT` or `NO ACTION` (the default behavior without a cascade rule).
- **Option B:** This would only happen if the constraint was defined as `ON DELETE SET NULL`.
- **Option D:** This would leave "orphaned" courses pointing to a department that no longer exists, violating referential integrity. The database will not allow this.

**5. (1.5 M) Consider the relation $X(P, Q, R, S, T, U)$ with the following set of functional dependencies:**

$F = \{ \{P, R\} \rightarrow \{S, T\}, \{P, S, U\} \rightarrow \{Q, R\} \}$

**Which of the following is the trivial functional dependency in $F^+$, where $F^+$ is the closure of $F$? (Justify your answer)**
- A) $\{P, R\} \rightarrow \{S, T\}$
- B) $\{P, R\} \rightarrow \{R, T\}$
- C) $\{P, S\} \rightarrow \{S\}$
- D) $\{P, S, U\} \rightarrow \{Q\}$
### **Answer**
**C) $\{P, S\} \rightarrow \{S\}$**
### **Justification**
By definition in database normalization, a functional dependency $X \rightarrow Y$ is considered **trivial** if the right-hand side is a subset of the left-hand side ($Y \subseteq X$). Trivial dependencies are inherently true for any relation because a set of attributes functionally determines any subset of itself.

In option C, the attribute $\{S\}$ is a subset of the attributes $\{P, S\}$. Therefore, $\{P, S\} \rightarrow \{S\}$ is a trivial functional dependency and will always be present in the closure $F^+$, regardless of the specific dependencies provided in $F$.

_Why the other options are incorrect:_
- **Options A, B, and D** are non-trivial functional dependencies because their right-hand sides contain attributes that do not appear on their left-hand sides (e.g., in option A, $\{S, T\}$ is not a subset of $\{P, R\}$).

**6. (1.5 M) In ER modeling using (l..h) notation, which of the following correctly interprets the constraint (1..\*) on an entity set participating in a relationship?**
- A) The entity participates in at most one relationship instance
- B) The entity must participate in exactly one relationship instance
- C) The entity must participate in at least one relationship instance and may participate in many
- D) The entity may or may not participate, but cannot participate more than once
### **Answer**
**C) The entity must participate in at least one relationship instance and may participate in many**
### **Justification**
In the **(min..max)** or **(l..h)** notation for ER modeling, the two values specify the lower and upper limits of an entity's participation in a relationship set:

- **The minimum value (1):** This represents the minimum participation constraint. A value of 1 means the entity has _total participation_—it is mandatory for the entity to exist in at least one relationship instance. It cannot be zero (which would imply partial/optional participation).

- **The maximum value (*):** This represents the maximum cardinality limit. The asterisk (often written as * or N) stands for "many" or an unbounded upper limit. This means there is no restriction on how many relationship instances the entity can be a part of.

_Why the other options are incorrect:_
- **Option A** describes a `(0..1)` or `(1..1)` constraint depending on minimum participation.
- **Option B** explicitly describes a `(1..1)` constraint.
- **Option D** explicitly describes a `(0..1)` constraint.

**7. (1.5 M) Which of the following statements about the Two Phase Locking (2PL) protocol is TRUE?**
- A) 2PL permits only non-serializable schedules
- B) With 2PL, a transaction always locks the data item being read or written just before every operation and always releases the lock just after the operation
- C) With 2PL, once a lock is released on any data item inside a transaction, no more locks on any data item can be obtained inside that transaction
- D) A deadlock is not possible with 2PL
### **Answer**
**C) With 2PL, once a lock is released on any data item inside a transaction, no more locks on any data item can be obtained inside that transaction**
### **Justification**
The Two-Phase Locking (2PL) protocol gets its name because it divides transaction execution into two strict, consecutive phases to guarantee serializability:
1. **Growing Phase:** The transaction can acquire new locks but cannot release any locks.
2. **Shrinking Phase:** The transaction can release locks but cannot acquire any new ones.

The exact moment a transaction releases its very first lock, it transitions from the growing phase into the shrinking phase. From that point forward, it is strictly prohibited from obtaining any new locks.

_Why the other options are incorrect:_
- **Option A:** False. 2PL specifically ensures that only _serializable_ schedules are produced.
- **Option B:** False. This describes immediate lock release, which violates the two-phase rule and can lead to non-serializable schedules.
- **Option D:** False. Standard 2PL is highly prone to deadlocks (e.g., Transaction A holds Lock 1 and waits for Lock 2, while Transaction B holds Lock 2 and waits for Lock 1).

**8. (1.5 M) A schedule of three database transactions T1, T2, and T3 is shown. Ri(A) and Wi(A) denote read and write of data item A by transaction Ti, i = 1, 2, 3. The transaction T1 aborts at the end. Which other transaction(s) will be required to be rolled back?**

**R1(X), W1(Y), R2(X), R2(Y), R3(Y), ABORT(T1)**

- A) Only T2
    
- B) Only T3
    
- C) Both T2 and T3
    
- D) Neither T2 nor T3
### **Answer**

**C) Both T2 and T3**
### **Justification**
This scenario demonstrates a **cascading rollback**, which occurs when transactions read uncommitted data (known as a "dirty read") from a transaction that subsequently fails or aborts.

Let's trace the dependencies on data item **Y**:
- **`W1(Y)`:** Transaction T1 writes a new value to Y.
- **`R2(Y)`:** Transaction T2 reads the uncommitted value of Y that was just written by T1. T2 now depends on T1.
- **`R3(Y)`:** Transaction T3 also reads the uncommitted value of Y written by T1 (since T2 only read it, T1 remains the last writer). T3 now also depends on T1.

When T1 aborts (`ABORT(T1)`), the value it wrote to Y is invalidated and undone. Because both T2 and T3 based their operations on this invalid, uncommitted data, they must both be rolled back to maintain database consistency.

_(Note: While T2 also reads X (`R2(X)`), this does not create a dependency on T1 because T1 only read X (`R1(X)`) and did not modify it. However, the dependency on Y alone is enough to trigger the rollbacks)._

**9. (2 M) Let us assume that transaction T1 has arrived before transaction T2. Consider the schedule $s = r1(A), r2(B), w2(A), w1(B)$**
**Which of the following is true? (Justify your answer)**
- A) Allowed under basic timestamp protocol.
- B) Not allowed under basic timestamp protocol because T1 is rolled back.
- C) Not allowed under basic timestamp protocol because T2 is rolled back.
- D) None of these.
### **Answer**
**B) Not allowed under basic timestamp protocol because T1 is rolled back.**
### **Justification**
In the Basic Timestamp Ordering protocol, each transaction is assigned a timestamp based on its arrival time. Since $T_1$ arrives before $T_2$, its timestamp is smaller: $TS(T_1) < TS(T_2)$.

Let's trace the schedule:
1. **$r_1(A)$**: Allowed. The read timestamp of A, $R\text{-}TS(A)$, becomes $TS(T_1)$.
2. **$r_2(B)$**: Allowed. The read timestamp of B, $R\text{-}TS(B)$, becomes $TS(T_2)$.
3. **$w_2(A)$**: Allowed. $TS(T_2)$ is greater than $R\text{-}TS(A)$ (which is $TS(T_1)$). The write timestamp of A, $W\text{-}TS(A)$, becomes $TS(T_2)$.
4. **$w_1(B)$**: **Rejected.** Transaction $T_1$ attempts to write to data item B. The protocol dictates that a write is only allowed if $TS(T_i) \ge R\text{-}TS(X)$. However, $TS(T_1) < R\text{-}TS(B)$ because $R\text{-}TS(B)$ was just updated to the higher timestamp $TS(T_2)$ in step 2.

Because a younger transaction ($T_2$) has already read the value of B, the older transaction ($T_1$) is too late to write it. Therefore, $w_1(B)$ is rejected, and $T_1$ is rolled back.

**10. (3 M) Relation R has eight attributes A, B, C, D, E, F, G, H. Fields of R contain only atomic values.**
$F = \{ CH \rightarrow G, A \rightarrow BC, B \rightarrow CFH, E \rightarrow A, F \rightarrow EG \}$ **is a set of functional dependencies (FDs) such that $F^+$ is exactly the set of FDs that hold for R.**
**How many candidate keys does the relation R have? (Justify your answer)**
- A) 3
- B) 4
- C) 5
- D) 6
### **Answer**
**B) 4**
### **Justification**
To find the candidate keys, we must find the minimal sets of attributes whose closure contains all attributes of relation $R(A, B, C, D, E, F, G, H)$.

**Step 1: Identify essential attributes.**
Look at the right-hand side (RHS) of all given functional dependencies. The attribute **D** does not appear on the RHS of any dependency. This means D cannot be derived from any other attribute, so **D must be a part of every candidate key**.

**Step 2: Test closures with D.**
Let's find the closure of D combined with other attributes to see which combinations yield the entire relation $R$:
- **Closure of AD:** $(AD)^+ \rightarrow \{A, D\}$
    - Using $A \rightarrow BC \implies \{A, B, C, D\}$
    - Using $B \rightarrow CFH \implies \{A, B, C, D, F, H\}$
    - Using $F \rightarrow EG \implies \{A, B, C, D, E, F, G, H\} = R$.
    - **AD is a candidate key.**

- **Closure of BD:** $(BD)^+ \rightarrow \{B, D\}$
    - Using $B \rightarrow CFH \implies \{B, C, D, F, H\}$
    - Using $F \rightarrow EG \implies \{B, C, D, E, F, G, H\}$
    - Using $E \rightarrow A \implies \{A, B, C, D, E, F, G, H\} = R$.
    - **BD is a candidate key.**

- **Closure of ED:** $(ED)^+ \rightarrow \{E, D\}$
    - Using $E \rightarrow A \implies \{A, D, E\}$
    - From here, we already know A determines the rest. $\implies \{A, B, C, D, E, F, G, H\} = R$.
    - **ED is a candidate key.**

- **Closure of FD:** $(FD)^+ \rightarrow \{F, D\}$
    - Using $F \rightarrow EG \implies \{D, E, F, G\}$
    - Using $E \rightarrow A \implies \{A, D, E, F, G\}$
    - From here, we know A determines the rest. $\implies \{A, B, C, D, E, F, G, H\} = R$.
    - **FD is a candidate key.**

Other combinations (like CD, GD, HD, or CHD) cannot determine all attributes without becoming superkeys (by adding A, B, E, or F). Therefore, there are exactly **4** candidate keys: **AD, BD, ED, and FD**.

**11. (4 M) Assume an relation R(A, B) contains tuples (1, 2), (1, 3), (3, 4) and relation S(B, C) has tuples (2, 5), (4, 6), (7, 8). Consider the following SQL queries, SQ1 and SQ2, respectively:**
- **SQ1:** `Select * From R Full Join S On R.B = S.B;`
- **SQ2:** `Select * From R Inner Join S On R.B = S.B;`

**The numbers of tuples in the results of SQL queries SQ1 and SQ2 are calculated as follows (Justify your answer):**
- A) 2 and 6, respectively
- B) 6 and 2, respectively
- C) 2 and 4, respectively
- D) 4 and 2, respectively
### **Answer**
**D) 4 and 2, respectively**
### **Justification**
Let's evaluate the queries by matching the tuples based on the condition **`R.B = S.B`**:
- **R** has B values: {2, 3, 4}
- **S** has B values: {2, 4, 7}

**1. SQ2 (Inner Join):**
An inner join only returns rows where there is a match in _both_ tables.
- R(1, **2**) matches S(**2**, 5) $\rightarrow$ yields (1, 2, 2, 5)
- R(3, **4**) matches S(**4**, 6) $\rightarrow$ yields (3, 4, 4, 6)
- _Total tuples = 2._

**2. SQ1 (Full Outer Join):**

A full outer join returns all matching rows (the inner join), _plus_ any unmatched rows from the left table (padded with NULLs), _plus_ any unmatched rows from the right table (padded with NULLs).
- **Matches (Inner Join):** 2 tuples (as calculated above).
- **Unmatched in R (Left):** R(1, **3**) has no match in S $\rightarrow$ yields (1, 3, NULL, NULL).
- **Unmatched in S (Right):** S(**7**, 8) has no match in R $\rightarrow$ yields (NULL, NULL, 7, 8).
- _Total tuples = 2 + 1 + 1 = 4._


**12. (5 M) Consider the database transactions T1 and T2, and data items X and Y. Which of the schedule(s) is conflict serializable? (Justify your answer)**

**Transaction T1:** `R1(X), W1(Y), R1(X), W1(X), COMMIT(T1)`
**Transaction T2:** `W2(X), W2(Y), COMMIT(T2)`

- A) `R1(X), W2(X), W1(Y), W2(Y), R1(X), W1(X), COMMIT(T2), COMMIT(T1)`
- B) `W2(X), R1(X), W2(Y), W1(Y), R1(X), COMMIT(T2), W1(X), COMMIT(T1)`
- C) `R1(X), W1(Y), W2(X), W2(Y), R1(X), W1(X), COMMIT(T1), COMMIT(T2)`
- D) `W2(X), R1(X), W1(Y), W2(Y), R1(X), COMMIT(T2), W1(X), COMMIT(T1)`
### **Answer**
**B) W2(X), R1(X), W2(Y), W1(Y), R1(X), COMMIT(T2), W1(X), COMMIT(T1)**
### **Justification**
A schedule is **conflict serializable** if its precedence graph (serialization graph) contains no cycles. We determine this by looking at conflicting operations (Read-Write, Write-Read, or Write-Write on the same data item by different transactions) to draw dependency edges.

Let's analyze the conflicts in **Schedule B**:
- **On data item X:** $T_2$ writes X (`W2(X)`) _before_ $T_1$ reads and writes X (`R1(X)`, `W1(X)`). This creates a dependency edge: **$T_2 \rightarrow T_1$**.
- **On data item Y:** $T_2$ writes Y (`W2(Y)`) _before_ $T_1$ writes Y (`W1(Y)`). This creates another dependency edge: **$T_2 \rightarrow T_1$**.

Because all dependencies flow strictly in one direction ($T_2 \rightarrow T_1$), the precedence graph is acyclic. This schedule is perfectly conflict serializable and is equivalent to the serial schedule $T_2$ followed by $T_1$.

_Why the other options are incorrect:_
- **Schedules A and C:** Both have $T_1$ read X before $T_2$ writes X ($T_1 \rightarrow T_2$), but then $T_1$ reads X again _after_ $T_2$ writes it ($T_2 \rightarrow T_1$). This creates a cycle.
- **Schedule D:** $T_2$ writes X before $T_1$ reads it ($T_2 \rightarrow T_1$), but $T_1$ writes Y before $T_2$ writes Y ($T_1 \rightarrow T_2$). This also creates a cycle.

**13. (4 M) Let S be the following schedule of operations of three transactions T1, T2, and T3 in a relational database system:** `R2(Y), R1(X), R3(Z), R1(Y), W1(X), R2(Z), W2(Y), R3(X), W3(Z)`

**Consider the statements P and Q below:**
- **P:** S is conflict-serializable.
- **Q:** If T3 commits before T1 finishes, then S is recoverable.

**Which one of the following choices is correct? (Justify your answer)**
- A) Both P and Q are true
- B) P is true and Q is false
- C) P is false and Q is true
- D) Both P and Q are false
### **Answer**
**B) P is true and Q is false**
### **Justification**
Let's evaluate each statement independently:

**Statement P: S is conflict-serializable.**

To determine this, we build a precedence (serialization) graph by looking for conflicting operations (Read-Write, Write-Read, or Write-Write) on the same data items by different transactions:
- **For item X:** $T_1$ writes X ($W_1(X)$) before $T_3$ reads it ($R_3(X)$). This creates a dependency edge: $T_1 \rightarrow T_3$.
- **For item Y:** $T_1$ reads Y ($R_1(Y)$) before $T_2$ writes it ($W_2(Y)$). This creates a dependency edge: $T_1 \rightarrow T_2$.
- **For item Z:** $T_2$ reads Z ($R_2(Z)$) before $T_3$ writes it ($W_3(Z)$). This creates a dependency edge: $T_2 \rightarrow T_3$.

The resulting graph has edges $T_1 \rightarrow T_2$, $T_2 \rightarrow T_3$, and $T_1 \rightarrow T_3$. Because there are no cycles in this graph, the schedule is strictly conflict-serializable (equivalent to the serial schedule $T_1 \rightarrow T_2 \rightarrow T_3$). Therefore, **P is true**.

**Statement Q: If T3 commits before T1 finishes, then S is recoverable.**

A schedule is recoverable if no transaction commits until all transactions whose written values it has read have committed.
- Looking at the schedule, $T_3$ reads the value of X ($R_3(X)$) that was just written by $T_1$ ($W_1(X)$). This means $T_3$ is dependent on $T_1$.
- For the schedule to be recoverable, the writer ($T_1$) **must** commit before the reader ($T_3$) commits.
- If $T_3$ commits before $T_1$ finishes, and $T_1$ subsequently fails and aborts, $T_3$ will have committed invalid data, making the schedule unrecoverable. Therefore, **Q is false**.

**14. (5 M) Find the minimum number of tables along with the schemas required for the following ER diagram in the relational model.**

**Entity sets:**
- **A** with attributes: a1 (key), a2
- **B** is a weak entity set with attributes: b1 (discriminator), b2

**Relationship:**
- **R** is the identifying relationship between A (strong entity) and B (weak entity)
- **B** has tot
### **Answer**
**Minimum number of tables: 2**
**Schemas:**

1. $A(\underline{a1}, a2)$
2. $B(\underline{a1, b1}, b2)$ _(where $a1$ is a foreign key referencing $A$)_
### **Justification**

In relational database mapping, we handle strong entities, weak entities, and their identifying relationships using specific reduction rules to minimize redundancy:

1. **Strong Entity A:** Maps directly to its own table. Its attributes become columns, and its key attribute ($a1$) becomes the primary key.
2. **Weak Entity B & Identifying Relationship R:** A weak entity cannot exist without its identifying strong entity. Therefore, it does not have a fully independent primary key. To create a table for B, we must combine its partial key/discriminator ($b1$) with the primary key of the strong entity ($a1$) to form a composite primary key ($\underline{a1, b1}$).
3. **No Table for R:** Because B has total participation in the identifying relationship R, the relationship itself is entirely subsumed into table B. Creating a separate table for R would be redundant, as it would only contain the keys ($a1, b1$), which are already present and linked in table B.

**15. (5 M) Consider the relation:** `STUDENT(Name, Gender, Marks, DEPT_Name)` **which stores information about students at a university.**

**Write an SQL query to return the names of departments where the average marks of male students in that department are greater than the overall average marks of all students in the university.**

### **Answer**
SELECT DEPT_Name
FROM STUDENT
WHERE Gender = 'M'
GROUP BY DEPT_Name
HAVING AVG(Marks) > (SELECT AVG(Marks) FROM STUDENT);

_(Note: 'M' is used assuming it is the standard representation for male in the `Gender` column; it could also be 'Male' depending on the exact data)._

### **Justification**

This query uses a combination of grouping, filtering, and a scalar subquery to achieve the result:

1. **The Subquery (`SELECT AVG(Marks) FROM STUDENT`):** This executes first to calculate the single, overall average mark of _all_ students across the entire university, regardless of gender or department.
2. **The `WHERE` Clause:** This filters the main dataset _before_ grouping, ensuring we are only looking at the marks of male students (`Gender = 'M'`).
3. **The `GROUP BY` Clause:** This takes the filtered list of male students and groups them by their respective departments (`DEPT_Name`).
4. **The `HAVING` Clause:** This acts as a filter on the grouped data. It calculates the `AVG(Marks)` for each isolated department group (which now only contains male students) and compares it strictly against the university-wide average calculated by the subquery. If the department's male average is higher, the department name is returned.
