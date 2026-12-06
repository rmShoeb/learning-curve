# View

## What is a View?
- In SQL, a view is a virtual table based on the result-set of an SQL statement.
- It contains rows and columns, just like a real table.
- The fields in a view are fields from one or more real tables in the database.
- It does not store any data itself but a saved `SELECT` statement that looks like a table.
- It is like a saved "bookmark" or "filter" for the data. When we access it, the database runs the saved query to get the results.
- The goal is to simplify complex queries, provide a layer of security, and simplified access to complex data relationships without storing duplicate data.
- A view always shows up-to-date data. The database engine recreates the view, every time a user queries it.

### Primary Use Cases

#### Simplifying Complexity
- Hide complex joins and calculations.
- It acts as a filter on the underlying tables referenced in the view. 
- Instead of writing a 100-line query, we can just use `SELECT * FROM MyComplexView`.

#### Enhancing Security
- Grant users access to a view that only shows specific columns or rows, rather than giving access to the underlying tables.
- For example, show employee names but hide their salaries.

#### Providing Logical Data Independence
- The view can remain consistent even if we refactor the underlying tables.
- It shields users from changes to the underlying tables.
- For example, if we rename `country.country_name` to `country.name`, we can update the view's query. The end-users' applications can still `SELECT` from the view and won't break.

## Best Practices

1. **Use Views for Data Abstraction**: Hide complex joins and business logic
2. **Security Layer**: Implement row and column-level security through views
3. **Performance Considerations**: Consider materialized views for expensive queries
4. **Naming Conventions**: Use clear, descriptive names (e.g., `vw_customer_summary`)
5. **Documentation**: Document view purpose and dependencies
6. **Index Supporting Tables**: Ensure underlying tables have appropriate indexes
7. **Avoid Nested Views**: Limit view-on-view dependencies for performance

## Manage Views

### Create View

```sql
-- 1. Row- and column-filtered view (hides sensitive salary data)
CREATE VIEW vw_employee_directory AS
SELECT 
    employee_id,
    first_name,
    last_name,
    job_title,
    department,
    manager_id
FROM employees;

-- 2. Abstraction view encapsulating multi-table joins and aggregations
CREATE VIEW vw_customer_order_summary AS
SELECT 
    c.customer_id,
    c.first_name || ' ' || c.last_name AS customer_name,
    r.region_name,
    COUNT(o.order_id) AS total_orders,
    COALESCE(SUM(o.total_amount), 0.00) AS lifetime_spend
FROM customers AS c
INNER JOIN regions AS r 
    ON c.region_id = r.region_id
LEFT JOIN orders AS o 
    ON c.customer_id = o.customer_id 
   AND o.status = 'COMPLETED'
WHERE c.is_active = TRUE
GROUP BY c.customer_id, c.first_name, c.last_name, r.region_name;
```

### Query a View

```sql
SELECT customer_name, region_name, lifetime_spend
FROM vw_customer_order_summary
WHERE lifetime_spend > 1000.00
ORDER BY lifetime_spend DESC;
```

### Inspecting Views

```sql
-- Portable ANSI catalog query to list views and their SQL definitions
SELECT 
    table_schema AS view_schema,
    table_name AS view_name,
    is_updatable,
    view_definition
FROM information_schema.views
WHERE table_name LIKE 'vw_%'
ORDER BY table_schema, table_name;
```

### Delete View

```sql
-- Fails safely if other views or objects depend on this view (default)
DROP VIEW vw_employee_directory RESTRICT;

-- Drops the view AND any dependent views built on top of it
DROP VIEW vw_employee_directory CASCADE;
```

### Alter View
- Core ANSI SQL uses `DROP VIEW` followed by `CREATE VIEW` to modify a view definition.
- Many modern engines also support `CREATE OR REPLACE VIEW` as a convenience extension.

## Updatable Views
- In ANSI SQL, a view is updatable (`INSERT`, `UPDATE`, `DELETE` pass through directly to the base table) if every row and column in the view maps deterministically back to a single row and column in one base table.
- A view is inherently updatable when its defining query:
    - References exactly one base table (or updatable view) in `FROM`, no `JOIN`, `UNION`, `INTERSECT`, or `EXCEPT`.
    - Contains no `GROUP BY`, `HAVING`, `DISTINCT`, or aggregate functions.
    - Projects actual base table columns directly (not computed expressions like `unit_price * 1.10`) and includes all `NOT NULL` columns without defaults if supporting `INSERT`.
    - It cannot directly contain the keyword `DISTINCT`, because database does not know what to do with the copies.
    - It cannot contain a `WHERE` clause that contains a subquery.
    - The column list does not include a `SYSKEY` from the underlying base table.

```sql
CREATE VIEW vw_active_customers AS
SELECT 
    customer_id,
    first_name,
    last_name,
    email,
    region_id,
    is_active
FROM customers
WHERE is_active = TRUE;

-- Valid pass-through UPDATE: modifies the underlying customers table directly
UPDATE vw_active_customers
SET email = 'updated.email@example.com'
WHERE customer_id = 101;
```

### Preventing Vanishing Rows
- Without `WITH CHECK OPTION`, updating a row through `vw_active_customers` to set `is_active = FALSE` succeeds, causing the row to immediately vanish from the view itself.
- Adding `WITH CHECK OPTION` forces the RDBMS to reject any `INSERT` or `UPDATE` through the view that violates the view's own `WHERE` predicate.

