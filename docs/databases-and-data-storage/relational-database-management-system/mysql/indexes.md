# Indexes

## Storage Architecture & Differences from ANSI SQL
- **Mandatory Clustered Primary Key:**
	- Every InnoDB table is a Clustered B+Tree index stored in 16 KB pages.
	- If a `PRIMARY KEY` is defined, InnoDB clusters the physical table rows on it.
	- If `PRIMARY KEY` is omitted, InnoDB picks the first `UNIQUE NOT NULL` index.
	- If neither exists, InnoDB generates a hidden 6-byte monotonic row ID (`DB_ROW_ID`), which can become a global mutex bottleneck under concurrent inserts.
	- *Always define an explicit `PRIMARY KEY`.*
- **Secondary Indexes Store the Primary Key (Not a Physical Pointer):**
	- Every secondary (non-clustered) index leaf node stores `(indexed_columns + primary_key_columns)`.
	- *Advantage:* Updating a row's physical location on disk never requires updating secondary indexes unless the Primary Key itself changes.
	- *Crucial Design Consequence:*
		- A wide `PRIMARY KEY` (such as a 36-character `CHAR(36)` UUID) is duplicated inside every single secondary index on that table, multiplying disk and Buffer Pool memory usage.
		- Keep InnoDB primary keys narrow (`INT` or `BIGINT` `AUTO_INCREMENT`, or time-ordered `UUIDv7` stored as `BINARY(16)`).
- **Automatic Primary Key Suffixing:**
	- Because InnoDB automatically appends the Primary Key to every secondary index leaf node, an index on `(customer_id)` implicitly behaves as a covering index for `(customer_id, order_id)`.
- **Key Length Limits & `utf8mb4` Prefixing:**
	- With 16 KB pages (`innodb_large_prefix` enabled by default), single-column index keys are capped at 3,072 bytes.
	- Because `utf8mb4` uses up to 4 bytes per character, indexing a `VARCHAR(1000)` column requires prefix indexing (`product_name(191)` or `product_name(255)`).
- **No `INCLUDE` Clause & No Partial/Filtered Indexes:**
	- MySQL does not support `INCLUDE (...)` or `CREATE INDEX ... WHERE ...`.
	- However, MySQL 8.0+ supports *Functional Key Parts* (`CREATE INDEX idx ON customers ((LOWER(email)))`) and *Invisible Indexes* (`INVISIBLE` / `VISIBLE`) for safely testing index drops before deleting them.

## Creating, Inspecting & Dropping Indexes (MySQL 8.0+)

```sql
-- 1. Standard composite index (automatically includes order_id PK at leaf level)
CREATE INDEX idx_orders_customer_date 
ON orders (customer_id, order_date DESC);

-- 2. Prefix index on long UTF-8 string columns
CREATE INDEX idx_products_name_prefix 
ON products (product_name(100));

-- 3. Functional index (MySQL 8.0+ requires double parentheses around expressions)
CREATE INDEX idx_customers_lower_email 
ON customers ((LOWER(email)));

-- 4. Generated column index (alternative for older MySQL versions or complex expressions)
ALTER TABLE order_items
ADD COLUMN line_total DECIMAL(12, 2) GENERATED ALWAYS AS (quantity * (unit_price - discount)) STORED,
ADD INDEX idx_items_line_total (line_total);

-- 5. Invisible index (optimizer ignores it while InnoDB still maintains it—great for safe testing)
ALTER TABLE orders ALTER INDEX idx_orders_customer_date INVISIBLE;
ALTER TABLE orders ALTER INDEX idx_orders_customer_date VISIBLE;

-- 6. Inspect existing indexes via SHOW INDEX or INFORMATION_SCHEMA.STATISTICS
SHOW INDEX FROM orders;

SELECT 
    table_name,
    index_name,
    non_unique,
    seq_in_index,
    column_name,
    sub_part AS prefix_length,
    cardinality,
    is_visible
FROM information_schema.statistics
WHERE table_schema = DATABASE()
  AND table_name = 'orders'
ORDER BY index_name, seq_in_index;

-- 7. Drop index (requires ON table_name)
DROP INDEX idx_products_name_prefix ON products;
```

## Solving Fragmentation
- InnoDB does not have `ALTER INDEX ... REORGANIZE`.
- Because the table itself is a clustered B+Tree, defragmenting an InnoDB table rebuilds the clustered index and all secondary indexes together.

```sql
-- Rebuild clustered table + all secondary indexes and refresh statistics
OPTIMIZE TABLE orders;

-- Explicit online null-alter rebuild
ALTER TABLE orders ENGINE = InnoDB, ALGORITHM = INPLACE, LOCK = NONE;
```

| Command | `OPTIMIZE TABLE orders;` | `ALTER TABLE orders ENGINE=InnoDB;` |
|---------|--------------------------|-------------------------------------|
| Mechanism | Rebuilds the clustered table and all secondary B+Trees into contiguous 16 KB pages and updates index statistics. | Null-rebuild that copies rows into a fresh InnoDB B+Tree structure |
| Concurrency (`ALGORITHM=INPLACE`) | Runs online (`INPLACE`, `LOCK=NONE`) for standard InnoDB tables | Runs online (`INPLACE`, `LOCK=NONE`) |
| Effect | Eliminates internal/external fragmentation and reclaims deleted free space. | Identical storage defragmentation effect to `OPTIMIZE TABLE` |

## Index Diagnostics & Optimizer Statistics

### Checking Table Fragmentation

```sql
SELECT 
    table_name,
    ROUND(data_length / 1024 / 1024, 2) AS data_mb,
    ROUND(index_length / 1024 / 1024, 2) AS index_mb,
    ROUND(data_free / 1024 / 1024, 2) AS fragmented_space_mb, -- allocated but unused bytes inside tablespace
    ROUND((data_free / NULLIF(data_length + index_length, 0)) * 100, 2) AS fragmentation_pct
FROM information_schema.tables
WHERE table_schema = DATABASE()
  AND engine = 'InnoDB'
  AND data_free > 10 * 1024 * 1024 -- ignoring small bloat
ORDER BY data_free DESC;
```

### Identifying Unused Indexes

```sql
SELECT 
    object_schema AS database_name,
    object_name AS table_name,
    index_name
FROM sys.schema_unused_indexes
WHERE object_schema = DATABASE();
```

### Updating Statistics

```sql
-- Recalculate index cardinality statistics and update histograms
ANALYZE TABLE customers, orders, products;

-- Create a column histogram for unindexed filter columns (MySQL 8.0+)
ANALYZE TABLE orders UPDATE HISTOGRAM ON status WITH 16 BUCKETS;
```

## Resources
- [Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)
- [Online DDL Operations](https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html)