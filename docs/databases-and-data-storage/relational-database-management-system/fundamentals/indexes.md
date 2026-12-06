# Indexes & Storage Mechanics
- Indexing makes columns faster to query by creating pointers to where data is stored within a database.
- It is an auxiliary on-disk data structure maintained by the RDBMS to locate rows quickly without scanning an entire table page by page
- It functions like a book's index, allowing the database to find rows quickly without scanning the entire table.
- Instead of scanning every page (full table scan), we look up the term in the index and go directly to the correct page number (data row location).
- Indexes dramatically speed up `SELECT` queries with `WHERE` clauses but slow down `INSERT`, `UPDATE`, and `DELETE` operations.
- Primary keys are automatically indexed, and columns frequently used in searches or joins are good candidates for indexing.
- It creates a data structure (like a B-Tree) that holds the indexed column values and a pointer to the corresponding row.
- Because indexes govern physical storage rather than logical relational theory, the ANSI SQL standard deliberately omits `CREATE INDEX` syntax.
- However, `CREATE [UNIQUE] INDEX` and `DROP INDEX` follow a near-universal syntax across RDBMS implementations.

## How it Works

### Without an Index
- A user enters a massive library containing tens of thousands of books.
- All the books are shelved in the random order they were acquired over many years.
- The user wants to find the book "A Brief History of Time."
- Because there is no organizing system, they have only one method to find it.
- Start at the first shelf, pick up the first book, check its title, and continue this process one by one down every aisle.
- If the book is located near the end of the library, the search could take hours, forcing them to physically scan every single book.
- This is like a database performing a "full table scan" on a table with no index. It must read every row to locate the specific data requested.

