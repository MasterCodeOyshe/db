# Topic 1: Database Design (ER Modeling)

Entity-Relationship (ER) Modeling is the process of creating a conceptual map of the database. It is the "blueprint" before you build the house.

## 1. Core Components
- **Entities:** Objects that exist in the real world (e.g., Student, Instructor, Course). Represented by **Rectangles**.
- **Attributes:** Properties of an entity (e.g., Student name, Instructor salary). Represented by **Ovals**.
    - **Primary Key:** The attribute that uniquely identifies an entity (underlined).
- **Relationships:** How entities interact (e.g., Student *takes* Course). Represented by **Diamonds**.

## 2. Cardinality (Relationship Limits)
This defines how many instances of entity A can be associated with entity B.
- **One-to-One (1:1):** One manager manages one department.
- **One-to-Many (1:N):** One department has many instructors.
- **Many-to-Many (M:N):** Many students take many courses.

## 3. Special Attribute Types
- **Multivalued:** An attribute that can have multiple values (e.g., Phone Numbers). Represented by **Double Ovals**.
- **Derived:** An attribute calculated from others (e.g., Age calculated from BirthDate). Represented by **Dashed Ovals**.

## 4. Converting ER to Relational Schema (Tables)
1. **Strong Entities:** Become tables. Primary key stays primary key.
2. **Weak Entities:** Become tables. Primary key is the combination of the strong entity's PK + its own discriminator.
3. **1:N Relationships:** Take the Primary Key from the "One" side and put it as a **Foreign Key** in the "Many" side.
4. **M:N Relationships:** Create a **New Table** (junction table) containing the PKs of both entities.

---
**EXAM TIP:** If asked to draw a diagram, always identify the Primary Keys first. If asked to convert, look for Many-to-Many relationships—they ALWAYS need a new table.
