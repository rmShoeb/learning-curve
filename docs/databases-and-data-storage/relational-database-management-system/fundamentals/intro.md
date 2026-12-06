# Introduction to RDBMS & SQL

## What is an RDBMS?

- A Relational Database Management System (RDBMS) is software that stores, manages, and retrieves data structured according to the Relational Model.
- Rather than storing data as flat files or hierarchical trees, an RDBMS organizes data into two-dimensional tables (relations) linked by shared keys, using Structured Query Language as its declarative interface.

### Popular RDBMS Engines
- **IBM DB2**: Enterprise database for large-scale applications
- **Microsoft SQL Server**: Microsoft's enterprise database, tightly integrated into the Windows/.NET ecosystem with strong BI and analytical tooling.
- **MySQL / MariaDB**: Open-source, widely used for web applications, favoring read speed and operational simplicity.
- **Oracle Database**: Enterprise-grade RDBMS engineered for massive transactional workloads, partitioning, and high-availability clustering.
- **PostgreSQL**: Advanced open-source object-relational database, known for strict ANSI SQL compliance, MVCC concurrency, and extensibility.
- **SQLite**: Lightweight, serverless, zero-configuration embedded database, stored as a single file on disk—ubiquitous in mobile apps and local tooling.

## Why use an RDBMS?

### ACID Properties
- Transactions in an RDBMS adhere to four guarantees that protect data reliability during concurrent access and system failures.
- **Atomicity:** A transaction is an indivisible unit of work, either all operations succeed and commit, or all fail and roll back (e.g., inserting into `orders` and `payments` together).
- **Consistency:** Any transaction moves the database from one valid state to another, enforcing all defined constraints, cascades, and triggers.
- **Isolation:** Concurrent transactions execute as if they were running sequentially, preventing dirty reads or race conditions.
- **Durability:** Once a transaction is committed, its changes survive power loss or crashes.

### Four Pillars of Data Integrity
1. **Entity Integrity:** Ensures every row is uniquely identifiable and never null (`PRIMARY KEY`).
2. **Referential Integrity:** Guarantees relationships between tables remain valid. A foreign key must match an existing primary key or be `NULL` (`FOREIGN KEY`).
3. **Domain Integrity:** Enforces valid data formats, types, and ranges on every column (e.g., `DECIMAL(10, 2)`, `NOT NULL`).
4. **User-Defined Integrity:** Enforces custom business rules (e.g., `CHECK (unit_price >= 0)`).

## Relational Model

### Core Components
In formal relational theory, everyday database terms map to mathematical set theory concepts.

| SQL / Practical Term | Formal Relational Term | Definition | Schema Example |
| :--- | :--- | :--- | :--- |
| **Table** | **Relation** | A set of tuples sharing the same attributes | `customers` |
| **Row** | **Tuple** | A single unordered record representing one entity instance | Customer `#101` (Jane Doe) |
| **Column** | **Attribute** | A named property with a defined data type | `email`, `created_at` |
| **Data Type / Constraints** | **Domain** | The pool of legal values allowed for an attribute | `VARCHAR(100)`, `BOOLEAN` |
| **Column Count** | **Degree (Arity)** | Number of attributes in a relation | `customers` has degree `7` |
| **Row Count** | **Cardinality** | Number of tuples currently in a relation | `50,000` customer rows |

> **Set-Based Principle:** In pure relational theory, rows in a table have no inherent order. Without an explicit `ORDER BY` clause, an RDBMS makes zero guarantees about the sequence in which rows are returned.

### Relationship Types