```sql
CREATE VIEW vw_active_customers_checked AS
SELECT 
    customer_id,
    first_name,
    last_name,
    email,
    region_id,
    is_active
FROM customers
WHERE is_active = TRUE
WITH CHECK OPTION;

-- REJECTED: Fails because is_active = FALSE violates the view's WHERE clause
UPDATE vw_active_customers_checked
SET is_active = FALSE
WHERE customer_id = 101;
```

## Materialized Views
- A view that does physically store its results.
- It is a duplicate data table created by combining data from multiple existing tables for faster data retrieval.
- It automatically gets updated as data changes in the underlying tables.
- Can be refreshed immediately, on-demand, or periodically.
- It improves the performance of complex queries (typically queries with joins and aggregations) while offering simple maintenance operations.
- Requires additional space and incurs overhead for maintaining data consistency.
- Materialized views are an architectural feature rather than a core ANSI SQL keyword, though the syntax `CREATE MATERIALIZED VIEW ...` and `REFRESH MATERIALIZED VIEW ...` is widely adopted across major RDBMS engines.

```sql
-- Common cross-engine pattern for pre-computing expensive regional sales aggregations
CREATE MATERIALIZED VIEW mv_regional_sales AS
SELECT 
    r.region_id,
    r.region_name,
    EXTRACT(YEAR FROM o.order_date) AS sales_year,
    COUNT(o.order_id) AS order_count,
    SUM(o.total_amount) AS total_revenue
FROM regions AS r
INNER JOIN customers AS c ON r.region_id = c.region_id
INNER JOIN orders AS o ON c.customer_id = o.customer_id
WHERE o.status = 'COMPLETED'
GROUP BY r.region_id, r.region_name, EXTRACT(YEAR FROM o.order_date);

-- Recompute and synchronize stored results with base tables
REFRESH MATERIALIZED VIEW mv_regional_sales;
```

### Pros
- *Massive Performance Gain for Reads:*
    - A `SELECT` from a materialized view is just reading from a pre-computed, stored table.
    - A 5-minute, 10-table `JOIN` query can become a 1-second `SELECT`.
- *Ideal for Reporting & Analytics:*
    - Perfect for Business Intelligence dashboards or summary reports.
    - The complex calculations (`SUM`, `COUNT`, `AVG`) are already done.
- *Reduces Load on Base Tables:*
    - Instead of 1,000 users all running the same complex `JOIN` query on the live production tables, they all query the (often separate) materialized view.
- **Data storage simplicity:**
    - Materialized views allows to consolidate complex query logic in one table.
    - This makes data transformations and code maintenance easier for developers.
- **Improved access control:**
    - We can use a materialized view to control who has access to specific data.
    - We can filter information for users without giving them access to the source tables.

### Cons
- *Data is Stale (Not Real-Time):* The data is a snapshot. It is only as fresh as its last "refresh." If a new president is added to the presidents table, the materialized view will not show it until the view is updated.
- *Requires Storage Space:* Because it stores the results, a materialized view takes up physical disk space, just like a real table.
- *Maintenance Overhead:* The data has to be updated (or "refreshed") at some point. This refresh process, which re-runs the complex query and rebuilds the stored results, can be resource-intensive.

### Standard Views vs. Materialized Views

| Characteristic | Standard View | Materialized View |
|---|---|---|
| Storage Footprint | Zero (stores SQL definition only) | Consumes disk space + optional indexes |
| Data Freshness | Always real-time | Point-in-time snapshot (stale until refreshed) |
| Read Performance | Re-runs underlying joins/aggregations on every query | Fast direct scan (can be indexed) |
| Write Overhead | None on base table writes | Requires periodic or incremental `REFRESH` |
| Best Use Case | Security filtering, schema abstraction, lightweight queries | Heavy BI dashboards, multi-table aggregations, OLAP |

### Best Practices
- **Prefix View Names Clearly:**
    - Use a consistent prefix such as `vw_` for standard views and `mv_` for materialized views so developers immediately know whether an object is a physical table or a virtual layer.
- **Avoid `SELECT *` Inside View Definitions:**
    - Always list columns explicitly.
    - If a base table adds or reorders columns later, `SELECT *` inside a stored view can break downstream consumers or produce stale column metadata.
- **Beware of Deeply Nested Views:**
    - Stacking views three or four layers deep (`view C` $\rightarrow$ `view B` $\rightarrow$ `view A`) hides unnecessary joins and prevents the query optimizer from pruning unused tables cleanly.
- **Always Add `WITH CHECK OPTION` on Filtered Updatable Views:**
    - Guarantees data changes made through a filtered security view stay within that view's permitted boundary.

## Resources
- [SQL Views](https://www.w3schools.com/sql/sql_view.asp)
- [Views](https://learn.microsoft.com/en-us/sql/relational-databases/views/views)
- [Modify data through a view](https://learn.microsoft.com/en-us/sql/relational-databases/views/modify-data-through-a-view)
- [SQL 'UPDATABLE VIEWS' Explained](https://reintech.io/blog/sql-updatable-views-explained)
- [Updatable and Non-Updatable Views](https://support.hpe.com/hpesc/public/docDisplay?docId=sd00004932en_us&page=GUID-D7147C7F-2016-0901-0293-000000000DE1.html&docLocale=en_US)
- [What is a Materialized View?](https://aws.amazon.com/what-is/materialized-view/)
- [Introduction to materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro)
- [Differences Between Views and Materialized Views in SQL](https://www.geeksforgeeks.org/dbms/differences-between-views-and-materialized-views-in-sql/)