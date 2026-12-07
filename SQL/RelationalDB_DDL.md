# SQL Study Notes — Day 1
## Relational Basics + DDL CREATE + Constraints + DML

---

## 📘 Part A: Relational Model Basics

### Key Types
| Key Type | Definition | Nullable? | Count per Table |
|---|---|---|---|
| Primary Key (PK) | Uniquely identifies each row | ❌ No | Exactly 1 |
| Foreign Key (FK) | References PK of another table; enforces relationships | ✅ Yes (unless explicitly NOT NULL) | Multiple allowed |
| Composite Key | PK made of 2+ columns together | ❌ No | 1 (multi-column) |
| Candidate Key | Any column(s) that *could* be PK | Depends | Multiple possible |

### SQL Execution Order (memorize this)
**Written:** `SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY`
**Executed:** `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY`

- `WHERE` filters raw rows (before grouping) — can't reference aggregates or SELECT aliases
- `HAVING` filters grouped/aggregated results — can reference `COUNT()`, `SUM()`, etc.
- `ORDER BY` runs last — can reference SELECT aliases

> 📌 **Normalization (1NF–3NF, BCNF, denormalization) is intentionally excluded here** — covered as its own dedicated deep-dive session. Revisit those notes separately when needed.

---

## 📘 Part B: DDL — CREATE + Constraints (SQL Server / T-SQL)

### Correct CREATE TABLE pattern
```sql
CREATE TABLE Orders (
    OrderId    INT IDENTITY(1,1) PRIMARY KEY,
    CustomerId INT NOT NULL,
    OrderDate  DATE,
    Amount     INT NOT NULL CHECK (Amount >= 0),
    FOREIGN KEY (CustomerId) REFERENCES Customers(CustomerId)
);
```

**Gotchas caught:**
- `int(5)` is MySQL syntax (and even there, `(5)` is just display width) — use plain `INT` in SQL Server
- FK-clause syntax: `FOREIGN KEY (col) REFERENCES Table(col)` — no comma between them
- `> 0` vs `>= 0`: read the spec carefully — "not negative" ≠ "must be positive"
- An FK column left nullable = "this relationship is optional." Decide deliberately.

### PRIMARY KEY vs UNIQUE
| | PRIMARY KEY | UNIQUE |
|---|---|---|
| Nullable | ❌ Never | ✅ Yes (but see gotcha below) |
| Count per table | Exactly 1 | Multiple allowed |
| Purpose | Identifies the row | Enforces a candidate key that isn't the PK |

**Example:** `EmployeeId` = PK (system identity). `Email` = UNIQUE (candidate key, naturally unique, but not what other tables reference).

### 🚩 Gotcha #1 — UNIQUE + NULL (SQL Server-specific)
- ANSI standard: NULL ≠ NULL, so multiple NULLs *should* be allowed in a UNIQUE column
- **SQL Server deviates:** it rejects a second NULL in a UNIQUE column — a known SQL Server-specific exception to the standard
- (MySQL/PostgreSQL/Oracle follow the standard and allow multiple NULLs)

### 🚩 Gotcha #2 — CHECK constraints and NULL
- `CHECK` only **rejects** a row when the expression evaluates to `FALSE`
- If the expression involves NULL, it evaluates to `UNKNOWN` — and `UNKNOWN` is **allowed through**, not rejected
- Example: `CHECK (CHARINDEX('@', Email) > 0)` does **NOT** block `Email = NULL`, because `CHARINDEX('@', NULL) > 0` → `NULL > 0` → `UNKNOWN` → passes
- **Fix:** add `NOT NULL` explicitly if NULLs should also be disallowed

**🧠 Running mental model:** NULL breaks binary TRUE/FALSE logic everywhere in SQL — WHERE, CHECK, UNIQUE, and (later) JOINs. Carry this forward into every topic.

---

## 📘 Part C: DML — INSERT / UPDATE / DELETE

### INSERT
```sql
INSERT INTO Employees (Name, Salary, DeptId)
VALUES ('Arun', 50000, 3);
```
- Never provide a value for an `IDENTITY` column — SQL Server owns it (unless `SET IDENTITY_INSERT ON` is explicitly used, e.g. for data migration)
- **Best practice:** always list the explicit column names in INSERT — protects against breakage if the schema changes later; never rely on positional `VALUES` without a column list

### UPDATE
```sql
UPDATE Employees
SET Salary = Salary + (Salary * 0.1)
WHERE DeptId = 3;
```
**🚩 Critical gotcha:** SQL Server runs in **autocommit mode** by default — each DML statement is its own transaction and **commits immediately** on execution. There is no confirmation step.
- Forgetting `WHERE` on an UPDATE → updates *every row*, instantly, permanently (unless in an explicit transaction)
- **Safety net (opt-in only):**
```sql
BEGIN TRAN;
UPDATE Employees SET Salary = Salary * 1.1 WHERE DeptId = 3;
-- verify row count / re-SELECT before deciding
ROLLBACK; -- or COMMIT
```
- Habit: run the equivalent `SELECT ... WHERE ...` first to confirm target rows before running UPDATE/DELETE