![without index](https://wac-cdn.atlassian.com/dam/jcr:9aae23a8-963b-4874-ace5-59da8fdd9dd8/BasicSearchGif.gif?cdnVersion=2965)

### With an Index
- Consider the same user entering a library with a well-maintained card catalog at the entrance.
- The cards in this catalog are sorted alphabetically by book title, and each card lists the book's precise location (e.g., "Aisle 7, Shelf 3").
- To find "A Brief History of Time," the user walks to the card catalog, goes directly to the 'B' drawer, and quickly finds the corresponding card.
- After noting the location, they walk straight to the correct aisle and shelf and retrieve the book in just a few minutes.
- The card catalog serves as the index. It is a separate, efficiently sorted data structure that points directly to the main data's location.
- A database uses an index in the same way, allowing it to locate the required rows almost instantly and avoid a time-consuming full scan.

![with index](https://wac-cdn.atlassian.com/dam/jcr:a4f8958d-e2e8-450d-a79a-ce0ea657d909/BinarySearchGif.gif?cdnVersion=2965)

## Index Key Mechanics & Storage Constraints
- Understanding how index keys are physically serialized onto fixed-size disk pages prevents subtle schema limits and page-split penalties.

### Indexes Are Byte-Based, Not Character-Based
- An index entry stores raw byte representations, not character counts.
- Total key byte length is determined by:
    1. **Column Length Allocation:** e.g., `VARCHAR(255)` vs. `VARCHAR(50)`.
    2. **Character Encoding Overhead:**
        - Multi-byte encodings like `UTF-8` (`utf8mb4`) reserve up to 4 bytes per character.
        - A `VARCHAR(255)` column requires up to $255 \times 4 = 1,020$ bytes in index key budget, even if most stored strings are short.
    3. **Composite Key Summation:**
        - A multi-column index sums the byte widths of all included columns plus internal null-bitmaps and row-pointer overhead.

### Page Payload Thresholds & Off-Page Storage
- Database storage pages have strict maximum byte limits per index entry.
- Commonly ~767 bytes to ~3,072 bytes depending on page size and engine.
- When long `VARCHAR` or `CLOB` values exceed page payload thresholds, storage engines move oversized column payloads to separate overflow (off-page) pages, leaving only a short prefix + pointer on the primary data page.
- Attempting to index an unbounded text column directly fails or exceeds key-length limits.

### Index Prefixing
- To index long string columns without blowing past byte-length limits or bloating B+Tree node fan-out, engines allow prefix indexing (indexing only the leading $N$ characters/bytes of a column).

```sql
-- Indexes only the first 50 characters of product_name to save index space
CREATE INDEX idx_products_name_prefix 
ON products (product_name(50));
```

## The Trade-off

### Pros
- Dramatically speeds up `SELECT` queriese, specially those with `WHERE` clauses and `JOIN` operations. This is the primary reason for using indexes.
- Enforces Uniqueness: Unique indexes guarantee data integrity by preventing duplicate values.

### Cons
- Slows down data modification (`INSERT`, `UPDATE`, `DELETE`) because the index must also be updated.
- More indexes mean more work. The database engine has to maintain the indexes, which adds a small amount of overhead to its operations.
- Takes up disk space. An index is a data structure that is stored on the disk, just like the table itself. The more indexes there are, and the larger the table, the more disk space it will consume.

### When to
- **Create an Index:**
    - Primary Keys: The database usually does this by default.
    - Foreign Keys: Columns used to join tables are excellent candidates for indexes. It makes `JOIN` operations much faster.
    - Frequently Searched Columns: Any column that often appears in a `WHERE` clause (*e.g.*, `WHERE country_name = 'Canada'`).
    - Columns Used in `ORDER BY`: Indexing a column can speed up sorting operations significantly.
- **Avoid or Be Cautious About Indexing:**
    - Tables with Frequent, Large Batch Updates: If we are constantly inserting or updating huge numbers of rows, the overhead of updating the indexes can be very costly.
    - Small Tables: If a table only has a few hundred rows, it's often faster for the database to just do a full table scan than to bother looking up the index. The "book" is so short, it's faster to just flip through it.
    - Columns with Low Cardinality (Few Unique Values): There's little benefit to indexing a Gender column that only contains 'Male', 'Female'. The index won't be very selective.

## Structural Index Types

### Clustered Index
- It determines the physical order of the data in the table.
- The rows on the disk are actually sorted and stored in the same order as the clustered index.
- In some database systems, the leaf node of the clustered index corresponds to the actual data, not a pointer to data that is found elsewhere.
- A table can have only one, and the primary key is often the clustered index.
- When we create a `PRIMARY KEY`, most database systems (like SQL Server) automatically create a clustered index on that column.
- A dictionary is a perfect example. The words are physically sorted alphabetically from A to Z. The clustered index is the data organization.
- Monotonically increasing keys (`1, 2, 3...`) append cleanly to the rightmost leaf page. Random keys (like random `UUIDv4`) force inserts into the middle of full pages, triggering expensive page splits and physical fragmentation.

![clsutered-index-example](https://media.geeksforgeeks.org/wp-content/uploads/20200410115906/Clustered_Index.jpg)

### Non-Clustered Index
- The index is a separate structure that lives apart from the data.
- It contains the index key values, and each key value has a pointer to the data row.
- The data itself remains in its original, unsorted order (often called a "heap") or is sorted by the clustered index.
- A table can have many non-clustered indexes.
- **For example, the textbook index:** The index at the back of a textbook. The book's chapters are in their own order. The index is a separate list at the end that contains keywords and pointers (page numbers) to the data's location.

![non-clsutered-index-example](https://miro.medium.com/v2/resize:fit:1400/1*9-ZWe4LhE4wXeGMLFLOUxg.jpeg)

### Unique Index
- Unique indexes help maintain data integrity by ensuring that no rows of data in a table have identical key values.
- When a unique index is defined for a table, uniqueness is enforced whenever keys are added or changed within the index.
- When we create a unique index for an existing table with data, values in the columns or expressions that comprise the index key are checked for uniqueness.
- If the table contains rows with duplicate key values, the index creation process fails.
- Non-unique indexes are used solely to improve query performance by maintaining a sorted order of data values that are used frequently.
- There exists no significant difference between a primary key or unique key constraint and a unique index.

## Creating & Managing Indexes

```sql
-- 1. Single-column non-clustered index (speeds up customer lookups by email)
CREATE INDEX idx_customers_email 
ON customers (email);

-- 2. Foreign key index (prevents parent lock contention & speeds up JOINs)
CREATE INDEX idx_orders_customer_id 
ON orders (customer_id);

-- 3. Composite (multi-column) index
CREATE INDEX idx_orders_customer_date 
ON orders (customer_id, order_date);

-- 4. Unique index
CREATE UNIQUE INDEX idx_regions_name 
ON regions (region_name);

-- 5. Partial / Filtered index (indexes only the active subset of rows)
CREATE INDEX idx_orders_open_status 
ON orders (order_date, customer_id)
WHERE status IN ('PENDING', 'PROCESSING');

-- 6. Expression / Function-based index (supports case-insensitive searches)
CREATE INDEX idx_customers_lower_email 
ON customers (LOWER(email));

-- 7. Explicit sort direction (supports ORDER BY order_date DESC)
CREATE INDEX idx_orders_date_desc 
ON orders (order_date DESC);

-- 8. Dropping an index
DROP INDEX idx_customers_email;
```

## Index Design Strategies
- Designing efficient indexes is key to achieving good database and application performance.
- A lack of indexes, over-indexing, or poorly designed indexes are top sources of database performance problems.

### Design Principles
1. Index foreign keys for join performance
2. Index frequently filtered columns
3. Consider query patterns for composite indexes
4. Use covering indexes for frequently accessed columns

### Composite Index
- An index that includes more than one column, and can store data on up to 32 columns.
- It's very useful for queries that filter on multiple columns in the `WHERE` clause.
- Standard indexes on a column can lead to substantial decreases in query execution times.
- However, Multi-column indexes can achieve even greater decreases in query time due to its ability to move through the data quicker.
- Column order inside a composite index `CREATE INDEX idx ON orders (customer_id, status, order_date)` is critical.
- Because a B+Tree sorts entries lexicographically, first by `customer_id`, then by `status`, then by `order_date`, the index can only be navigated efficiently starting from the leftmost leading column.

### The ESR Column Ordering Guideline (Equality $\rightarrow$ Sort $\rightarrow$ Range)
- When designing a composite index for a query that filters and sorts simultaneously:
    - **Equality (`=`) columns first:** Narrow the search space down to a single exact branch immediately.
    - **Sort (`ORDER BY`) columns second:** Because rows within an equality match are already sorted by the second column, the RDBMS avoids an expensive in-memory or disk sort (filesort).
    - **Range (`>`, `<`, `BETWEEN`, `IN`) columns last:** Once a range condition is evaluated, subsequent columns to its right are no longer globally sorted within that slice.

### Covering Indexes
- Normally, if an index doesn't have all the data a query needs, the database uses the index to find the row, then jumps back to the main table (a "Key Lookup") to fetch the rest of the data. This jump is expensive.
- If every column referenced in a query (`SELECT`, `WHERE`, `JOIN`, `ORDER BY`) exists inside the non-clustered index itself, the RDBMS satisfies the entire query directly from the index leaf pages without ever touching the base table, called a Covering Index (or Index-Only Scan).
- ANSI/Modern `INCLUDE` clause keeps non-key payload columns at the leaf level only, without bloating internal branch nodes or sort keys.
- However, Oracle does not support this, and all the corresponding columnns need to be included in the index.

```sql
-- Standard composite covering index
CREATE INDEX idx_orders_covering 
ON orders (customer_id, order_date, total_amount);

-- Covering index with INCLUDE
CREATE INDEX idx_orders_customer_include 
ON orders (customer_id) 
INCLUDE (order_date, total_amount);
```

### Filtered Indexes
- Sometimes we may have thousands of rows, but most of the time, we may query 5% or 10% of the data.
- A filtered index has a `WHERE` clause.
- It is smaller, faster to update, and faster to query.

```sql
-- SQL Server
CREATE NONCLUSTERED INDEX IX_IndepYear_Nulls
ON country (country_name)
WHERE indep_year IS NULL; -- Only indexes the NULL rows (like UK)

-- Oracle (Function-based approach for similar effect)
CREATE INDEX IX_IndepYear_Nulls
ON country (CASE WHEN indep_year IS NULL THEN country_name END);
```

### Selectivity
- The strategy is to choose columns with high uniqueness.
- **High Selectivity (Good):** SSN, Email, ID. This type of columns can be indexed as each index would return 1 row.
- **Low Selectivity (Bad):** Gender, IsActive. This type of columns should not be indexed as each index would return 50% of the table.
- If an index returns 20% or more of the table, the database engine will often ignore the index entirely and just scan the whole table because it's faster than jumping back and forth.

### Index Performance Scenarios

```sql
-- Good index usage: Leading column in WHERE clause
CREATE INDEX idx_composite ON orders (customer_id, order_date, status);

-- Efficient: Uses index
SELECT * FROM orders WHERE customer_id = 123;
SELECT * FROM orders WHERE customer_id = 123 AND order_date = '2023-01-01';

-- Less efficient: Doesn't use index optimally
SELECT * FROM orders WHERE order_date = '2023-01-01';  -- Skips leading column
SELECT * FROM orders WHERE status = 'SHIPPED';  -- Uses only last column

-- Index for sorting
CREATE INDEX idx_customers_name ON customers (customer_name);
SELECT * FROM customers ORDER BY customer_name;  -- Uses index for sorting
```

### Common Indexing Mistakes
- Too many indexes on small tables.
- Wrong column order in composite indexes.
- Put equality conditions first.
- Indexing low-selectivity columns. It is better to combine with high-selectivity columns.
- Not including columns for covering index.

### Selectivity & When to Index

| Metric / Scenario | Guidance |
|---|---|
| High Selectivity (`email`, `order_id`, `customer_id`) | Excellent index candidates. Each key isolates a tiny fraction of rows (< 1–5%). |
| Low Selectivity (`is_active` boolean, `status` with 3 values) | Poor standalone index candidates. If a query matches > 15–20% of rows, a sequential Full Table Scan is faster than thousands of random index-to-table page lookups. Combine low-selectivity columns inside composite or partial indexes instead. |
| Write-Heavy Tables (`audit_logs`) | Minimize indexes. Every `INSERT`, `UPDATE`, and `DELETE` must update every index on that table, increasing write amplification and WAL volume. |
| Tiny Lookup Tables (`regions` with 10 rows) | Avoid extra indexes. The entire table fits on a single 8 KB page. A table scan reads it in one I/O operation. |

## Maintenance
- SQL indexes are one of the greatest resources when it comes to performance gain. However, they degrade over time.
- It is easy to optimize a single query, but in the real world, we got thousands of different queries hitting our databases.
- It is close to impossible to analyze and optimize each of those individually.

### Fragmentation
- We want to store data contiguous (in sequence) so that it is less work for system to find it.
- If the data is stored non-contiguously, that is Fragmentation, and the system has to jump around to get the data it is looking for.
- Internal
    - This type of fragmentation happens when new data comes in and there is no space for it. 
    - System has to create a new index page, and move some data from the old index page.
    - Now both index page has some empty space.
- External
    - This occurs when the physical order of index pages on disk no longer matches their logical key order.
    - While the database still tracks the correct sequence using forward and backward pointers, the 8 KB data pages are scattered across the file instead of sitting contiguously.
- The ANSI/ISO SQL standard is built strictly around the logical relational model, and does not even include the word `INDEX` in its specification.
- Each database solves page fragmentation and bloat using its own proprietary commands.

This is what 0% fragmentation looks like:

![no-fragmentation](https://www.sqlshack.com/wp-content/uploads/2019/01/table1.png)

This is what data with fragmentation looks like:

![fragmentation](https://www.sqlshack.com/wp-content/uploads/2019/01/table2.png)

When new data is inserted, it looks like this:

![](https://www.sqlshack.com/wp-content/uploads/2019/01/table3.png)

## Resources
- [B-tree](https://www.programiz.com/dsa/b-tree)
- [Indexing](https://www.atlassian.com/data/sql/how-indexing-works)
- [Indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/indexes?view=sql-server-ver17)
- [Clustered and non-clustered indexes](https://www.ibm.com/docs/en/ias?topic=indexes-clustered-non-clustered)
- [Unique and non-unique indexes](https://www.ibm.com/docs/en/ias?topic=indexes-unique-non-unique)
- [Differences between primary key or unique key constraints and unique indexes](https://www.ibm.com/docs/en/ias?topic=indexes-unique-non-unique#d22242e85)
- [Managing Index-Organized Tables](https://docs.oracle.com/html/E25494_01/tables012.htm)
- [Multicolumn Indexes](https://www.atlassian.com/data/sql/multicolumn-indexes)
- [Index architecture and design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide?view=sql-server-ver17)
- [Database Indexing Strategies](https://blog.bytebytego.com/p/database-indexing-strategies)
- [Indexing Strategies](https://www.alooba.com/skills/concepts/database-and-storage-systems/database-management/indexing-strategies/)
- [System design concepts: Practical Indexing Strategies for Real-World Systems](https://scalabrix.medium.com/system-design-concepts-practical-indexing-strategies-for-real-world-systems-40b9ae5cd7fb)
- [You're designing a database indexing strategy. What's the most important thing to consider?](https://www.linkedin.com/advice/0/youre-designing-database-indexing-strategy-gjzwf)