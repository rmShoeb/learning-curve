# Conditional Logic

## `CASE`
- The `CASE` expression goes through conditions and returns a value when the first condition is met.
- It allows us to perform conditional logic directly within our `SELECT` statement.
- So, once a condition is true, it will stop reading and return the result.
- If no conditions are true, it returns the value in the `ELSE` clause.
- If there is no `ELSE` part and no conditions are true, it returns `NULL`.
- **Data Type Rule:**
    - All `THEN` and `ELSE` branches inside a single `CASE` expression must return compatible data types.
    - They cannot return a `VARCHAR` in one branch and an `INTEGER` in another without explicit `CAST`.

### Simple `CASE` expression
- Compares an expression to a set of simple expressions to determine the result.
- It is like a `switch-case` statement in programming languages.
- **Simple `CASE NULL` Trap:**
    - Never write `CASE manager_id WHEN NULL THEN 'Top Level'`.
    - Because Simple `CASE` uses equality (`manager_id = NULL`), which always evaluates to `UNKNOWN`, `WHEN NULL` never matches.
    - Always use a Searched `CASE` with `IS NULL` to check for `NULL`.

```sql
SELECT
    first_name,
    last_name,
    department,
    CASE department
        WHEN 'IT' THEN 'Information Technology'
        WHEN 'Sales' THEN 'Sales and Marketing'
        WHEN 'HR' THEN 'Human Resources'
        ELSE 'Other'
    END AS FullDepartmentName
FROM employees;
```

### Searched `CASE` expression
- Evaluates a set of Boolean expressions to determine the result.
- It is like an `if-then-else` statement.

```sql
SELECT 
    first_name,
    last_name,
    salary,
    CASE 
        WHEN manager_id IS NULL THEN 'Executive Leadership'
        WHEN salary >= 120000.00 THEN 'Senior Band'
        WHEN salary >= 75000.00  THEN 'Mid-Level Band'
        ELSE 'Associate Band'
    END AS compensation_band
FROM employees;
```

### `DECODE`
- This is Oracle's legacy function that achieves the same result as a simple `CASE`.

```sql
SELECT
    first_name,
    last_name,
    department,
    DECODE(department
        'IT' THEN 'Information Technology'
        'Sales' THEN 'Sales and Marketing'
        'HR' THEN 'Human Resources'
        'Other' -- This is the final "else" value
    ) AS FullDepartmentName
FROM employees;
```

### Where `CASE` Can Be Used
- Because `CASE` is a valid scalar expression, it works across nearly every SQL clause.
- Pairing `CASE` inside `SUM()` or `COUNT()` computes multiple filtered metrics in a single pass over a table without extra joins or subqueries.

    ```sql
    -- Order status breakdown per customer in a single scan
    SELECT 
        customer_id,
        COUNT(*) AS total_orders,
        COUNT(CASE WHEN status = 'COMPLETED' THEN 1 END) AS completed_orders,
        COUNT(CASE WHEN status = 'CANCELLED' THEN 1 END) AS cancelled_orders,
        SUM(CASE WHEN status = 'COMPLETED' THEN total_amount ELSE 0.00 END) AS completed_revenue
    FROM orders
    GROUP BY customer_id;
    ```

- Custom Sorting in `ORDER BY`

    ```sql
    -- Prioritize active orders first (PENDING -> PROCESSING -> SHIPPED), then sort by date
    SELECT order_id, customer_id, status, order_date, total_amount
    FROM orders
    ORDER BY 
        CASE status
            WHEN 'PENDING'    THEN 1
            WHEN 'PROCESSING' THEN 2
            WHEN 'SHIPPED'    THEN 3
            WHEN 'COMPLETED'  THEN 4
            ELSE 5
        END ASC,
        order_date DESC;
    ```

- Conditional `UPDATE` Statements
    
    ```sql
    -- Apply tiered price adjustments atomically in one UPDATE
    UPDATE products
    SET unit_price = CASE 
        WHEN category_id = 1 THEN unit_price * 1.05 -- +5% on Category 1
        WHEN category_id = 2 THEN unit_price * 0.90 -- -10% discount on Category 2
        ELSE unit_price
    END
    WHERE category_id IN (1, 2);
    ```

### `CASE` Expressions vs. Procedural `IF` / `ELSE`

| Feature | `CASE` Expression | Procedural `IF ... THEN ... ELSE` |
|---|---|---|
| Classification | Scalar SQL Expression (returns a value) | Control-flow Statement (executes blocks) |
| Where Allowed | Inside queries (`SELECT`, `WHERE`, `GROUP BY`, `ORDER BY`, `SET`) | Only inside Stored Procedures, Functions, or Triggers |
| Standards | Core ANSI SQL (SQL-92+) | ANSI/ISO SQL/PSM (Persistent Stored Modules) |

