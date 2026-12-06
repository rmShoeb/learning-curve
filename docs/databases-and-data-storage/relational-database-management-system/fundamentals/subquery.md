# Subqueries
- A subquery, or inner query, is a `SELECT` statement that is nested inside another SQL statement like `SELECT`, `INSERT`, `UPDATE`, or `DELETE`.
- It's a powerful tool for performing complex data retrieval by breaking the problem into sequential logical steps.
- They can be used to create complex queries that would be difficult to express with joins alone.
- Subqueries are classified in two orthogonal ways.
    1. **By what they return:** Scalar $(1 \times 1)$, Row $(1 \times N)$, Multi-Row $(M \times 1)$, or Table / Inline $(M \times N)$.
    2. **By execution dependency:** Non-correlated (independent) vs. Correlated (references outer query columns).

## Scalar Subqueries
- It returns at most one row and one column, so it can be used anywhere a single literal expression is legal (`SELECT`, `WHERE`, `HAVING`, `CASE`, or `SET`).
- If the subquery returns zero rows, it evaluates to `NULL`.
- If it returns more than one row, the RDBMS throws a runtime cardinality error.

```sql
-- 1. Products priced above the catalog average
SELECT 
    product_name,
    unit_price,
    (SELECT AVG(unit_price) FROM products) AS catalog_avg,
    unit_price - (SELECT AVG(unit_price) FROM products) AS price_diff
FROM products
WHERE unit_price > (SELECT AVG(unit_price) FROM products)
ORDER BY unit_price DESC;

-- 2. Employees earning more than the company average
SELECT 
    first_name, 
    last_name, 
    department, 
    salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

## Row-based Subqueries
Return multiple columns but single row, used with row constructors.

```sql
-- Find the earliest registered customer who placed an order over $1,000
SELECT customer_id, first_name, last_name, created_at
FROM customers
WHERE (customer_id, created_at) = (
    SELECT c.customer_id, c.created_at
    FROM customers AS c
    WHERE c.customer_id IN (
        SELECT customer_id 
        FROM orders 
        WHERE total_amount > 1000.00
    )
    ORDER BY c.created_at ASC
    FETCH FIRST 1 ROW ONLY
);
```

## Multi-Row / Table Subqueries
- When a subquery returns a single column across multiple rows, pair it with multi-row comparison operators.

| Operator | Meaning |
|---|---|
| `x IN (subquery)` | Equivalent to `x = ANY (subquery)`. True if `x` matches at least one row. |
| `x NOT IN (subquery)` | Equivalent to `x <> ALL (subquery)`. Warning: Returns `UNKNOWN` (0 rows) if the subquery yields any `NULL`. |
| `x > ANY (subquery)` | True if `x` is greater than at least one value (i.e., greater than `MIN`). `SOME` is an ANSI synonym for `ANY`. |
| `x > ALL (subquery)` | True if `x` is greater than every value returned (i.e., greater than `MAX`). |

```sql
-- 1. Multi-column IN: Find the highest-priced product(s) in each category
SELECT category_id, product_name, unit_price
FROM products
WHERE (category_id, unit_price) IN (
    SELECT category_id, MAX(unit_price)
    FROM products
    GROUP BY category_id
);

-- 2. ALL operator: Products more expensive than EVERY product in Category 2
SELECT product_name, unit_price
FROM products
WHERE unit_price > ALL (
    SELECT unit_price 
    FROM products 
    WHERE category_id = 2
);

-- 3. ANY operator: Employees earning more than AT LEAST ONE employee in 'Sales'
SELECT first_name, last_name, department, salary
FROM employees
WHERE department <> 'Sales'
  AND salary > ANY (
      SELECT salary 
      FROM employees 
      WHERE department = 'Sales'
  );
```

## Inline Views / Derived Tables
- A table subquery in the `FROM` clause acts as a virtual table (called a derived table or inline view) for the duration of the query.
- ANSI SQL requires every derived table to have an explicit alias (`AS alias_name`).

```sql
-- Customer spend segmentation using a derived table
SELECT 
    customer_tier,
    COUNT(*) AS customer_count,
    AVG(total_spent) AS avg_tier_spend
FROM (
    SELECT 
        c.customer_id,
        COALESCE(SUM(o.total_amount), 0.00) AS total_spent,
        CASE 
            WHEN COALESCE(SUM(o.total_amount), 0.00) >= 5000.00 THEN 'Platinum'
            WHEN COALESCE(SUM(o.total_amount), 0.00) >= 1000.00 THEN 'Gold'
            ELSE 'Standard'
        END AS customer_tier
    FROM customers AS c
    LEFT JOIN orders AS o 
        ON c.customer_id = o.customer_id 
       AND o.status = 'COMPLETED'
    GROUP BY c.customer_id
) AS customer_summary
GROUP BY customer_tier
ORDER BY avg_tier_spend DESC;
```

## Correlated Subquery
- A correlated subquery references one or more columns from the outer query.
- Conceptually, it is re-evaluated for each candidate row of the outer query.
- Though modern query optimizers often rewrite simple correlated subqueries into hash or merge semi-joins.

```sql
-- 1. Find employees earning the highest salary within their own department
SELECT e1.department, e1.first_name, e1.last_name, e1.salary
FROM employees AS e1
WHERE e1.salary = (
    SELECT MAX(e2.salary)
    FROM employees AS e2
    WHERE e2.department = e1.department
);

-- 2. Orders exceeding that specific customer's personal average order value
SELECT 
    c.first_name,
    c.last_name,
    o1.order_id,
    o1.order_date,
    o1.total_amount
FROM customers AS c
INNER JOIN orders AS o1 
    ON c.customer_id = o1.customer_id
WHERE o1.total_amount > (
    SELECT AVG(o2.total_amount)
    FROM orders AS o2
    WHERE o2.customer_id = o1.customer_id
);
```

### Lateral Derived Tables
- In standard ANSI SQL, correlated subqueries are restricted to the `SELECT`, `WHERE`, and `HAVING` clauses.
- They are strictly forbidden in the `FROM` clause, unless you the `LATERAL` keyword is added.
- Adding the `LATERAL` keyword permits correlated inline views, ideal for Top-N per group queries.

```sql
-- Fetch each customer alongside their 2 most recent orders
SELECT 
    c.customer_id,
    c.first_name,
    recent_orders.order_id,
    recent_orders.order_date,
    recent_orders.total_amount
FROM customers AS c
CROSS JOIN LATERAL (
    SELECT o.order_id, o.order_date, o.total_amount
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
    ORDER BY o.order_date DESC
    FETCH FIRST 2 ROWS ONLY
) AS recent_orders;
```

### Semi-Joins & Anti-Joins
- `EXISTS` tests whether a correlated subquery produces at least one row, returning `TRUE` or `FALSE` immediately upon finding the first match (short-circuit evaluation).

```sql
-- 1. Semi-join: Products that have been ordered at least once
SELECT p.product_id, p.product_name, p.unit_price
FROM products AS p
WHERE EXISTS (
    SELECT 1 
    FROM order_items AS oi 
    WHERE oi.product_id = p.product_id
);

-- 2. Anti-join: Products with zero orders in the last 90 days (ANSI INTERVAL syntax)
SELECT p.product_id, p.product_name, p.unit_price
FROM products AS p
WHERE NOT EXISTS (
    SELECT 1 
    FROM orders AS o
    INNER JOIN order_items AS oi 
        ON o.order_id = oi.order_id
    WHERE oi.product_id = p.product_id
      AND o.order_date >= CURRENT_DATE - INTERVAL '90' DAY
);
```