# Indexes

## Storage Architecture & Differences from ANSI SQL
- **Data Blocks & `ROWID`:**
    - Oracle stores data in 8 KB data blocks, configurable from 2 KB to 32 KB.
    - By default, standard Oracle tables are *Heap-Organized Tables*, and B-Tree index leaf entries point to a physical 10-byte `ROWID` (encoding data object number, relative file number, block number, and row slot).
- **Index-Organized Tables (`IOT`):**
    - Oracle's equivalent to a Clustered Index is declared at table creation via `ORGANIZATION INDEX`.
- **Schema-Scoped Index Names:**
    - Unlike SQL Server, index names in Oracle are scoped to the entire schema.
    - Two tables in the same schema cannot share the same index name.
    - Consequently, `DROP INDEX idx_name` does not specify the table name.
- **No `INCLUDE` Clause:**
    - Oracle does not support `CREATE INDEX ... INCLUDE (...)`.
    - To build a covering index, include all needed columns directly in the composite index key.
- **`NULL` Entries Are Not Indexed in Single-Column B-Trees:**
    - Oracle's standard B-Tree indexes omit rows where all indexed columns are `NULL`.
    - Queries using `WHERE manager_id IS NULL` cannot use a standard single-column index on `manager_id` unless paired with a constant or `NOT NULL` column (e.g., `CREATE INDEX idx_mgr ON employees (manager_id, 1)`).
- **Specialized Oracle Index Types:**
    - **Bitmap Indexes (`CREATE BITMAP INDEX`):**
        - Stores bitmaps per distinct key value instead of `ROWID` lists.
        - Ideal for low-cardinality columns (`status`, `region_id`) in read-heavy data warehouses.
        - Avoid in high-concurrency OLTP due to row-level lock escalation.
    - **Function-Based Indexes:**
        - Natively indexes expressions (`CREATE INDEX idx_lower_email ON customers (LOWER(email))`), including conditional expressions to emulate filtered indexes.
    - **Reverse Key Indexes (`REVERSE`):**
        - Reverses the bytes of sequential primary keys before inserting into the B-Tree to eliminate right-hand leaf block contention ("hot blocks") in Oracle RAC clusters.

## Creating, Inspecting & Dropping Indexes

```sql
-- 1. Standard B-Tree index
CREATE INDEX idx_orders_customer_date 
ON orders (customer_id, order_date DESC);

-- 2. Function-based index (supports case-insensitive lookup)
CREATE INDEX idx_customers_lower_email 
ON customers (LOWER(email));

-- 3. Emulating a filtered/partial index (exploiting Oracle's omission of all-NULL keys)
CREATE INDEX idx_orders_open_only 
ON orders (CASE WHEN status IN ('PENDING', 'PROCESSING') THEN order_date END);

-- 4. Bitmap index (for analytical / low-cardinality filtering)
CREATE BITMAP INDEX bmx_orders_status 
ON orders (status);

-- 5. Index-Organized Table (Oracle's clustered table equivalent)
CREATE TABLE regions_iot (
    region_id   NUMBER(10)   NOT NULL,
    region_name VARCHAR2(50) NOT NULL UNIQUE,
    CONSTRAINT pk_regions_iot PRIMARY KEY (region_id)
) ORGANIZATION INDEX;

-- 6. Inspect existing indexes via Oracle Data Dictionary views
SELECT
    i.index_name,
    i.index_type,
    i.uniqueness,
    i.status,
    c.column_name,
    c.column_position
FROM user_indexes i
INNER JOIN user_ind_columns c 
    ON i.index_name = c.index_name
WHERE i.table_name = 'ORDERS'
ORDER BY i.index_name, c.column_position;

-- 7. Drop index (schema-scoped: no table name allowed)
DROP INDEX idx_orders_open_only;
```

## Solving Fragmentation
- Oracle B-Tree indexes rarely require routine rebuilding because Oracle reuses deleted leaf slots within the same key range.
- However, after massive bulk deletes or skewed range deletions, Oracle provides three commands.

```sql
-- Merge adjacent fragmented leaf blocks online
ALTER INDEX idx_orders_customer_date COALESCE;

-- Compact and return unused space to tablespace
ALTER INDEX idx_orders_customer_date SHRINK SPACE;

-- Full online rebuild (Enterprise Edition)
ALTER INDEX idx_orders_customer_date REBUILD ONLINE;
```

| Command | Behavior | Locking / Concurrency | Storage Effect |
|---|---|---|---|
| `ALTER INDEX ... COALESCE` | Merges adjacent under-filled leaf blocks in place | Fully online; minimal overhead | Frees blocks inside the index segment for reuse (does not shrink segment size) |
| `ALTER INDEX ... SHRINK SPACE` | Compacts leaf blocks and releases empty extents back to the tablespace | Online (requires row movement enabled) | Shrinks physical segment footprint on disk |
| `ALTER INDEX ... REBUILD [ONLINE]` | Constructs a fresh, balanced B-Tree segment from scratch | Offline by default; add `ONLINE` for zero-downtime DML | Allocates new segment; reclaims all wasted space |

## Index Diagnostics & Optimizer Statistics

### Detecting Unused Indexes

```sql
-- Enable usage monitoring on an index
ALTER INDEX idx_orders_customer_date MONITORING USAGE;

-- Run production workload, then query usage status
SELECT index_name, table_name, monitoring, used, start_monitoring, end_monitoring
FROM v$object_usage
WHERE index_name = 'IDX_ORDERS_CUSTOMER_DATE';

-- Disable monitoring once verified
ALTER INDEX idx_orders_customer_date NOMONITORING USAGE;
```

### Gathering Optimizer Statistics
- Oracle's Cost-Based Optimizer (CBO) depends heavily on accurate table, column histogram, and index statistics gathered via the `DBMS_STATS` package.

```sql
-- Gather fresh statistics on a single table and all its indexes (CASCADE => TRUE)
BEGIN
    DBMS_STATS.GATHER_TABLE_STATS(
        ownname          => USER,
        tabname          => 'ORDERS',
        estimate_percent => DBMS_STATS.AUTO_SAMPLE_SIZE,
        cascade          => TRUE
    );
END;
/

-- Gather statistics on a single index
BEGIN
    DBMS_STATS.GATHER_INDEX_STATS(
        ownname => USER,
        indname => 'IDX_ORDERS_CUSTOMER_DATE'
    );
END;
/
```

## Resources
- [Indexes and Index-Organized Tables](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/indexes-and-index-organized-tables.html)
- [Managing Indexes](https://docs.oracle.com/en/database/oracle/oracle-database/26/admin/managing-indexes.html)