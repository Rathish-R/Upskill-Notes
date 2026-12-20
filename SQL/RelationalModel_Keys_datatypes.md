# SQL Notes: Topic 1 — Relational Model, Keys, Data Types, Setup
> Platform: SQL Server / T-SQL | Practice tool: T-SQL Online | Sample DB: UpskillDB

---

## 1. Core Concepts

**Relational database:** data stored in tables, linked through keys. DBMS = software that manages it. T-SQL = Microsoft's SQL dialect.

| Term | Meaning | Also called |
|---|---|---|
| Table | One kind of thing | relation / entity |
| Row | One instance | record / tuple |
| Column | One attribute | field / attribute |

- A table is a **set, not a sorted list**: no row order without `ORDER BY`.
- Every column has **one data type**.
- Data is split into tables to **store each fact once** (avoids update anomalies, typos, duplicates). Leads to normalization (Topic 15).

## 2. Keys

| Key | Definition |
|---|---|
| Primary Key (PK) | Uniquely identifies a row. No NULL, no duplicates, one per table. Default: clustered index |
| Foreign Key (FK) | Column that must match a PK/unique key in another table. Enforces referential integrity |
| Candidate key | Any column(s) that could be the PK |
| Composite key | Key of 2+ columns (e.g. `OrderItems(OrderId, ProductId)`) |
| Surrogate key | Artificial, no business meaning (INT identity, GUID) |
| Natural key | Real-world unique value (email, PAN) |
| Self-referencing FK | FK pointing to the same table (`Employees.ManagerId`) |

- **Surrogate vs natural:** surrogates are small, never change, fast to join. Natural keys can change and are wider. Common practice: surrogate PK + UNIQUE on the natural key.
- **FK protects both directions:**
  - Child side: can't insert/update a row pointing at a missing parent.
  - Parent side: can't delete/change a parent that still has children (default `NO ACTION`).
  - Options: `ON DELETE CASCADE | SET NULL | SET DEFAULT`.
- Delete-block error often says "REFERENCE constraint" rather than "FOREIGN KEY constraint".
- **Red flag:** "just use ON DELETE CASCADE" with no caveat. It can silently wipe lots of data. Many teams prefer soft delete (`IsDeleted` flag).

## 3. Relationship Types
- **1:N:** FK on the "many" side (`Employees.DepartmentId`). Most common.
- **M:N:** needs a **junction table** with two FKs (e.g. `OrderItems`), usually a composite PK on the pair.
- **1:1:** rare. FK + UNIQUE.

## 4. SQL Sub-languages

| Group | Commands |
|---|---|
| DDL | CREATE, ALTER, DROP, **TRUNCATE** |
| DML | INSERT, UPDATE, DELETE, MERGE |
| DQL | SELECT |
| DCL | GRANT, REVOKE, DENY |
| TCL | BEGIN TRAN, COMMIT, ROLLBACK |

- TRUNCATE is **DDL, not DML** (common trap). Some sources group SELECT under DML.

## 5. Data Types (SQL Server)

| Category | Types | Notes |
|---|---|---|
| Whole numbers | TINYINT (0-255), SMALLINT, INT (~±2.1B), BIGINT | Smallest that fits |
| Exact decimals | DECIMAL(p,s) / NUMERIC | **Use for money** |
| Approximate | FLOAT, REAL | Never for money |
| Text | VARCHAR, NVARCHAR, CHAR | See below |
| Date/time | DATE, TIME, DATETIME2, DATETIMEOFFSET | Prefer DATETIME2 over DATETIME |
| Boolean | BIT | 0, 1, NULL. No BOOLEAN type |
| GUID | UNIQUEIDENTIFIER | |

- **DECIMAL(p,s):** precision p = TOTAL digits, scale s = digits after the point. `DECIMAL(10,2)` = 8 before + 2 after, max **99,999,999.99**.
  - Value needing too many integer digits -> **arithmetic overflow error**.
  - Too many decimals (`12.3456`) -> silently **rounded** (`12.35`).
  - `DECIMAL(10,2)` = 5 bytes; default FLOAT = 8 bytes.
- **FLOAT problem:** stores **binary approximations** (0.1 has no exact binary form), errors accumulate, equality checks can fail. It does NOT "truncate".
- **VARCHAR vs NVARCHAR:**
  - VARCHAR: 1 byte/char, uses the **code page of the column's collation**. Characters outside it become `?`.
  - NVARCHAR: Unicode (UTF-16), 2 bytes/char for most text (emojis/rare chars 4 bytes). Handles Tamil, Hindi, emojis.
  - **Use the `N` prefix on literals:** `N'ரதீஷ்'`. Without it, the literal is converted to VARCHAR before reaching the column.
  - .NET (EF Core / ADO.NET): `string` maps to NVARCHAR by default.
  - SQL Server 2019+: VARCHAR with a UTF-8 collation can store Unicode.
  - Rule: NVARCHAR for user-entered text; VARCHAR for controlled ASCII data (codes, emails, status).
  - CHAR(n) = fixed length, space-padded.

