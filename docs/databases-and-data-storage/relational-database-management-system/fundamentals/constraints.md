# Constraints
- In a database table, we can add rules to a column known as constraints.
- These rules control the data that can be stored in a column.
- The goal is to enforce data integrity and accuracy at the table level, rather than relying solely on application code, which can be bypassed by scripts, migrations, or concurrent services.

## `NOT NULL`
- Enforces domain integrity by ensuring an attribute can never hold a `NULL` (unknown/missing) marker.
- Any `INSERT` or `UPDATE` that omits a value or supplies `NULL` is rejected.

```sql
CREATE TABLE regions (
    region_id INTEGER NOT NULL,
    region_name VARCHAR(50) NOT NULL
);

-- Adding NOT NULL to an existing column (all existing rows must already contain non-null values)
ALTER TABLE regions 
ALTER COLUMN region_name SET NOT NULL;

-- Removing NOT NULL from an existing column
ALTER TABLE regions 
ALTER COLUMN region_name DROP NOT NULL;
```

## `DEFAULT`
- Assigns a fallback value when a column is omitted during an `INSERT` (or when the `DEFAULT` keyword is explicitly passed).
- `DEFAULT` is not strictly a validation constraint, though it works alongside `NOT NULL` to prevent missing values.
- Passing `NULL` explicitly (`VALUES (..., NULL)`) overrides `DEFAULT`.
- If the column also has `NOT NULL`, the statement fails rather than falling back to the default.

```sql
CREATE TABLE customers (
    customer_id INTEGER NOT NULL,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Triggering DEFAULT values
INSERT INTO customers (customer_id, first_name, last_name, email)
VALUES (101, 'Jane', 'Doe', 'jane.doe@example.com'); -- is_active = TRUE, created_at = CURRENT_TIMESTAMP

INSERT INTO customers (customer_id, first_name, last_name, email, is_active)
VALUES (102, 'John', 'Smith', 'john.smith@example.com', DEFAULT); -- Explicitly requests DEFAULT

-- Modifying or dropping a DEFAULT on an existing column (ANSI SQL)
ALTER TABLE customers 
ALTER COLUMN is_active SET DEFAULT FALSE;

ALTER TABLE customers 
ALTER COLUMN is_active DROP DEFAULT;
```

## `PRIMARY KEY`
- Purpose: Uniquely identifies each record in a table.
- Must contain unique values and cannot contain `NULL` values.
- There can be only one primary key per table.
- Logically equivalent to `UNIQUE` + `NOT NULL`.
- We will get an error If we try to insert `NULL` or duplicate values in the primary key column.
- Can span a single column (simple key) or multiple columns (composite key).

```sql
-- Single-column primary key with ANSI Identity auto-generation
CREATE TABLE regions (
    region_id   INTEGER GENERATED ALWAYS AS IDENTITY,
    region_name VARCHAR(50) NOT NULL,
    CONSTRAINT pk_regions PRIMARY KEY (region_id)
);

-- Composite primary key (uniqueness is enforced across the combination of columns)
CREATE TABLE order_items (
    order_id    INTEGER        NOT NULL,
    item_id     INTEGER        NOT NULL,
    product_id  INTEGER        NOT NULL,
    quantity    INTEGER        NOT NULL,
    unit_price  DECIMAL(10, 2) NOT NULL,
    CONSTRAINT pk_order_items PRIMARY KEY (order_id, item_id)
);

-- Adding a primary key to an existing table
ALTER TABLE regions 
ADD CONSTRAINT pk_regions PRIMARY KEY (region_id);

-- To remove Primary Key
ALTER TABLE regions
DROP CONSTRAINT pk_regions;
```

## `UNIQUE`
- Enforces uniqueness across one or more columns so no two rows can share identical non-null values.
- Unlike `PRIMARY KEY`, a table can define multiple `UNIQUE` constraints.
- `UNIQUE` columns allow `NULL` values.
- In ANSI SQL, two `NULL`s are not considered equal, so multiple rows may contain `NULL` in a `UNIQUE` column unless paired with `NOT NULL`.
- We will get an error if we try to insert duplicate values in a column with the `UNIQUE` constraint.

