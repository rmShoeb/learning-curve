# Example Schema Definitions

The tables defined below will be referenced in all the books and chapters.

```sql
-- ============================================================================
-- 1. REFERENCE & LOOKUP TABLES
-- ============================================================================

CREATE TABLE regions (
    region_id       INT PRIMARY KEY,
    region_name     VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE categories (
    category_id     INT PRIMARY KEY,
    category_name   VARCHAR(100) NOT NULL,
    parent_id       INT,
    CONSTRAINT fk_categories_parent 
        FOREIGN KEY (parent_id) REFERENCES categories(category_id)
);

-- ============================================================================
-- 2. ENTITIES (USERS, EMPLOYEES, PRODUCTS)
-- ============================================================================

CREATE TABLE customers (
    customer_id     INT PRIMARY KEY,
    first_name      VARCHAR(50) NOT NULL,
    last_name       VARCHAR(50) NOT NULL,
    email           VARCHAR(100) NOT NULL UNIQUE,
    region_id       INT NOT NULL,
    created_at      TIMESTAMP NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    CONSTRAINT fk_customers_region 
        FOREIGN KEY (region_id) REFERENCES regions(region_id)
);

CREATE TABLE employees (
    employee_id     INT PRIMARY KEY,
    first_name      VARCHAR(50) NOT NULL,
    last_name       VARCHAR(50) NOT NULL,
    job_title       VARCHAR(50) NOT NULL,
    manager_id      INT,
    salary          DECIMAL(10, 2) NOT NULL,
    department      VARCHAR(50) NOT NULL,
    CONSTRAINT fk_employees_manager 
        FOREIGN KEY (manager_id) REFERENCES employees(employee_id)
);

CREATE TABLE products (
    product_id      INT PRIMARY KEY,
    product_name    VARCHAR(150) NOT NULL,
    category_id     INT NOT NULL,
    unit_price      DECIMAL(10, 2) NOT NULL CHECK (unit_price >= 0),
    cost_price      DECIMAL(10, 2) NOT NULL CHECK (cost_price >= 0),
    attributes_json VARCHAR(4000), -- Used in json.md (Semi-structured specs)
    CONSTRAINT fk_products_category 
        FOREIGN KEY (category_id) REFERENCES categories(category_id)
);

-- ============================================================================
-- 3. TRANSACTIONAL TABLES (ORDERS, ITEMS, PAYMENTS)
-- ============================================================================

CREATE TABLE orders (
    order_id        INT PRIMARY KEY,
    customer_id     INT NOT NULL,
    order_date      TIMESTAMP NOT NULL,
    status          VARCHAR(20) NOT NULL CHECK (status IN ('PENDING', 'PROCESSING', 'SHIPPED', 'CANCELLED', 'COMPLETED')),
    total_amount    DECIMAL(12, 2) NOT NULL DEFAULT 0.00,
    CONSTRAINT fk_orders_customer 
        FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
    order_id        INT NOT NULL,
    item_id         INT NOT NULL,
    product_id      INT NOT NULL,
    quantity        INT NOT NULL CHECK (quantity > 0),
    unit_price      DECIMAL(10, 2) NOT NULL,
    discount        DECIMAL(5, 2) NOT NULL DEFAULT 0.00,
    PRIMARY KEY (order_id, item_id),
    CONSTRAINT fk_items_order 
        FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE,
    CONSTRAINT fk_items_product 
        FOREIGN KEY (product_id) REFERENCES products(product_id)
);

CREATE TABLE payments (
    payment_id      INT PRIMARY KEY,
    order_id        INT NOT NULL,
    payment_date    TIMESTAMP NOT NULL,
    amount          DECIMAL(12, 2) NOT NULL,
    payment_method  VARCHAR(30) NOT NULL CHECK (payment_method IN ('CREDIT_CARD', 'PAYPAL', 'BANK_TRANSFER')),
    status          VARCHAR(20) NOT NULL,
    CONSTRAINT fk_payments_order 
        FOREIGN KEY (order_id) REFERENCES orders(order_id)
);

-- ============================================================================
-- 4. LOGS & AUDITING (FOR TRIGGERS & PROCEDURES)
-- ============================================================================

CREATE TABLE audit_logs (
    log_id          INT PRIMARY KEY,
    table_name      VARCHAR(50) NOT NULL,
    action_type     VARCHAR(10) NOT NULL, -- INSERT, UPDATE, DELETE
    record_id       INT NOT NULL,
    changed_by      VARCHAR(50) NOT NULL,
    changed_at      TIMESTAMP NOT NULL
);
```