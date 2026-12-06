# Set Operations
- Set operators are used to combine the result sets of two or more `SELECT` statements.
- For these to work, each `SELECT` query must have the same number of columns with compatible data types.
- These operations treat query results as mathematical sets and provide powerful ways to merge, compare, and filter data.

## Union Compatibility Rules
- Before the RDBMS can apply any set operator across multiple `SELECT` statements, the queries must be union-compatible.
- **Equal Column Count:** Every `SELECT` branch must return the exact same number of columns.
- **Compatible Data Types:** Corresponding columns by position (1st with 1st, 2nd with 2nd) must share compatible data domains (e.g., `INTEGER` with `BIGINT`, or `VARCHAR(50)` with `VARCHAR(100)`).
- **Output Column Naming:** The column names and aliases of the final result set are taken exclusively from the first `SELECT` statement. Aliases on subsequent `SELECT` branches are ignored.

```sql
-- Output columns will be named "contact_email" and "person_type" (from the 1st query)
SELECT email AS contact_email, 'CUSTOMER' AS person_type
FROM customers
UNION
SELECT first_name || '.' || last_name || '@company.com', 'EMPLOYEE'
FROM employees;
```

## The Operators
- Set A: Customers who placed an order in 2025 (`customer_id`: `101`, `102`, `103`)
- Set B: Customers who placed an order in 2026 (`customer_id`: `102`, `103`, `104`)

| Operator | Mathematical Equivalent | Result on Set A and B | Deduplicates? |
|---|---|---|---|
| `UNION` - Combines two result sets and removes duplicate rows. | $A \cup B$ | `{101, 102, 103, 104}` | Yes |
| `UNION ALL` - Combines two result sets and includes all rows, including duplicates. It is faster because it doesn't check for duplicates. | $A + B$ (Bag Union) | `{101, 102, 103, 102, 103, 104}` | No |
| `INTERSECT` - Returns only the rows that exist in both result sets. | $A \cap B$ | `{102, 103}` | Yes |
| `EXCEPT` (or `MINUS` in Oracle) - Returns rows from the first result set that do not exist in the second one. | $A - B$ (Asymmetric) | `{101}` (rows in A not in B) | Yes |

### Example

```sql
-- 1. UNION: All unique customers active in EITHER 2025 OR 2026
SELECT customer_id FROM orders WHERE EXTRACT(YEAR FROM order_date) = 2025
UNION
SELECT customer_id FROM orders WHERE EXTRACT(YEAR FROM order_date) = 2026;

-- 2. UNION ALL: Unified ledger combining order charges (+) and completed payments (-)
SELECT 
    order_id,
    order_date AS event_date,
    'ORDER_CHARGED' AS entry_type,
    total_amount AS amount
FROM orders
WHERE status <> 'CANCELLED'
UNION ALL
SELECT 
    order_id,
    payment_date AS event_date,
    'PAYMENT_RECEIVED' AS entry_type,
    -amount AS amount
FROM payments
WHERE status = 'COMPLETED';

-- 3. INTERSECT: Customers who ordered in BOTH 2025 AND 2026 (retained buyers)
SELECT customer_id FROM orders WHERE EXTRACT(YEAR FROM order_date) = 2025
INTERSECT
SELECT customer_id FROM orders WHERE EXTRACT(YEAR FROM order_date) = 2026;

-- 4. EXCEPT: Churned customers who ordered in 2025, but placed ZERO orders in 2026
SELECT customer_id FROM orders WHERE EXTRACT(YEAR FROM order_date) = 2025
EXCEPT
SELECT customer_id FROM orders WHERE EXTRACT(YEAR FROM order_date) = 2026;

-- 5. EXCEPT: Catalog products that have NEVER been ordered
SELECT product_id FROM products
EXCEPT
SELECT product_id FROM order_items;
```

