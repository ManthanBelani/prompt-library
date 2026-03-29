# API Endpoint Development

## What This Does
AI builds a complete, production-ready API endpoint from route to response — validation, auth checks, business logic, and a clean JSON response. Everything you need for a solid API endpoint.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need a complete, production-ready API endpoint. Here's what I need:

**Endpoint purpose:** [[EXAMPLE: Create a new customer order with line items and apply a discount code if provided]]

**HTTP method and URL:** [[EXAMPLE: POST /api/v1/orders]]

**Request fields:** [[EXAMPLE: customer_id (required, integer), items (required, array of {product_id, quantity}), discount_code (optional, string), delivery_address (required, string)]]

**Response fields:** [[EXAMPLE: id, order_number, customer (name, email), items (product name, qty, price), subtotal, discount_amount, tax, total, status, created_at]]

**Authorization:** [[EXAMPLE: Must be authenticated as a customer or admin. Customers can only create orders for themselves.]]

**Business logic:** [[EXAMPLE: Validate items exist and are in stock. Apply discount code if provided and valid. Calculate tax based on delivery address. Create order and order items, emit OrderCreated event. Send order confirmation email.]]

**Error responses:** [[EXAMPLE: 201 Created on success, 400 Bad Request if items out of stock or discount invalid, 401 Unauthorized if not authenticated, 403 Forbidden if customer trying to order for someone else]]

Generate: the FormRequest with validation, the service class with the create and calculation logic, the controller method, and the API Resource for the response. Full type hints and docblocks.

---

## Quick Example
> Here is a fully filled-in version of the prompt above with all [[EXAMPLE]] parts replaced by realistic values.

I need a complete, production-ready API endpoint. Here's what I need:

**Endpoint purpose:** Create a new customer order with line items and apply a discount code if provided

**HTTP method and URL:** POST /api/v1/orders

**Request fields:** customer_id (required, integer), items (required, array of {product_id, quantity}), discount_code (optional, string), delivery_address (required, string)

**Response fields:** id, order_number, customer (name, email), items (product name, qty, price), subtotal, discount_amount, tax, total, status, created_at

**Authorization:** Must be authenticated as a customer or admin. Customers can only create orders for themselves.

**Business logic:** Validate items exist and are in stock. Apply discount code if provided and valid. Calculate tax based on delivery address. Create order and order items, emit OrderCreated event. Send order confirmation email.

**Error responses:** 201 Created on success, 400 Bad Request if items out of stock or discount invalid, 401 Unauthorized if not authenticated, 403 Forbidden if customer trying to order for someone else

Generate: the FormRequest with validation, the service class with the create and calculation logic, the controller method, and the API Resource for the response. Full type hints and docblocks.
