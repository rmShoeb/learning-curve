# Joins
- A `JOIN` clause in SQL is used to combine rows from two or more tables based on a related column between them.
- When each table is normalized, they hold specific information.
- `JOIN` is the action that combines these specific information and brings out the complete picture.
- It is a good practice to include the table name when specifying columns in the SQL statement.

## Why Do We Need Joins?
- To retrieve related data stored across multiple normalized tables.
- To build an efficient and reliable database, we intentionally split data into multiple tables to avoid redundancy (Normalization).
- A `JOIN` is the tool we use to temporarily bring that separated data back together.

## Types of Joins

![Types of Join](https://blog.masterdaweb.com/wp-content/uploads/2015/08/inner-join-left-join-outer-join.png)

### Sample Reference Data

Consider a small subset of our `regions` and `customers` tables to trace how each join behaves:

**`regions`**

| region_id | region_name |
| :--- | :--- |
| `1` | North America |
| `2` | Europe |
| `3` | Asia-Pacific |
| `4` | South America |

**`customers`**

| customer_id | first_name | last_name | region_id |
| :--- | :--- | :--- | :--- |
| `101` | Alice | Vance | `1` |
| `102` | Bob | Miller | `2` |
| `103` | Charlie | Chen | `1` |
| `104` | Diana | Prince | `NULL` |

### `JOIN` or `INNER JOIN`
- Returns records that have matching values in both tables (The intersection of the Venn diagram).
- It's the most common type of join and only includes rows where the join condition is met.
- `INNER` is the default join type for `JOIN`, so when we write `JOIN`, the parser actually writes `INNER JOIN`.

![Inner Join](https://media.geeksforgeeks.org/wp-content/uploads/20250826161511955919/inner_join.webp)

```sql
SELECT 
    c.customer_id,
    c.first_name,
    r.region_name
FROM customers AS c
INNER JOIN regions AS r 
    ON c.region_id = r.region_id;
```

**Result:**

| customer_id | first_name | region_name |
|---|---|---|
| 101 | Alice | North America |
| 102 | Bob | Europe |
| 103 | Charlie | North America |

### `LEFT JOIN` or `LEFT OUTER JOIN`
- Returns all records from the left table, and the matched records from the right table.
- If there is no match, the columns from the right table will contain `NULL`.
- Placing a filter on the right table inside the `WHERE` clause instead of the `ON` clause silently turns a `LEFT JOIN` into an `INNER JOIN`, because `WHERE` runs after the join and discards `NULL`-padded rows.

![Left Join](https://media.geeksforgeeks.org/wp-content/uploads/20230905093829/SQLW-300.jpg)

```sql
SELECT 
    c.customer_id,
    c.first_name,
    r.region_name
FROM customers AS c
LEFT OUTER JOIN regions AS r 
    ON c.region_id = r.region_id;
```

**Result:**

| customer_id | first_name | region_name |
|---|---|---|
| 101 | Alice | North America |
| 102 | Bob | Europe |
| 103 | Charlie | North America |
| 104 | Diana | NULL |


#### Anti-Join Pattern
- Filtering for `NULL` on the right table's primary key isolates rows in the left table that have zero matches in the right table.

```sql
-- Find customers who have never placed an order
SELECT 
    c.customer_id,
    c.first_name,
    c.last_name
FROM customers AS c
LEFT JOIN orders AS o 
    ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

### `RIGHT JOIN` or `RIGHT OUTER JOIN`
- A `RIGHT JOIN` is the mirror image of a `LEFT JOIN`.
- Returns all records from the right table, and the matched records from the left table.
- The result is `NULL` from the left side if there is no match.
- Any `RIGHT JOIN` can be rewritten as a `LEFT JOIN` simply by swapping table order (`FROM regions r LEFT JOIN customers c`).
- Most teams standardize on `LEFT JOIN` so queries read naturally top-to-bottom from the primary entity.

![Right Join](https://www.w3schools.com/sql/img_rightjoin.gif)

```sql
SELECT 
    c.customer_id,
    c.first_name,
    r.region_name
FROM customers AS c
RIGHT OUTER JOIN regions AS r 
    ON c.region_id = r.region_id;
```

**Result:**

| customer_id | first_name | region_name |
|---|---|---|
| 101 | Alice | North America |
| 103 | Charlie | North America |
| 102 | Bob | Europe |
| NULL | NULL | Asia-Pacific |
| NULL | NULL | South America |

### `FULL OUTER JOIN` (or `FULL JOIN`)
- Returns all records when there is a match in either the left or right table.
- It combines the results of both `LEFT` and `RIGHT` joins.
- It will place `NULL`s where there is no matching data on either side.
- `FULL OUTER JOIN` and `FULL JOIN` are the same.

![Full Outer Join](https://www.w3schools.com/sql/img_full_outer_join.png)

```sql
SELECT 
    c.customer_id,
    c.first_name,
    r.region_id,
    r.region_name,
    CASE 
        WHEN r.region_id IS NULL THEN 'Unassigned Customer'
        WHEN c.customer_id IS NULL THEN 'Empty Region'
        ELSE 'Matched'
    END AS match_status
FROM customers AS c
FULL OUTER JOIN regions AS r 
    ON c.region_id = r.region_id;
```

**Result:**

| customer_id | first_name | region_id | region_name | match_status |
|---|---|---|---|---|
| 101 | Alice | 1 | North America | Matched |
| 103 | Charlie | 1 | North America | Matched |
| 102 | Bob | 2 | Europe | Matched |
| 104 | Diana | NULL | NULL | Unassigned Customer |
| NULL | NULL | 3 | Asia-Pacific | Empty Region |
| NULL | NULL | 4 | South America | Empty Region |

### `SELF JOIN`
- A regular join, but the table is joined with itself.
- Useful for hierarchical data (*e.g.*, an `Employees` table with a `ManagerID` column that refers back to `EmployeeID`), or comparing rows within the same table.

```sql
-- 1. Employee reporting hierarchy (using shared schema)
SELECT 
    e.employee_id,
    e.first_name || ' ' || e.last_name AS employee_name,
    e.department,
    m.first_name || ' ' || m.last_name AS manager_name
FROM employees AS e
LEFT JOIN employees AS m 
    ON e.manager_id = m.employee_id
ORDER BY e.department, e.last_name;

-- 2. Find employees earning more than their direct manager
SELECT 
    e.first_name AS employee,
    e.salary AS employee_salary,
    m.first_name AS manager,
    m.salary AS manager_salary,
    (e.salary - m.salary) AS salary_difference
FROM employees AS e
INNER JOIN employees AS m 
    ON e.manager_id = m.employee_id
WHERE e.salary > m.salary;
```

### `CROSS JOIN`
- Returns the Cartesian product ($A \times B$) of the two tables.
- Means every row from the first table combined with every row from the second table.
- It is rarely used, as it can generate massive result sets.
- It does not use an `ON` clause.

![Cross Join](https://cdn.discuss.boardinfinity.com/original/2X/e/e2c451df6e636c38924f1803333cc759ebca56cc.png)

```sql
-- Practical use case: Generate a complete matrix of every region x every category
-- (e.g., to build a sales coverage report showing 0 where no sales occurred)
SELECT 
    r.region_name,
    cat.category_name
FROM regions AS r
CROSS JOIN categories AS cat
ORDER BY r.region_name, cat.category_name;
```

### `JOIN...UNSING`
- When both tables share the exact same column name for the join key, ANSI SQL allows `USING (col)` instead of `ON a.col = b.col`. Unlike `ON`, `USING` collapses the duplicate join column into a single column in `SELECT *`.

```sql
SELECT customer_id, first_name, order_id, total_amount
FROM customers
INNER JOIN orders USING (customer_id);
```

## Resources
- [SQL Joins Explained](https://www.w3schools.com/sql/sql_join.asp)
- [A Visual Explanation of SQL Joins](https://blog.codinghorror.com/a-visual-explanation-of-sql-joins/)