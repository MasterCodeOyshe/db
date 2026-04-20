# Topic 4: Transaction Management (ACID)

A **Transaction** is a logical unit of work (e.g., transferring money between bank accounts).

## 1. ACID Properties (Essential)
Every database must guarantee these four things:
- **Atomicity:** All or nothing. If one part of the transaction fails, the whole thing fails and is rolled back.
- **Consistency:** The database moves from one valid state to another valid state.
- **Isolation:** Multiple transactions happening at once should not interfere with each other.
- **Durability:** Once a transaction is finished, its changes are permanent, even if the power goes out.

## 2. Transaction Control Commands
- **COMMIT:** Saves the changes.
- **ROLLBACK:** Undoes changes if something went wrong.

## 3. Concurrency Issues
What happens when two people try to edit the same row?
- **Dirty Read:** Reading data that hasn't been committed yet.
- **Lost Update:** One person's edit overwrites another's without realizing.

## 4. Solving Issues: Locking
- **Shared Lock (S):** Allows reading but no editing.
- **Exclusive Lock (X):** Allows editing; no one else can even read.

---
**EXAM TIP:** You will almost certainly be asked to define ACID. Be ready to explain "Atomicity" using the "Bank Transfer" example—if the money leaves one account but doesn't arrive in the other, that's an Atomicity failure.
