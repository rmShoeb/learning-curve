# Indexes

## Storage Architecture & Differences from ANSI SQL

- **Page Size & Extents:**
    - SQL Server stores data in 8 KB pages grouped into 64 KB extents (8 contiguous pages).
    - The maximum key size for a non-clustered index is 1,700 bytes and 900 bytes for a clustered index.
- **Clustered vs. Heap Tables:**
    - By default, `PRIMARY KEY` creates a `UNIQUE CLUSTERED INDEX`, physically sorting table rows on disk by the primary key.
    - Tables without a clustered index are stored as unordered *Heaps*, where non-clustered indexes point to an 8-byte physical RID (`FileID:PageID:SlotID`).
    - Once a clustered index is added, all non-clustered indexes store the Clustered Index Key as their row locator instead of a RID.
- **Index Scoping:**
    - Index names are scoped to the table.
    - Two tables can both have an index named `idx_status`.
    - Consequently, `DROP INDEX` requires the `ON table_name` clause.
- **Included Columns (`INCLUDE`):**
    - SQL Server allows adding non-key payload columns strictly to the leaf level of a non-clustered B+Tree (`INCLUDE (col1, col2)`), creating covering indexes without bloating branch nodes or hitting the 1,700-byte key limit.
- **Filtered Indexes:**
    - Supports `CREATE INDEX ... WHERE predicate` for indexing sparse subsets (e.g., `WHERE status = 'PENDING'`).
- **Indexed Views:**
    - SQL Server's equivalent of materialized views.
    - A standard view created `WITH SCHEMABINDING` that becomes physically persisted the moment a `UNIQUE CLUSTERED INDEX` is created on it.
- **Columnstore Indexes:**
    - Specialized compressed columnar storage (`CREATE CLUSTERED COLUMNSTORE INDEX`), engineered for analytical/OLAP aggregations rather than OLTP point lookups.

## Creating, Inspecting & Dropping Indexes

```sql
-- 1. Non-clustered covering index using INCLUDE
CREATE NONCLUSTERED INDEX ix_orders_customer_covering
ON dbo.orders (customer_id, order_date DESC)
INCLUDE (status, total_amount);

-- 2. Filtered index (indexes only active/open orders)
CREATE NONCLUSTERED INDEX ix_orders_open
ON dbo.orders (order_date, customer_id)
WHERE status IN ('PENDING', 'PROCESSING');

-- 3. Computed column index (SQL Server's equivalent to function-based indexes)
ALTER TABLE dbo.customers
ADD email_lower AS LOWER(email) PERSISTED;

CREATE INDEX ix_customers_email_lower
ON dbo.customers (email_lower);

-- 4. Inspect existing indexes via sys.indexes catalog views
SELECT
    OBJECT_NAME(i.object_id) AS table_name,
    i.name AS index_name,
    i.type_desc AS index_type,
    i.is_unique,
    COL_NAME(ic.object_id, ic.column_id) AS column_name,
    ic.key_ordinal,
    ic.is_included_column
FROM sys.indexes AS i
INNER JOIN sys.index_columns AS ic
    ON i.object_id = ic.object_id AND i.index_id = ic.index_id
WHERE i.object_id = OBJECT_ID('dbo.orders')
ORDER BY i.name, ic.key_ordinal;

-- 5. Drop index (requires ON table_name)
DROP INDEX ix_orders_open ON dbo.orders;
```

## Solving Fragmentation
- **Rebuild**
    - This creates a brand new SQL index.
    - It is cleaner, easier and usually much quicker on a large database.
    - However, it can take up a lot of resources while processing.
    - If the operation is canceled, the whole process reverts back (like a transaction).
- **Reorganize**
    - This fixes physical order and compact pages.
    - It is better for concurrency.
    - If the operation is canceled, the work done until cancelation is not lost.

| Operation | `REORGANIZE` | `REBUILD` |
|-----------|--------------|-----------|
| Mechanism | Defragments and compacts B+Tree leaf pages in place using minimal resources. | Drops and creates a brand-new contiguous B+Tree. Automatically updates statistics. |
| Locking / Concurrency | Always online (low lock contention) | Offline by default (`ONLINE = ON` in Enterprise Edition) |
| Cancel Behavior | Work completed up to cancellation is kept. | Rolls back completely like a transaction |
|  Recommended Threshold | 10% – 30% fragmentation | > 30% fragmentation |

