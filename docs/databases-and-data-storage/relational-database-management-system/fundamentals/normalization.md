# Data Normalization

## What is it?
- Normalization can solve the problem of data redundancy and organize the data using different forms.
- It is the process of structuring data in a database, which involves creating tables and defining relationships between them by implementing rules that safegurd the data, enhance flexibility by reducing redundancy and preventing inconsistent dependencies.
- It is a systematic technique of decomposing tables to eliminate data repitition and helps organizing the data.

## Why Normalization is Needed
- When unrelated facts are bundled into a single table, routine `INSERT`, `UPDATE`, and `DELETE` operations cause modification anomalies.

| `order_id` | `customer_id` | `customer_email` | `region_name` | `product_id` | `product_name` | `unit_price` | `quantity` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `1001` | `101` | `alice@example.com` | North America | `501` | Keyboard | `120.00` | `1` |
| `1001` | `101` | `alice@example.com` | North America | `502` | Mouse | `40.00` | `2` |
| `1002` | `101` | `alice@example.com` | North America | `501` | Keyboard | `120.00` | `1` |

- **Insertion Anomaly:**
    - Cannot add a new product (`503`, `USB-C Hub`) or a new region (`Europe`) to the database until a customer actually places an order for it, because `order_id` is part of the primary key.
- **Update Anomaly:**
    - If `Alice` changes her email address, we must update every single row where she appears.
    - Missing even one row leaves contradictory emails for `customer_id = 101` in the database.
- **Deletion Anomaly:**
    - If Order `1002` is cancelled and deleted, and it was the only order containing a rare product, deleting that order row unintentionally wipes out the product's existence and price from the database.

## Core Prerequisites
- Understanding Normal Forms requires three precise definitions.
- **Functional Dependency ($X \rightarrow Y$):**
    - Attribute(s) $X$ uniquely determine attribute(s) $Y$.
    - Knowing $X$ guarantees there is at most one value of $Y$ (e.g., `customer_id` $\rightarrow$ `email`, and `(order_id, product_id)` $\rightarrow$ `quantity`).
- **Candidate Key:**
    - A minimal set of attributes that uniquely identifies every tuple in a table.
    - One candidate key is chosen as the Primary Key, any others remain Alternate Keys (`UNIQUE`).
- **Prime vs. Non-Prime Attribute:**
    - **Prime Attribute:** Any column that is part of at least one candidate key.
    - **Non-Prime Attribute:** Any column that does not belong to any candidate key.

## Normal Forms
- Each normal form builds cumulatively on the previous level.
- A table cannot be in 3NF unless it already satisfies 1NF and 2NF.

### First Normal Form (1NF)
- Atomicity states that a single cell cannot hold multiple values, it must hold only a single attribute.
- A table is referred to as being in its First Normal Form if the atomicity of the table is 1.
- It disallows the multi-valued attribute, composite attribute, and their combinations.
- The following are not permitted in a table to make sure it is in 1NF:
    - Using row order to convey information.
    - Mixing data type within same column.
    - No primary key.
    - Repeating groups.

#### Example

This data is not normalized.

order_id | customer_id | product_ids   | quantities
---------|-------------|---------------|-----------
1001     | 101         | 501, 502      | 1, 2

To make this 1NF, split multi-valued cells into separate rows with a composite primary key `(order_id, item_id)`.

```sql
CREATE TABLE order_sheet_1nf (
    order_id       INTEGER        NOT NULL,
    item_id        INTEGER        NOT NULL,
    customer_id    INTEGER        NOT NULL,
    customer_email VARCHAR(100)   NOT NULL,
    region_id      INTEGER        NOT NULL,
    region_name    VARCHAR(50)    NOT NULL,
    product_id     INTEGER        NOT NULL,
    product_name   VARCHAR(150)   NOT NULL,
    unit_price     DECIMAL(10, 2) NOT NULL,
    quantity       INTEGER        NOT NULL,
    PRIMARY KEY (order_id, item_id)
);
```

### Second Normal Form (2NF)
- No Partial Dependencies.
- It is about how the non-key columns of a table are related to the primary column.
- Each non-key attribute must depend on the entire primary key.

#### Example
Violation in `order_sheet_1nf`:
- The primary key is `(order_id, item_id)`, yet:
    - `customer_id`, `customer_email`, `region_id`, and `region_name` depend only on `order_id` (partial dependency).
    - `quantity`, `product_id`, `product_name`, and `unit_price` depend on `(order_id, item_id)`.

