# Core SQL Concepts

## Relational Algebra Foundations
- SQL is built on Relational Algebra, a procedural mathematical query language that takes one or two relations as input and produces a new relation as output..

| Operator | Symbol | Purpose | ANSI SQL Equivalent |
| :--- | :---: | :--- | :--- |
| **Selection** | $\sigma$ (Sigma) | Filters rows (tuples) that satisfy a predicate | `WHERE` |
| **Projection** | $\pi$ (Pi) | Selects specific columns (attributes) and removes duplicates | `SELECT DISTINCT col1, col2` |
| **Cartesian Product** | $\times$ (Times) | Pairs every row of Table A with every row of Table B | `CROSS JOIN` |
| **Join** | $\bowtie$ (Bowtie) | Combines rows from two relations based on a matching condition | `INNER JOIN ... ON` |
| **Union** | $\cup$ | Combines tuples from two union-compatible relations | `UNION` |
| **Difference** | $-$ | Returns tuples in Relation A that are not in Relation B | `EXCEPT` |
| **Rename** | $\rho$ (Rho) | Renames a relation or attribute | `AS` (aliasing) |

### Closure Property
- Because every relational algebra operation outputs a valid relation, operations can be nested arbitrarily.
- This is the mathematical basis for subqueries and CTEs.

## Basic CRUD Operations

### Ceate (`INSERT`) Operations

```sql
-- Single row insert
INSERT INTO customers (customer_id, first_name, last_name, email, region_id, created_at) 
VALUES (101, 'John', 'Doe', 'john.doe@example.com', 1, CURRENT_TIMESTAMP);

-- Multiple row insert (ANSI Table Value Constructor)
INSERT INTO products (product_id, product_name, category_id, unit_price, cost_price) 
VALUES 
    (501, 'Mechanical Keyboard', 2, 129.99, 65.00),
    (502, 'Wireless Mouse', 2, 49.99, 20.00),
    (503, 'USB-C Hub', 3, 79.99, 32.50);

-- Insert using DEFAULT keyword
INSERT INTO orders (order_id, customer_id, order_date, status, total_amount) 
VALUES (1001, 101, CURRENT_TIMESTAMP, 'PENDING', DEFAULT);

-- Insert from a query result set
INSERT INTO audit_logs (log_id, table_name, action_type, record_id, changed_by, changed_at)
SELECT 
    order_id + 90000,
    'orders',
    'ARCHIVE',
    order_id,
    CURRENT_USER,
    CURRENT_TIMESTAMP
FROM orders
WHERE order_date < TIMESTAMP '2023-01-01 00:00:00';
```

### Read (`SELECT`) Operations

```sql
-- Projection of specific attributes with derived expressions
SELECT 
    product_id,
    product_name,
    unit_price,
    cost_price,
    (unit_price - cost_price) AS profit_margin,
    ROUND(((unit_price - cost_price) / unit_price) * 100, 2) AS margin_pct
FROM products;

-- Eliminating duplicate tuples (Relational Projection)
SELECT DISTINCT region_id 
FROM customers;
```

### `UPDATE` Operations

```sql
-- Single attribute update
UPDATE products 
SET unit_price = 119.99 
WHERE product_id = 501;

-- Multi-column update with arithmetic expression
UPDATE products 
SET 
    unit_price = unit_price * 1.05,
    cost_price = cost_price * 1.02
WHERE category_id = 2;

-- Correlated subquery update (ANSI standard)
UPDATE orders
SET total_amount = (
    SELECT COALESCE(SUM(quantity * (unit_price - discount)), 0.00)
    FROM order_items
    WHERE order_items.order_id = orders.order_id
)
WHERE status = 'PENDING';
```

### `DELETE` Operations

```sql
-- Filtered deletion
DELETE FROM orders 
WHERE status = 'CANCELLED' 
  AND order_date < TIMESTAMP '2023-01-01 00:00:00';

-- Safe deletion using NOT EXISTS (avoids NULL traps)
DELETE FROM customers 
WHERE NOT EXISTS (
    SELECT 1 
    FROM orders 
    WHERE orders.customer_id = customers.customer_id
);

-- Delete all rows (DML, logged row-by-row, can be rolled back)
DELETE FROM audit_logs;
```

## Filtering, Sorting & Pagination

### `WHERE` Clause Predicates

```sql
-- Standard comparison operators (=, <>, <, <=, >, >=)
SELECT product_name, unit_price 
FROM products 
WHERE unit_price >= 50.00 AND category_id <> 1;

-- Inclusive range check (BETWEEN is inclusive of both endpoints)
SELECT order_id, order_date, total_amount 
FROM orders 
WHERE total_amount BETWEEN 100.00 AND 500.00;

-- Pattern matching (% = 0 or more chars, _ = exactly 1 char)
SELECT first_name, last_name, email 
FROM customers 
WHERE last_name LIKE 'Sm%' AND email LIKE '%@example.com';

-- Escaping literal wildcard characters
SELECT product_name 
FROM products 
WHERE product_name LIKE '%100!%%' ESCAPE '!';

-- ANSI temporal extraction (replaces vendor-specific YEAR()/MONTH())
SELECT order_id, order_date 
FROM orders 
WHERE EXTRACT(YEAR FROM order_date) = 2025
  AND EXTRACT(MONTH FROM order_date) = 12;

-- NULL checks (IS NULL / IS NOT NULL)
SELECT employee_id, first_name, last_name 
FROM employees 
WHERE manager_id IS NULL;

-- Set membership
SELECT product_name, category_id 
FROM products 
WHERE category_id IN (1, 2, 3);
```

### `ORDER BY` Sorting

```sql
-- Multi-attribute sorting
SELECT product_id, category_id, unit_price 
FROM products 
ORDER BY category_id ASC, unit_price DESC;

-- Sorting by derived alias (valid because ORDER BY runs after SELECT)
SELECT 
    product_name,
    (unit_price - cost_price) AS profit_margin
FROM products 
ORDER BY profit_margin DESC;

-- Explicit NULL ordering (ANSI SQL:2003 standard)
SELECT employee_id, first_name, manager_id 
FROM employees 
ORDER BY manager_id ASC NULLS FIRST;
```

### ANSI Pagination (`OFFSET` / `FETCH`)

```sql
-- Skip first 20 rows, return next 10 rows
SELECT product_id, product_name, unit_price 
FROM products 
ORDER BY product_id ASC
OFFSET 20 ROWS 
FETCH NEXT 10 ROWS ONLY;

-- Top-N with ties (includes extra rows if they tie with the 5th row's sort value)
SELECT order_id, total_amount 
FROM orders 
ORDER BY total_amount DESC
FETCH FIRST 5 ROWS WITH TIES;
```

## Reading
- [Modern SQL: Beyond Relational](https://modern-sql.com/)
- [Efficient column updates in SQL](https://www.atlassian.com/data/sql/how-to-update-a-column-based-on-a-filter-of-another-column)