### Multiset Variants
- ANSI SQL:2003 also defines `ALL` variants for `INTERSECT` and `EXCEPT` that preserve duplicate counts.
- `INTERSECT ALL`: If row $X$ appears $m$ times in Query 1 and $n$ times in Query 2, it appears $\min(m, n)$ times in the output.
- `EXCEPT ALL`: If row $X$ appears $m$ times in Query 1 and $n$ times in Query 2, it appears $\max(m - n, 0)$ times in the output.

## `NULL` Semantics
- Throughout SQL (`WHERE`, `JOIN`, `CHECK`), `NULL = NULL` evaluates to `UNKNOWN`.
- Set operations are a major exception.
- Inside `UNION`, `INTERSECT`, and `EXCEPT`, two `NULL` markers are treated as identical (equal).
- `UNION`: Collapses multiple `NULL` rows into a single `NULL` row.
- `INTERSECT`: If both queries contain a `NULL` in the same column position, `NULL` is returned in the intersection.
- `EXCEPT`: If the first query contains `NULL` and the second query also contains `NULL`, the `NULL` is removed from the output.

```sql
-- Returns a SINGLE NULL row (assuming multiple employees have manager_id IS NULL)
SELECT manager_id FROM employees
UNION
SELECT parent_id FROM categories;
```

## Operator Precedence & Parentheses
- In ANSI SQL, `INTERSECT` has higher precedence than `UNION` and `EXCEPT`, while `UNION` and `EXCEPT` share equal precedence and evaluate left-to-right.

```sql
-- Without parentheses, B INTERSECT C is evaluated FIRST, then UNIONed with A:
SELECT customer_id FROM orders WHERE status = 'PENDING'
UNION
SELECT customer_id FROM orders WHERE status = 'PROCESSING'
INTERSECT
SELECT customer_id FROM customers WHERE region_id = 1;

-- Explicit parentheses make intent unambiguous:
(
    SELECT customer_id FROM orders WHERE status = 'PENDING'
    UNION
    SELECT customer_id FROM orders WHERE status = 'PROCESSING'
)
INTERSECT
SELECT customer_id FROM customers WHERE region_id = 1;
```

## Sorting & Pagination
- In a compound set query, an `ORDER BY` or `FETCH` clause placed at the end applies to the entire combined result set, not just the final `SELECT`.
- Because `SELECT ... ORDER BY ... UNION ALL SELECT ...` is a syntax error in ANSI SQL (an unparenthesized `ORDER BY` cannot appear before `UNION`), wrap individual branches in parentheses or derived subqueries when each branch needs its own `ORDER BY` / `FETCH`.

```sql
SELECT product_id AS item_id, product_name AS label, unit_price AS price
FROM products
WHERE category_id = 1
UNION ALL
SELECT product_id, product_name, unit_price
FROM products
WHERE category_id = 2
ORDER BY price DESC
OFFSET 0 ROWS FETCH NEXT 10 ROWS ONLY;

-- Top 3 most expensive products from Category 1 combined with Top 3 from Category 2
(
    SELECT category_id, product_name, unit_price
    FROM products
    WHERE category_id = 1
    ORDER BY unit_price DESC
    FETCH FIRST 3 ROWS ONLY
)
UNION ALL
(
    SELECT category_id, product_name, unit_price
    FROM products
    WHERE category_id = 2
    ORDER BY unit_price DESC
    FETCH FIRST 3 ROWS ONLY
);
```

## Performance Considerations
- Use appropriate indexes for set operations.
- Always prefer `UNION ALL` over `UNION` when duplicates are impossible or acceptable.
    - `UNION` forces the RDBMS to perform an expensive sort or hash aggregate across the entire combined dataset to eliminate duplicates.
    - If the two branches are mutually exclusive (e.g., `status = 'COMPLETED'` vs. `status = 'CANCELLED'`), use `UNION ALL`.
- When comparing single-column key lists across indexed tables, `WHERE EXISTS (...)` and `WHERE NOT EXISTS (...)` often outperform `INTERSECT` and `EXCEPT` because they can use index semi-joins and return additional columns from the outer table without extra joins.