To make this 2NF, extract order-level attributes into `orders`.

```sql
CREATE TABLE orders_2nf (
    order_id       INTEGER      PRIMARY KEY,
    customer_id    INTEGER      NOT NULL,
    customer_email VARCHAR(100) NOT NULL,
    region_id      INTEGER      NOT NULL,
    region_name    VARCHAR(50)  NOT NULL
);

CREATE TABLE order_items_2nf (
    order_id     INTEGER        NOT NULL,
    item_id      INTEGER        NOT NULL,
    product_id   INTEGER        NOT NULL,
    product_name VARCHAR(150)   NOT NULL,
    unit_price   DECIMAL(10, 2) NOT NULL,
    quantity     INTEGER        NOT NULL,
    PRIMARY KEY (order_id, item_id),
    FOREIGN KEY (order_id) REFERENCES orders_2nf (order_id)
);
```

### Third Normal Form (3NF)
- No Transitive Dependencies between a non-key attribute and the primary key.
- Every non-key attribute on the table should depend on the key, the whole key, and nothing but the key.

#### Example
Violations in `orders_2nf` and `order_items_2nf`:
- In `orders_2nf`:
    - `order_id` $\rightarrow$ `customer_id` $\rightarrow$ `customer_email`, and `customer_id` $\rightarrow$ `region_id` $\rightarrow$ `region_name`.
- In `order_items_2nf`:
    - `(order_id, item_id)` $\rightarrow$ `product_id` $\rightarrow$ `product_name`.

To resolve this to 3NF, separate `regions`, `customers`, and `products` into dedicated tables.

```sql
CREATE TABLE regions (
    region_id   INTEGER     PRIMARY KEY,
    region_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE customers (
    customer_id INTEGER      PRIMARY KEY,
    email       VARCHAR(100) NOT NULL UNIQUE,
    region_id   INTEGER      NOT NULL,
    FOREIGN KEY (region_id) REFERENCES regions (region_id)
);

CREATE TABLE products (
    product_id   INTEGER        PRIMARY KEY,
    product_name VARCHAR(150)   NOT NULL,
    unit_price   DECIMAL(10, 2) NOT NULL
);

CREATE TABLE orders (
    order_id    INTEGER PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers (customer_id)
);

CREATE TABLE order_items (
    order_id   INTEGER        NOT NULL,
    item_id    INTEGER        NOT NULL,
    product_id INTEGER        NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL, -- Snapshot price at time of purchase! Frozen price at checkout, not transitive dependecy.
    quantity   INTEGER        NOT NULL,
    PRIMARY KEY (order_id, item_id),
    FOREIGN KEY (order_id) REFERENCES orders (order_id),
    FOREIGN KEY (product_id) REFERENCES products (product_id)
);
```

### Boyce-Codd Normal Form (BCNF)
- This very similar to 3NF but stricter.
- 3NF allows a dependency $X \rightarrow Y$ when $Y$ is a prime attribute (part of a candidate key), even if $X$ is not a superkey.
- BCNF closes that loophole, every determinant on the left-hand side of an arrow must be a superkey.

#### Example
- Each customer belongs to one region, and each region has multiple account managers.
- *Rule:* Each account manager handles only one region, though a customer may work with different managers across product lines.
- Candidate keys for `(customer_id, region_id, manager_id)`:
    - `(customer_id, manager_id)` $\rightarrow$ determines `region_id`
    - `(customer_id, region_id)` $\rightarrow$ could have multiple managers if rule wasn't 1:1. If each `(customer, region)` has one manager, both are candidate keys.
- Because `manager_id` $\rightarrow$ `region_id` holds, `manager_id` determines a prime attribute `(region_id)` without being a superkey itself.
- *Fix:* Decompose into `manager_regions(manager_id, region_id)` and `customer_managers(customer_id, manager_id)`.

### Fourth Normal Form (4NF)
- No Multi-Valued Dependencies.
- A relation is in 4NF if it is in BCNF and contains no non-trivial Multi-Valued Dependencies ($X \twoheadrightarrow Y$).
- An MVD occurs when one entity has two or more independent 1:N attributes stored in the same table, forcing a Cartesian product of rows.