```sql
CREATE TABLE customers (
    customer_id INTEGER NOT NULL,
    email VARCHAR(100) NOT NULL,
    phone VARCHAR(20),
    CONSTRAINT pk_customers PRIMARY KEY (customer_id),
    CONSTRAINT uq_customers_email UNIQUE (email),
    CONSTRAINT uq_customers_phone UNIQUE (phone)
);

-- Composite UNIQUE constraint on an existing table
ALTER TABLE products 
ADD CONSTRAINT uq_products_category_name UNIQUE (category_id, product_name);
```

## `FOREIGN KEY` & Referential Integrity
- Links two tables together and enforces referential integrity between a child (referencing) table and a parent (referenced) table.
- Every non-null value in the foreign key column(s) must match an existing value in the parent table's `PRIMARY KEY` or `UNIQUE key`.
- It is a general practice to reference the foreign key to the primary key of the parent table.
- An insertion failure occurs when a value is entered into a table's foreign key column that does not match any value in the primary key column of the related table.

![Referencing Columns in Another Table with FOREIGN KEY](https://www.programiz.com/sites/tutorial2program/files/foreign-key.png)

```sql
CREATE TABLE orders (
    order_id INTEGER NOT NULL,
    customer_id INTEGER NOT NULL,
    order_date TIMESTAMP NOT NULL,
    total_amount DECIMAL(12, 2) NOT NULL DEFAULT 0.00,
    CONSTRAINT pk_orders PRIMARY KEY (order_id),
    CONSTRAINT fk_orders_customer 
        FOREIGN KEY (customer_id) REFERENCES customers (customer_id)
        ON DELETE RESTRICT
        ON UPDATE NO ACTION
);

-- Self-Referencing Foreign Keys
CREATE TABLE employees (
    employee_id INTEGER     NOT NULL,
    first_name  VARCHAR(50) NOT NULL,
    manager_id  INTEGER, -- Nullable so the top-level CEO has no manager
    CONSTRAINT pk_employees PRIMARY KEY (employee_id),
    CONSTRAINT fk_employees_manager 
        FOREIGN KEY (manager_id) REFERENCES employees (employee_id)
        ON DELETE SET NULL
);
```

### Referential Actions (`ON DELETE` / `ON UPDATE`)

| Action | Behavior | Common Use Case |
|---|---|---|
| `NO ACTION` (Default) | Rejects the parent delete/update if any child rows still reference it (checked at statement/transaction end) | Standard protection against orphaned records |
| `RESTRICT` | Rejects the parent delete/update immediately if child rows exist (cannot be deferred) | Strict immutability on parent keys |
| `CASCADE` | Automatically deletes or updates all matching child rows when the parent row changes | Line items tied to a parent order (`order_items` $\rightarrow$ `orders`) |
| `SET NULL` | Sets the foreign key column(s) in matching child rows to `NULL` (requires nullable FK column) | Optional relationships (`employees.manager_id` when a manager leaves) |
| `SET DEFAULT` | Resets the foreign key column(s) in child rows to their `DEFAULT` value | Reassigning records to a fallback/unassigned category |

```sql
-- Example: Deleting an order automatically cleans up its line items
ALTER TABLE order_items
ADD CONSTRAINT fk_items_order
    FOREIGN KEY (order_id) REFERENCES orders (order_id)
    ON DELETE CASCADE;
```

## `CHECK`
- Enforces user-defined business rules using a boolean predicate evaluated on every `INSERT` and `UPDATE`.
- It's a good practice to create named constraints so that it is easier to alter and drop constraints.
- If data in an `INSERT` or `UPDATE` statement fails a `CHECK` constraint, the database rejects the entire command and returns an error message, and the row is not inserted or updated.
- In a `CHECK` constraint, a row is rejected only if the predicate evaluates strictly to `FALSE`, meaning `UNKNOWN` (caused by `NULL`) passes the check.
- Always combine `CHECK` constraints with `NOT NULL` if `NULL` values should not be permitted.

```sql
CREATE TABLE products (
    product_id INTEGER NOT NULL,
    product_name VARCHAR(150) NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    cost_price DECIMAL(10, 2) NOT NULL,
    CONSTRAINT pk_products PRIMARY KEY (product_id),
    CONSTRAINT chk_products_price_positive CHECK (unit_price >= 0 AND cost_price >= 0),
    -- Table-level CHECK comparing multiple columns in the same row
    CONSTRAINT chk_products_margin CHECK (unit_price >= cost_price)
);

-- Adding a domain list check on an existing table
ALTER TABLE orders
ADD CONSTRAINT chk_orders_status 
    CHECK (status IN ('PENDING', 'PROCESSING', 'SHIPPED', 'CANCELLED', 'COMPLETED'));

-- remove CHECK constraint
ALTER TABLE Orders
DROP CONSTRAINT chk_orders_status;

-- If discount is NULL, (discount >= 0) evaluates to UNKNOWN, which PASSES the CHECK!
ALTER TABLE order_items
ADD CONSTRAINT chk_items_discount CHECK (discount >= 0.00 AND discount <= unit_price);
```

## Deferrable Constraints (ANSI SQL)
- By default, constraints are checked immediately after each SQL statement (`NOT DEFERRABLE`).
- However, when inserting circular references (e.g., two tables referencing each other) or swapping unique values across rows, ANSI SQL allows deferring constraint validation until `COMMIT`.

```sql
ALTER TABLE employees
ADD CONSTRAINT fk_employees_manager
    FOREIGN KEY (manager_id) REFERENCES employees (employee_id)
    DEFERRABLE INITIALLY DEFERRED;

-- Inside a transaction, you can also toggle check timing dynamically:
SET CONSTRAINTS fk_employees_manager IMMEDIATE;
```

## Constraint Management

### Dropping Constraints

```sql
-- Drop foreign key constraint
ALTER TABLE orders DROP FOREIGN KEY fk_orders_customer;

-- Drop check constraint
ALTER TABLE orders DROP CONSTRAINT chk_orders_status;

-- Drop unique constraint
ALTER TABLE customers DROP CONSTRAINT uk_customers_email;
```

### Viewing Constraints

```sql
SELECT 
    tc.table_name,
    tc.constraint_name,
    tc.constraint_type,
    kcu.column_name,
    rc.delete_rule,
    rc.update_rule
FROM information_schema.table_constraints tc
LEFT JOIN information_schema.key_column_usage kcu
    ON tc.constraint_name = kcu.constraint_name
    AND tc.table_schema = kcu.table_schema
LEFT JOIN information_schema.referential_constraints rc
    ON tc.constraint_name = rc.constraint_name
    AND tc.table_schema = rc.constraint_schema
WHERE tc.table_name IN ('customers', 'orders', 'order_items', 'products')
ORDER BY tc.table_name, tc.constraint_type;
```

## Best Practices
1. **Use Descriptive Names**: Name constraints clearly (e.g., `chk_salary_positive` instead of `chk1`) so error logs clearly identify which rule failed and `DROP CONSTRAINT` works without looking up system-generated hash names.
2. **Business Rule Enforcement**: Implement business logic as database constraints when possible. However, the constraints are evaluated on every `INSERT`/`UPDATE`, so there is performance impact.
3. **Avoid Subqueries in `CHECK` Constraints:** ANSI SQL restricts `CHECK` expressions to deterministic values within the current row. Cross-row or cross-table rules require triggers or assertions.
4. **Cross-Database Compatibility**: Test constraint syntax across different database systems.
5. **Foreign Key Actions**: Choose `ON DELETE`/`UPDATE` actions carefully based on business requirements.

## Resources
- [SQL Constraints](https://www.programiz.com/sql/constraints)