# Grouping and Aggregation
- Aggregation collapses multiple input rows into a single summary value per group.
- While `JOIN` combines relations horizontally, `GROUP BY` summarizes them vertically.

## Core Aggregate Functions & `NULL` Semantics
- ANSI SQL provides five core set functions alongside statistical extensions.

| Function | Behavior | `NULL` Handling |
| :--- | :--- | :--- |
| `COUNT(*)` | Counts all rows in the group | Includes rows even if all columns are `NULL` |
| `COUNT(col)` | Counts non-null values in `col` | Ignores `NULL` values |
| `COUNT(DISTINCT col)` | Counts unique non-null values in `col` | Ignores `NULL` values |
| `SUM(col)` | Sums all non-null numeric values | Ignores `NULL`; returns `NULL` if all rows are `NULL` |
| `AVG(col)` | Arithmetic mean (`SUM(col) / COUNT(col)`) | Ignores `NULL` (does **not** treat `NULL` as `0`) |
| `MIN(col)` / `MAX(col)` | Smallest / largest non-null value | Ignores `NULL`; works on numbers, strings, and dates |

```sql
-- Whole-table aggregation (treats the entire table as a single group)
SELECT 
    COUNT(*) AS total_orders,
    COUNT(DISTINCT customer_id) AS unique_buyers,
    SUM(total_amount) AS gross_revenue,
    AVG(total_amount) AS avg_order_value,
    MIN(order_date) AS earliest_order,
    MAX(order_date) AS latest_order
FROM orders
WHERE status = 'COMPLETED';
```

### Critical `NULL` Trap in `AVG()`
- Suppose a table has three rows with discount values `10.00`, `20.00`, and `NULL`.
- `AVG(discount)` computes `(10 + 20) / 2 = 15.00` (ignoring the `NULL` row).
- `AVG(COALESCE(discount, 0.00))` computes `(10 + 20 + 0) / 3 = 10.00`.
- Always wrap nullable columns in `COALESCE(col, 0)` inside `AVG()` if missing values represent zero.

## The `GROUP BY` Clause
- `GROUP BY` partitions rows into buckets that share identical values across the grouping expressions, then computes one summary row per bucket.

```sql
-- 1. Single-column grouping
SELECT 
    category_id, 
    COUNT(*) AS product_count,
    AVG(unit_price) AS avg_unit_price
FROM products 
GROUP BY category_id;

-- 2. Multi-column grouping with customer metrics
SELECT 
    customer_id,
    status,
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_spent,
    MIN(order_date) AS first_order,
    MAX(order_date) AS last_order
FROM orders 
GROUP BY customer_id, status;
```

### The Single-Value Rule (Strict ANSI Compliance)
- Every column in the `SELECT` list must either:
    - Appear in the `GROUP BY` clause,
    - Be wrapped inside an aggregate function, or
    - Be functionally dependent on a `PRIMARY KEY` or `UNIQUE` column included in `GROUP BY` (ANSI SQL:1999+).

### Grouping by Derived Expressions (Alias Rule)
- Because `GROUP BY` executes logically before `SELECT`, we cannot reference a `SELECT` alias inside `GROUP BY` in strict ANSI SQL.
- Repeat the expression in `GROUP BY`, or compute it in a subquery/CTE.

```sql
SELECT 
    category_id, 
    CASE 
        WHEN unit_price < 50.00 THEN 'Budget'
        WHEN unit_price < 200.00 THEN 'Mid-Range'
        ELSE 'Premium'
    END AS price_tier,
    COUNT(*) AS product_count
FROM products 
GROUP BY 
    category_id, 
    CASE 
        WHEN unit_price < 50.00 THEN 'Budget'
        WHEN unit_price < 200.00 THEN 'Mid-Range'
        ELSE 'Premium'
    END;
```

## Filtering Groups with `HAVING` Clause

| Clause | Execution Phase | Can reference raw ungrouped columns? | Can reference aggregate functions? |
|---|---|---|---|
| `WHERE` | Before `GROUP BY` | Yes | No |
| `HAVING` | After `GROUP BY` | Only if included in `GROUP BY` | Yes |

- Never put a non-aggregate condition inside `HAVING` if it can go in `WHERE` (e.g., `HAVING status = 'COMPLETED'`).
- Filtering early in `WHERE` reduces the number of rows the database must sort or hash during `GROUP BY`.