#### Example
- A BCNF table with all-key primary key `(product_id, color, warehouse)`.
- If a keyboard comes in 2 colors (`Black`, `White`) and is stocked in 2 warehouses (`East`, `West`), storing both independent facts in one table forces $2 \times 2 = 4$ rows instead of $2 + 2 = 4$ separate independent facts (which explodes to $10 \times 10 = 100$ rows as lists grow).
- Resolved to 4NF
    - Split independent multi-valued facts into two tables, `product_colors(product_id, color)` and `product_warehouses(product_id, warehouse)`

### Fifth Normal Form (5NF)
- A relation is in 5NF if it is in 4NF and cannot be further decomposed into smaller tables without losing data or generating spurious rows when joined back together (join dependencies).
- 5NF only arises when a ternary (3-way) relationship has symmetric business constraints across all three pairs.
- For example, `Supplier`, `Product`, and `Region` where a supplier ships a product to a region if and only if the supplier supplies that product, serves that region, and the region buys that product.
- In practical software engineering, 3NF / BCNF is the standard design target for transactional schemas.

### Comparison of Normal Forms

| Normal Form | Eliminates | Rule to Satisfy |
|---|---|---|
| 1NF | Repeating groups & non-atomic cells | Single scalar value per cell; explicit Primary Key |
| 2NF | Partial dependencies | Every non-prime attribute depends on the whole composite PK |
| 3NF | Transitive dependencies | No non-prime attribute depends on another non-prime attribute |
| BCNF | Overlapping candidate key anomalies | Every determinant $X$ in $X \rightarrow Y$ is a superkey |
| 4NF | Independent multi-valued dependencies | Independent 1:N attributes live in separate tables |
| 5NF | Symmetric ternary join dependencies | Cannot be losslessly decomposed into 3+ projections |

## Denormalization
- It is the intentional introduction of controlled redundancy into a normalized schema to optimize read performance.

### Normalized (OLTP) vs. Denormalized (OLAP)

| Dimension | Normalized Schema (3NF / BCNF) | Denormalized Schema (Star / Snowflake / Flat) |
|---|---|---|
| Primary Workload | OLTP (Online Transaction Processing — frequent `INSERT`/`UPDATE`/`DELETE`) | OLAP (Online Analytical Processing — heavy `SELECT` aggregations) |
| Write Speed | Fast (single row updated in one place) | Slower (multiple redundant copies must stay in sync) |
| Read Speed | Requires multi-table `JOIN`s | Fast (fewer joins, pre-computed summaries) |
| Data Integrity | Guaranteed by constraints & single source of truth | Must be maintained via triggers, batch jobs, or application logic |

### Common Practical Denormalization Patterns
- **Cached Aggregates:** Storing `orders.total_amount` directly on the `orders` header row instead of re-summing `order_items` on every query.
- **Historical Snapshots:** Storing `order_items.unit_price` at checkout so later changes to `products.unit_price` do not alter past invoices.
- **Dimensional Warehousing (Star Schema):** Flattening `products` + `categories` into a single `dim_products` table for BI reporting tools.
- **Golden Rule:** Always normalize first (3NF/BCNF) to establish a clean, anomaly-free source of truth, and denormalize selectively only after profiling proves that specific joins or aggregations are genuine bottlenecks.

## Resources
- [Learn Database Normalization - 1NF, 2NF, 3NF, 4NF, 5NF](https://www.youtube.com/watch?v=GFQaEYEc8_8)
- [Database Normalization: 1NF, 2NF, 3NF & BCNF Examples](https://www.digitalocean.com/community/tutorials/database-normalization)
- [Normalization in SQL (1NF - 5NF): A Beginner’s Guide](https://www.datacamp.com/tutorial/normalization-in-sql)
- [Normalization in SQL and DBMS: Concepts & Benefits](https://www.simplilearn.com/tutorials/sql-tutorial/what-is-normalization-in-sql)
- [Database Normalization in SQL Server](https://dotnettutorials.net/lesson/database-normalization-sql-server/)
- [Denormalization in Databases: When and How to Use It](https://www.datacamp.com/tutorial/denormalization)
- [Database System Concepts - Abraham Silberschatz, Henry F. Korth, S. Sudarshan](https://mrce.in/ebooks/Database%20System%20Concepts%207th%20Ed.pdf)