# Full CRUD Feature

## What This Does
You name the resource and describe its fields, and AI builds a complete CRUD implementation — migration, model, FormRequest, service, controller, routes, and test skeleton. Everything wired and ready to use.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need to build a complete CRUD feature for a new resource in my Laravel app.

**Resource name:** [[EXAMPLE: Product]]

**Fields and columns:** [[EXAMPLE: name (string, required), description (text, nullable), price (decimal, required), quantity_in_stock (integer, default 0), sku (string, unique), active (boolean, default true), category_id (foreign key to categories table)]]

**Validation rules:** [[EXAMPLE: name: required, string, 3-255 chars, unique. price: required, numeric, between 0.01 and 99999. quantity_in_stock: integer, >= 0. sku: required, unique, alphanumeric. category_id: required, exists in categories table]]

**Route type:** [[EXAMPLE: API routes (JSON endpoints)]]

**Relationships:** [[EXAMPLE: hasMany Orders, belongsTo Category, hasMany Reviews]]

I need: database migration, model with relationships and casts, StoreRequest and UpdateRequest with validation, service class for create/update/delete logic, controller with all CRUD methods, routes, and a test skeleton. Make the controller thin and the service logic.

---

## Quick Example
> Here is a fully filled-in version of the prompt above with all [[EXAMPLE]] parts replaced by realistic values.

I need to build a complete CRUD feature for a new resource in my Laravel app.

**Resource name:** Product

**Fields and columns:** name (string, required), description (text, nullable), price (decimal, required), quantity_in_stock (integer, default 0), sku (string, unique), active (boolean, default true), category_id (foreign key to categories table)

**Validation rules:** name: required, string, 3-255 chars, unique. price: required, numeric, between 0.01 and 99999. quantity_in_stock: integer, >= 0. sku: required, unique, alphanumeric. category_id: required, exists in categories table

**Route type:** API routes (JSON endpoints)

**Relationships:** hasMany Orders, belongsTo Category, hasMany Reviews

I need: database migration, model with relationships and casts, StoreRequest and UpdateRequest with validation, service class for create/update/delete logic, controller with all CRUD methods, routes, and a test skeleton. Make the controller thin and the service logic.