```sql
-- Reorganize a single index (online, gentle)
ALTER INDEX ix_orders_customer_covering ON dbo.orders REORGANIZE;

-- Rebuild all indexes on a table with a 90% page fillfactor (leaves 10% free space for future inserts)
ALTER INDEX ALL ON dbo.orders REBUILD WITH (FILLFACTOR = 90);
```

## Index Diagnostics & Maintenance Scripts (DMVs)

### Checking Fragmentation

```sql
SELECT
    OBJECT_NAME(ix.object_ID) AS TableName, 
    ix.name AS IndexName, 
    ixs.index_type_desc AS IndexType, 
    ixs.avg_fragmentation_in_percent
FROM sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, NULL) ixs
INNER JOIN sys.indexes ix
    ON ix.object_id = ixs.object_id
    AND ixs.index_id = ixs.index_id
WHERE
    ixs.avg_fragmentation_in_percent > 30
    AND ixs.page_count > 1000 -- Ignore tiny tables (< 8 MB) where fragmentation is negligible
ORDER BY ixs.avg_fragmentation_in_percent DESC;
```

### Identifying Unused Indexes

```sql
SELECT
    OBJECT_NAME(ix.object_ID) AS TableName, 
    ix.name AS IndexName, 
    ixs.user_seeks, 
    ixs.user_scans, 
    ixs.user_lookups, 
    ixs.user_updates
FROM sys.dm_db_index_usage_stats ixs
INNER JOIN sys.indexes ix
    ON ix.object_id = ixs.object_id
    AND ixs.index_id = ixs.index_id
WHERE
    OBJECTPROPERTY(ixs.object_id, 'IsUserTable')  = 1
    AND ixs.database_id = DB_ID()
    AND ix.is_primary_key = 0
    AND ix.is_unique_constraint = 0;
```

### Find missing indexes

```sql
SELECT 
    mid.statement AS TableName,
    ROUND(migs.avg_total_user_cost * (migs.avg_user_impact / 100.0) * (migs.user_seeks + migs.user_scans), 2) AS improvement_measure,
    'CREATE INDEX [IX_' + OBJECT_NAME(mid.object_id) + '_' +  REPLACE(REPLACE(REPLACE(ISNULL(mid.equality_columns, ''), ', ', '_'), '[', ''), ']', '') + ']' + ' ON ' + mid.statement + ' (' + ISNULL(mid.equality_columns, '') + CASE WHEN mid.inequality_columns IS NOT NULL THEN ',' + mid.inequality_columns ELSE '' END + ')' + ISNULL(' INCLUDE (' + mid.included_columns + ')', '') AS create_index_statement
FROM sys.dm_db_missing_index_groups mig
INNER JOIN sys.dm_db_missing_index_group_stats migs ON migs.group_handle = mig.index_group_handle
INNER JOIN sys.dm_db_missing_index_details mid ON mig.index_handle = mid.index_handle
ORDER BY improvement_measure DESC;
```

### Updating Statistics & Automated Maintenance Routine

```sql
-- Manually update statistics on key tables
UPDATE STATISTICS dbo.customers WITH FULLSCAN;
UPDATE STATISTICS dbo.orders;

-- Threshold-based index maintenance block for orders
DECLARE @frag FLOAT;
SELECT @frag = MAX(avg_fragmentation_in_percent)
FROM sys.dm_db_index_physical_stats(DB_ID(), OBJECT_ID('dbo.orders'), NULL, NULL, 'LIMITED');

IF @frag > 30.0
    ALTER INDEX ALL ON dbo.orders REBUILD;
ELSE IF @frag BETWEEN 10.0 AND 30.0
    ALTER INDEX ALL ON dbo.orders REORGANIZE;
```

## Resources
- [Index architecture and design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide?view=sql-server-ver17)
- [SQL index maintenance](http://sqlshack.com/sql-index-maintenance/)