## 6. NULL (first look; full topic is Topic 3)
- NULL = unknown/missing. Not 0, not empty string.
- `NULL` allows it, `NOT NULL` forbids it. PK columns are always NOT NULL.
- **UNIQUE in SQL Server allows only ONE NULL** (NULLs treated as duplicates). MySQL/PostgreSQL allow many.

---

## 7. Sample Database (UpskillDB)
Tables: Departments, Employees (self-ref ManagerId), Customers, Products, Orders, OrderItems (junction, composite PK).
Deliberate quirks: NULL department/manager, Finance has no employees, Delta Retail has no orders, duplicate salaries, NULL cities/emails.

---

## 8. Q&A Bank (Interview-ready answers)

**Q1. PRIMARY KEY vs UNIQUE?**
> Both enforce uniqueness, but a primary key identifies the row: it can't be NULL, a table has only one, and by default it creates a clustered index. A UNIQUE constraint enforces uniqueness on an alternate key: a table can have many, and the column can be nullable, but in SQL Server only one NULL is allowed because NULLs are treated as duplicates. It creates a nonclustered index by default. A foreign key can reference either one.

**Q2. FK behaviour on insert/delete (e.g. deleting a customer who has orders)?**
> A foreign key enforces referential integrity in both directions. On the child side, you can't insert or update a row to point at a parent that doesn't exist. On the parent side, by default (`NO ACTION`) you can't delete or change a parent row that still has child rows, so deleting a customer with orders fails but deleting one with no orders succeeds. This can be changed with `ON DELETE CASCADE`, `SET NULL` or `SET DEFAULT`. A NOT NULL violation is rejected on its own, before any FK check.

**Q3. DECIMAL vs FLOAT for prices? What does DECIMAL(10,2) mean?**
> I'd keep DECIMAL. FLOAT is an approximate binary type, so values like 0.1 can't be stored exactly, and rounding errors accumulate and break equality comparisons. DECIMAL is exact. In `DECIMAL(10,2)`, precision 10 is the total number of digits and scale 2 is the digits after the decimal point, so the maximum is 99,999,999.99. It's also smaller here, 5 bytes against 8 for a default FLOAT. FLOAT is for scientific or measurement data where tiny errors are acceptable, never for money.

**Q4. Tamil names show as `????` in a VARCHAR column. Why, fix, trade-off?**
> VARCHAR stores characters using the code page of the column's collation. Characters outside that code page, like Tamil in a typical English collation, can't be represented and get replaced with question marks. The fix is NVARCHAR, which stores Unicode (UTF-16) and handles any language and emojis. It must be paired with the N prefix on string literals, or the text is converted to VARCHAR before it reaches the column. The trade-off is storage: 2 bytes per character for most text against 1 for VARCHAR, which also means larger indexes and more memory. So NVARCHAR for user-entered text and VARCHAR for controlled ASCII data. SQL Server 2019+ also allows Unicode in VARCHAR via UTF-8 collations.

**Q5. Review this design: `Students(StudentId INT, Name VARCHAR(50), Email VARCHAR(80) UNIQUE, CourseIds VARCHAR(200) -- '1,3,7')`**
> The table has no primary key, so rows aren't uniquely identifiable and nothing can reference them safely. `StudentId` should be the PK. `Email` should be NOT NULL as well as UNIQUE, otherwise one NULL slips through, and `Name` should be NOT NULL and probably NVARCHAR for Unicode names. The biggest issue is `CourseIds` holding a comma-separated list. That violates first normal form, can't have a foreign key, so there's no referential integrity, can't be indexed or joined properly, and queries like `LIKE '%3%'` return wrong matches. Students and courses are many-to-many, so I'd create a Courses table and a StudentCourses junction table with two foreign keys and a composite primary key on the pair.

Fixed design:
```sql
CREATE TABLE Students (
    StudentId INT          NOT NULL PRIMARY KEY,
    Name      NVARCHAR(50) NOT NULL,
    Email     VARCHAR(80)  NOT NULL UNIQUE
);
CREATE TABLE Courses (
    CourseId   INT          NOT NULL PRIMARY KEY,
    CourseName NVARCHAR(80) NOT NULL
);
CREATE TABLE StudentCourses (
    StudentId INT NOT NULL REFERENCES Students(StudentId),
    CourseId  INT NOT NULL REFERENCES Courses(CourseId),
    PRIMARY KEY (StudentId, CourseId)
);
```
**Tip:** whenever you see a delimited list in a column, say "this violates 1NF" and propose a junction table.

---

## 9. Mistakes to Avoid (from this session)
- Saying FLOAT "truncates". Say it stores **binary approximations**.
- Saying "DECIMAL(10,2) = 10 digits with 2 decimals". The 10 is **total** digits including the 2.
- Saying "VARCHAR doesn't support other languages". It depends on the **code page / collation**.
- Forgetting the **N prefix** on Unicode literals.
- Saying "UNIQUE has no significance" when the column is NOT NULL. NOT NULL stops missing values, UNIQUE stops duplicates, and you need both.
- Proposing a fix without checking it against the business rule (M:N turned into 1:N).
- Forgetting that an FK also blocks **deleting** a parent.

---

## 10. Progress
| Topic | Status |
|---|---|
| 1. Relational model, keys, data types, setup | Done |
| 2. SELECT basics | Next |