```sql
-- Combine WHERE (row filter) and HAVING (group filter)
SELECT 
    customer_id,
    COUNT(*) AS completed_orders,
    SUM(total_amount) AS lifetime_spend
FROM orders 
WHERE status = 'COMPLETED'
GROUP BY customer_id
HAVING COUNT(*) >= 3 
   AND SUM(total_amount) > 1000.00;

-- HAVING with a scalar subquery (categories priced 20% above global average)
SELECT 
    category_id,
    AVG(unit_price) AS category_avg_price
FROM products 
GROUP BY category_id
HAVING AVG(unit_price) > (
    SELECT AVG(unit_price) * 1.20 
    FROM products
);
```

## ANSI String & Filtered Aggregation

### Ordered String Aggregation
- Instead of vendor-specific `GROUP_CONCAT` (MySQL) or `STRING_AGG` (PostgreSQL/SQL Server), ANSI SQL:2016 defines `LISTAGG` with deterministic ordering.

```sql
SELECT 
    category_id,
    LISTAGG(product_name, ', ') WITHIN GROUP (ORDER BY product_name ASC) AS catalog_list
FROM products 
GROUP BY category_id;
```

### Selective Aggregation
- The `FILTER` clause applies a predicate to an individual aggregate function without restricting the rest of the query.
- In engines that do not yet support `FILTER`, conditional aggregation with `CASE WHEN` achieves the exact same result.

```sql
SELECT 
    customer_id,
    COUNT(*) AS total_orders,
    COUNT(*) FILTER (WHERE status = 'COMPLETED') AS completed_orders,
    COUNT(*) FILTER (WHERE status = 'CANCELLED') AS cancelled_orders,
    COALESCE(SUM(total_amount) FILTER (WHERE status = 'COMPLETED'), 0.00) AS net_revenue
FROM orders
GROUP BY customer_id;
```

## Multi-Dimensional Grouping
- ANSI SQL:1999 introduced OLAP grouping extensions that compute multiple levels of subtotals in a single table pass.

### Explicit Subtotal Combinations

```sql
SELECT 
    category_id,
    EXTRACT(YEAR FROM order_date) AS order_year,
    SUM(oi.quantity * oi.unit_price) AS revenue
FROM orders AS o
INNER JOIN order_items AS oi ON o.order_id = oi.order_id
INNER JOIN products AS p ON oi.product_id = p.product_id
GROUP BY GROUPING SETS (
    (category_id, EXTRACT(YEAR FROM order_date)), -- Detail level
    (category_id),                                -- Subtotal per category
    (EXTRACT(YEAR FROM order_date)),              -- Subtotal per year
    ()                                            -- Grand total
);
```

### Hierarchical Subtotals
- Generates subtotals moving right-to-left down a hierarchy.
- `ROLLUP(a, b, c)` is shorthand for `GROUPING SETS ((a, b, c), (a, b), (a), ())`.

```sql
SELECT 
    r.region_name,
    EXTRACT(YEAR FROM o.order_date) AS order_year,
    SUM(o.total_amount) AS regional_revenue
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.customer_id
INNER JOIN regions AS r ON c.region_id = r.region_id
GROUP BY ROLLUP (r.region_name, EXTRACT(YEAR FROM o.order_date));
```

### All Possible Combinations
- Generates subtotals for all $2^n$ subsets of the listed columns.
- `CUBE(a, b)` equals `GROUPING SETS ((a, b), (a), (b), ())`.

```sql
SELECT 
    status,
    EXTRACT(YEAR FROM order_date) AS order_year,
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_revenue
FROM orders
GROUP BY CUBE (status, EXTRACT(YEAR FROM order_date));
```

### Disambiguating Subtotal `NULL`s with `GROUPING()`
- `ROLLUP` and `CUBE` insert `NULL` into rolled-up columns to represent "all values".
- If the underlying column already contains real `NULL`s (such as `employees.manager_id`), use the ANSI `GROUPING(col)` function.
- It returns `1` when the `NULL` is a generated subtotal and `0` when it is an actual data value.

```sql
SELECT 
    CASE WHEN GROUPING(department) = 1 THEN 'ALL DEPARTMENTS' ELSE department END AS dept,
    CASE WHEN GROUPING(manager_id) = 1 THEN 'ALL MANAGERS' ELSE COALESCE(CAST(manager_id AS VARCHAR(10)), 'No Manager (CEO)') END AS manager,
    COUNT(*) AS headcount,
    SUM(salary) AS payroll
FROM employees
GROUP BY ROLLUP (department, manager_id);
```
