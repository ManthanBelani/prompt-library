# Database Architecture Planning

## What This Does
AI designs your complete database schema before you write migrations — all tables, columns, relationships, indexes, and constraints planned out.

## How To Use
Copy the prompt below, describe what data you need and the business rules, then paste it to your AI.

---

## Prompt

Design the database schema for a feature. I need tables, columns, relationships, and migrations planned.

**What data needs to be stored**
[[EXAMPLE: Products (name, price, description, stock), Orders (user, date, total, status), OrderItems (product, quantity, price)]]

**Business rules**
[[EXAMPLE:
- Products belong to categories
- Orders belong to users
- OrderItems track what was in each order (even if product details change later)
- Soft delete products and orders
- Stock levels are critical data (cannot be soft-deleted)
]]

**Model relationships**
[[EXAMPLE:
- User has many Orders
- Order has many OrderItems
- Product has many OrderItems (many-to-many through OrderItems)
- Category has many Products
]]

**Special requirements**
[[EXAMPLE: Track order history. Need audit logs of changes. Need product pricing history for reports.]]

**Scale expectations**
[[EXAMPLE: Expect 100K products, 1M orders, 5M order items.]]

**Performance needs**
[[EXAMPLE: Must show products with stock levels fast. Must query orders by user quickly.]]

Please design:
1. All tables needed
2. For each table: columns, data types, nullable, defaults
3. Indexes and why they matter for performance
4. Foreign keys and constraints
5. Relationships (one-to-many, many-to-many)
6. Migration files (in order)
7. Eloquent models with relationships
8. Common queries and optimization strategies
9. Any denormalization for performance
10. Data integrity concerns and solutions

---

## Quick Example

Design the database schema for a feature. I need tables, columns, relationships, and migrations planned.

**What data needs to be stored**
Products (name, price, description, stock), Orders (user, date, total, status), OrderItems (product, quantity, price).

**Business rules**
- Products belong to categories
- Orders belong to users
- OrderItems track what was in each order (even if product details change later)
- Soft delete products and orders
- Stock levels are critical data (cannot be soft-deleted)

**Model relationships**
- User has many Orders
- Order has many OrderItems
- Product has many OrderItems (many-to-many through OrderItems)
- Category has many Products

**Special requirements**
Track order history. Need audit logs of changes. Need product pricing history for reports.

**Scale expectations**
Expect 100K products, 1M orders, 5M order items.

**Performance needs**
Must show products with stock levels fast. Must query orders by user quickly.

Please design:
1. All tables needed
2. For each table: columns, data types, nullable, defaults
3. Indexes and why they matter for performance
4. Foreign keys and constraints
5. Relationships (one-to-many, many-to-many)
6. Migration files (in order)
7. Eloquent models with relationships
8. Common queries and optimization strategies
9. Any denormalization for performance
10. Data integrity concerns and solutions