## `COALESCE`
- An ANSI-SQL standard function.
- Under the hood, `COALESCE(a, b)` is ANSI shorthand for `CASE WHEN a IS NOT NULL THEN a ELSE b END`.
- It returns the first non-null argument.
- If all the parameters are `NULL`, then returns `NULL`.
- Useful for handling `NULL` values and substituting them with a default value.
- Instead of replacing `NULL` values at the application level, it handles them upon data retrieval.
- SQL Server has more specific `ISNULL()` and Oracle has `NVL()`, but accept only two arguments and follow vendor-specific type coercion rules.
- It is almost always better to use `COALESCE` instead of `ISNULL` or `NVL`, because it is the standard and is more flexible.

```sql
-- Display fallback label when manager_id is NULL
SELECT 
    first_name,
    last_name,
    COALESCE(CAST(manager_id AS VARCHAR(20)), 'No Manager (CEO)') AS manager_display
FROM employees;
```

## `NULLIF`
- Compares two expressions.
- If the expressions are equal, it returns `NULL`, otherwise, it returns the first expression.
- It's essentially the opposite of `COALESCE`.
- While `COALESCE` replaces `NULL` with a value, `NULLIF` converts a value into `NULL`.
- Under the hood, `NULLIF(a, b)` is ANSI shorthand for `CASE WHEN a = b THEN NULL ELSE a END`.
- **Use cases**
    - Preventing Division-by-Zero Errors
    - Converting Placeholders to `NULL`

```sql
-- 1. Preventing Division-by-Zero errors cleanly
SELECT 
    product_name,
    unit_price,
    cost_price,
    ROUND(((unit_price - cost_price) / NULLIF(unit_price, 0.00)) * 100, 2) AS gross_margin_pct
FROM products;

-- 2. Normalizing dirty empty strings ('') into true SQL NULLs before COALESCE
SELECT 
    customer_id,
    COALESCE(NULLIF(TRIM(email), ''), 'missing@example.com') AS normalized_email
FROM customers;
```

## `GREATEST` and `LEAST`
- Returns the largest/smallest value across a horizontal list of expressions within a single row.
- `MAX()` and `MIN()` aggregate vertically across rows.
- While supported by PostgreSQL, MySQL, Oracle, and SQL Server 2022+, they are widely adopted SQL extensions rather than core ANSI-92 keywords.
- In most engines (PostgreSQL, MySQL, Oracle), `GREATEST` and `LEAST` return `NULL` if any argument is `NULL`.
- Though PostgreSQL ignores `NULL` unless all arguments are `NULL`.
- In pure ANSI SQL, we can always write an explicit `CASE WHEN a >= b THEN a ELSE b END` for guaranteed cross-engine determinism.

```sql
-- Enforce a price floor ($10.00) and ceiling ($500.00) dynamically in a projection
SELECT 
    product_name,
    unit_price AS raw_price,
    GREATEST(unit_price, 10.00) AS floored_price,
    LEAST(GREATEST(unit_price, 10.00), 500.00) AS clamped_price
FROM products;
```

## Resources
- [SQL CASE Expression](https://www.w3schools.com/sql/sql_case.asp)
- [CASE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/case-transact-sql?view=sql-server-ver17)
- [CASE Statement](https://docs.oracle.com/cd/B13789_01/appdev.101/b10807/13_elems004.htm)
- [SQL | Conditional Expressions](https://www.geeksforgeeks.org/sql/sql-conditional-expressions/)
- [Conditional Statements, Logic, and Expression in SQL: Understanding the Differences](https://medium.com/@ejirogabriell2019/conditional-statements-logic-and-expression-in-sql-understanding-the-differences-451ec183c81a)
- [How to Execute an IF…THEN Logic in an SQL SELECT Statement](https://www.baeldung.com/sql/select-conditional-logic)
- [Mastering Conditional Logic with IF and CASE Statements in SQL](https://codesignal.com/learn/courses/advanced-query-techniques-and-conditional-logic-in-sql/lessons/mastering-conditional-logic-with-if-and-case-statements-in-sql)
- [NULLIF (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/nullif-transact-sql?view=sql-server-ver17)
- [SQL Server NULLIF() Function](https://www.w3schools.com/sql/func_sqlserver_nullif.asp)
- [NULLIF() Function in SQL Server](https://www.geeksforgeeks.org/sql/nullif-function-in-sql-server/)
- [NULLIF](https://docs.oracle.com/en/database/oracle/oracle-database/26/sqlrf/NULLIF.html)