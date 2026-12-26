
# StockFlow - Database Design

## 1. Database Overview

StockFlow uses MySQL as its relational database management system.

The database contains four main tables: users, categories, products, and stock_movements.

## 2. Tables

### Users

| Field | Type | Description |
|---|---|---|
| id | BIGINT | Primary key |
| name | VARCHAR | User name |
| email | VARCHAR | Unique email |
| password | VARCHAR | Hashed password |
| created_at | TIMESTAMP | Creation date |
| updated_at | TIMESTAMP | Update date |

### Categories

| Field | Type | Description |
|---|---|---|
| id | BIGINT | Primary key |
| name | VARCHAR | Category name |
| description | TEXT | Category description |
| created_at | TIMESTAMP | Creation date |
| updated_at | TIMESTAMP | Update date |

### Products

| Field | Type | Description |
|---|---|---|
| id | BIGINT | Primary key |
| category_id | BIGINT | Foreign key |
| name | VARCHAR | Product name |
| sku | VARCHAR | Unique product code |
| description | TEXT | Product description |
| quantity | INT | Available stock |
| minimum_stock | INT | Minimum stock threshold |
| unit_price | DECIMAL(10,2) | Product price |
| created_at | TIMESTAMP | Creation date |
| updated_at | TIMESTAMP | Update date |

### Stock Movements

| Field | Type | Description |
|---|---|---|
| id | BIGINT | Primary key |
| product_id | BIGINT | Foreign key |
| user_id | BIGINT | Foreign key |
| type | ENUM | IN or OUT |
| quantity | INT | Movement quantity |
| created_at | TIMESTAMP | Movement date |

## 3. Relationships

- One category can have many products.
- One product can have many stock movements.
- One user can record many stock movements.

## 4. Database Constraints

- Product SKU must be unique.
- Product quantity cannot be negative.
- Minimum stock cannot be negative.
- Unit price cannot be negative.
- Stock movement quantity must be greater than zero.
- Foreign keys maintain data integrity.

## 5. Important Rules

- Stock quantities are updated through stock movements.
- Every stock IN or OUT operation is recorded.
- Stock OUT operations must not exceed available quantity.
- Products with movement history should not be permanently deleted.