![Entity relationship types](https://timweninger.com/wp-content/uploads/2021/08/image-27.png)

- **One-to-One (1:1):** One record in Table A links to at most one record in Table B (used for splitting sensitive data or optional extensions).
- **One-to-Many (1:N):** The most common relationship. One record in Table A links to many records in Table B (e.g., one `customer` places many `orders`).
- **Many-to-Many (M:N):** Records in Table A link to many records in Table B and vice versa. Resolved physically using a junction/bridge table (e.g., `orders` and `products` are linked via `order_items`).
- **Self-Referencing (Recursive):** A table references its own primary key (e.g., `employees.manager_id` -> `employees.employee_id`, or `categories.parent_id` -> `categories.category_id`).

## RDBMS Architecture
When a SQL query is sent to a database server, it passes through a multi-stage internal pipeline before returning rows.

![RDBMS Architecture](../images/RDBMS-architecture.png)

- **Declarative vs. Imperative:**
    - SQL is declarative.
    - We specify *what* data we want, not *how* to fetch it.
    - The **Query Optimizer** acts as the brain of the RDBMS, evaluating table statistics and indexes to choose the fastest physical execution strategy.
- **Buffer Pool vs. Disk:**
    - Disk I/O is orders of magnitude slower than RAM.
    - The Storage Engine caches frequently accessed data pages (typically 8 KB or 16 KB blocks) in memory inside the **Buffer Pool**.
- **Write-Ahead Logging (WAL):**
    - Before modifying actual data files on disk, every change is appended sequentially to a durable transaction log.
    - If the server crashes, the RDBMS replays the WAL to recover committed transactions and roll back incomplete ones.

## SQL Overview & Sublanguages
- SQL is standardized by ANSI/ISO, though every vendor adds proprietary extensions (e.g., T-SQL for SQL Server, PL/pgSQL for PostgreSQL).
- SQL commands are categorized into five sublanguages.

| Sublanguage | Purpose | Key Commands |
| :--- | :--- | :--- |
| **DDL** *(Data Definition Language)* | Defines and modifies database structure/schema | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` |
| **DML** *(Data Manipulation Language)* | Inserts, modifies, and removes row data | `INSERT`, `UPDATE`, `DELETE`, `MERGE` |
| **DQL** *(Data Query Language)* | Retrieves and shapes data from relations | `SELECT` |
| **DCL** *(Data Control Language)* | Manages permissions and access control | `GRANT`, `REVOKE` |
| **TCL** *(Transaction Control Language)* | Manages transactional boundaries and state | `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

## Logical Query Processing Order

One of the most important concepts in SQL is that **the order you write a query is NOT the order the RDBMS evaluates it**.

### Written (Lexical) Order

```sql
SELECT customer_id, COUNT(order_id) AS total_orders
FROM orders
WHERE status = 'COMPLETED'
GROUP BY customer_id
HAVING COUNT(order_id) > 2
ORDER BY total_orders DESC
LIMIT 5;
```

### Actual Logical Execution Order
1. `FROM` & `JOIN`: Identifies base tables and computes Cartesian products/joins.
2. `WHERE`: Filters individual rows before grouping (cannot use column aliases defined in `SELECT`).
3. `GROUP BY`: Buckets surviving rows into groups based on distinct column values.
4. `HAVING`: Filters entire groups based on aggregate conditions.
5. `SELECT`: Evaluates expressions, window functions, and assigns column aliases.
6. `DISTINCT`: Removes duplicate rows from the projected result set.
7. `ORDER BY`: Sorts the final result set (the first phase where `SELECT` aliases are reliably visible).
8. `LIMIT` / `OFFSET` (`FETCH FIRST`): Restricts the number of rows returned to the client.

> **Why this matters:** Understanding this pipeline immediately explains why `WHERE total_orders > 2` fails with an "unknown column" error as `WHERE` runs at Step 2, long before `SELECT` creates the `total_orders` alias at Step 5.

## Resources
- [Codd's 12 Rules for Relational Databases](https://en.wikipedia.org/wiki/Codd%27s_12_rules)
- [Database Normalization Tutorial](https://www.studytonight.com/dbms/database-normalization.php)
- [ACID Properties Explained](https://database.guide/what-are-acid-properties-in-a-database/)