# Project Database Context Analysis

## What This Does
AI maps your complete database structure — all tables, columns, relationships, indexes, and data design. You'll understand your data model before making changes.

## How To Use
Copy the prompt below, describe your models and relationships, then paste it to your AI.

---

## Prompt

Analyze my database and models so I understand the full data structure.

**My Models**
[[EXAMPLE: User, Tenant, Client, Invoice, InvoiceItem, Payment, Expense, Transaction]]

**Model Relationships**
[[EXAMPLE:
- User: many Tenants (many-to-many via tenant_users)
- Tenant: owned by one User, has many Clients, Invoices, Payments
- Client: belongs to Tenant, has many Invoices
- Invoice: belongs to Client, has many InvoiceItems, one Payment (optional)
- InvoiceItem: belongs to Invoice
- Payment: belongs to Invoice (one-to-one)
]]

**Specific Questions**
[[EXAMPLE: How are permissions stored? How does multi-tenancy work at the database level? Should invoices soft-delete or hard-delete?]]

**Special Requirements**
[[EXAMPLE: Need to track invoice change history, polymorphic relationships for attachments, audit logs for all changes]]

Please analyze and tell me:
1. Complete entity-relationship diagram
2. For each table: all columns, data types, nullable, defaults
3. All relationships (one-to-many, many-to-many, polymorphic, etc.)
4. Which indexes exist and why they matter
5. Soft delete vs hard delete strategy
6. Foreign key constraints and data integrity rules
7. Common queries and how to optimize them
8. Any schema problems or design anti-patterns

---

## Quick Example

Analyze my database and models so I understand the full data structure.

**My Models**
User, Tenant, Client, Invoice, InvoiceItem, Payment, Expense, Transaction

**Model Relationships**
- User: many Tenants (many-to-many via tenant_users)
- Tenant: owned by one User, has many Clients, Invoices, Payments
- Client: belongs to Tenant, has many Invoices
- Invoice: belongs to Client, has many InvoiceItems, one Payment (optional)
- InvoiceItem: belongs to Invoice
- Payment: belongs to Invoice (one-to-one)

**Specific Questions**
How are permissions stored? How does multi-tenancy work at the database level? Should invoices soft-delete or hard-delete?

**Special Requirements**
Need to track invoice change history, polymorphic relationships for attachments, audit logs for all changes.

Please analyze and tell me:
1. Complete entity-relationship diagram
2. For each table: all columns, data types, nullable, defaults
3. All relationships (one-to-many, many-to-many, polymorphic, etc.)
4. Which indexes exist and why they matter
5. Soft delete vs hard delete strategy
6. Foreign key constraints and data integrity rules
7. Common queries and how to optimize them
8. Any schema problems or design anti-patterns