### DELETE vs TRUNCATE
```sql
DELETE FROM Employees WHERE DeptId = 3;
```

| | DELETE | TRUNCATE |
|---|---|---|
| Logging | Row-by-row, fully logged | Minimal — logs page deallocation only |
| Speed | Slower | Much faster |
| WHERE clause | ✅ Supported | ❌ Not allowed (all-or-nothing) |
| Triggers | ✅ Fires DELETE triggers | ❌ Skipped |
| IDENTITY seed | Unaffected | Resets to start value |
| FK-referenced table | Works fine (row by row) | ❌ Fails if referenced by any FK |

**Interview-ready framing:** Pick `TRUNCATE` only when wiping an entire table fast, with no need for filtering, triggers, or identity preservation. Otherwise `DELETE` is the safer, flexible default.

---
## ❓ Q&A Bank — Day 1 (with Answers)

---

**Q1.** Write a CREATE TABLE for Orders: `OrderId` (PK, auto-increment), `CustomerId` (FK to Customers), `OrderDate`, `Amount` (not negative, not null).

**Answer:**
```sql
CREATE TABLE Orders (
    OrderId    INT IDENTITY(1,1) PRIMARY KEY,
    CustomerId INT NOT NULL,
    OrderDate  DATE,
    Amount     INT NOT NULL CHECK (Amount >= 0),
    FOREIGN KEY (CustomerId) REFERENCES Customers(CustomerId)
);
```
*Watch for: `int(5)` is MySQL-only syntax, not valid the same way in SQL Server. `>= 0` vs `> 0` depends on whether zero should be allowed — read the spec literally.*

---

**Q2.** Difference between PRIMARY KEY and UNIQUE — when would a table need both?

**Answer:**
A `PRIMARY KEY` uniquely identifies each row, is implicitly `NOT NULL`, and a table can have only one. A `UNIQUE` constraint also enforces uniqueness but allows NULLs, and a table can have several. You use `UNIQUE` for **candidate keys** — columns that are naturally unique but weren't chosen as the identifying PK. Example: `EmployeeId` is the PK (used for joins/references), but `Email` should still be `UNIQUE` so two employees can't share an email, even though nothing references `Email` as an FK target.

---

**Q3.** Can you insert two NULLs into a UNIQUE column? Does it differ across databases?

**Answer:**
By ANSI SQL standard, NULL is never equal to NULL, so multiple NULLs in a UNIQUE column are allowed — MySQL, PostgreSQL, and Oracle permit this. **SQL Server is the exception**: it treats UNIQUE constraints as disallowing more than one NULL, deviating from the standard.

---

**Q4.** Add a CHECK constraint requiring `Email` to contain `@`. Does it block NULL emails?

**Answer:**
```sql
CREATE TABLE Student (
    Email VARCHAR(40) CHECK (CHARINDEX('@', Email) > 0)
);
```
No — it does **not** block NULL. `CHECK` constraints only reject rows where the condition evaluates to `FALSE`. `CHARINDEX('@', NULL)` returns `NULL`, and `NULL > 0` evaluates to `UNKNOWN`, not `FALSE` — SQL Server treats `UNKNOWN` as passing. To also block NULL, add `NOT NULL` explicitly alongside the CHECK.

---

**Q5.** Write an INSERT into a table with an IDENTITY PK — do you need to supply it?

**Answer:**
```sql
INSERT INTO Employees (Name, Salary, DeptId)
VALUES ('Arun', 50000, 3);
```
No — `EmpId` is `IDENTITY(1,1)`, so SQL Server auto-generates it. You can't supply a value unless you explicitly run `SET IDENTITY_INSERT Employees ON` first (used for data migration scenarios). Always list the column names explicitly in INSERT — protects against breakage if the schema changes later.

---

**Q6.** Write an UPDATE giving a 10% raise to DeptId = 3. What happens if WHERE is omitted?

**Answer:**
```sql
UPDATE Employees
SET Salary = Salary + (Salary * 0.1)
WHERE DeptId = 3;
```
SQL Server runs in **autocommit mode** by default — each DML statement commits immediately on execution, with no confirmation step. Forgetting `WHERE` updates and commits changes to *every row* in the table instantly. The only real safety nets are deliberate: wrap risky updates in `BEGIN TRAN` so you can `ROLLBACK` before committing, and run the equivalent `SELECT ... WHERE ...` first to confirm the target rows.

---

**Q7.** Write a DELETE filtered by DeptId = 3. DELETE vs TRUNCATE — why pick one over the other?

**Answer:**
```sql
DELETE FROM Employees WHERE DeptId = 3;
```
`DELETE` is a logged, row-by-row DML operation — supports `WHERE`, fires triggers, doesn't reset identity. `TRUNCATE` deallocates data pages directly, making it much faster since it's minimally logged, but it can't filter rows, skips triggers, resets the identity seed, and fails if the table is referenced by a foreign key. Pick `TRUNCATE` only when wiping an entire table fast with no need for filtering, triggers, or identity preservation — otherwise `DELETE` is the safer, flexible default.