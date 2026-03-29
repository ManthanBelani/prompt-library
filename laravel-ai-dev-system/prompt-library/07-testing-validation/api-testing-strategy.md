# API Testing Strategy

## What This Does
Designs comprehensive tests for API endpoints — verifying correct status codes, response structure, authentication, validation errors, and business logic. Ensures every endpoint works correctly and changes don't break clients.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need tests for my API endpoints. Here's what I need to cover:

API endpoints to test:

[[EXAMPLE: list the endpoints - e.g. "GET /api/products - list all products, POST /api/orders - create order, GET /api/orders/{id} - get order detail, PUT /api/orders/{id} - update order"]]

Expected request format:

[[EXAMPLE: describe what clients send - e.g. "POST /api/orders with JSON body: {products: [{id, quantity}], shipping_address, payment_method}"]]

Expected response format:

[[EXAMPLE: describe what you return - e.g. "200 with {id, status, total, items: [{product_id, quantity, price}], created_at}"]]

Authentication:

[[EXAMPLE: how clients authenticate - e.g. "Bearer token in Authorization header", "API key in header", "session cookie"]]

Validation rules:

[[EXAMPLE: what clients must provide correctly - e.g. "product IDs must exist, quantities positive integers, address not empty, payment method valid"]]

Edge cases:

[[EXAMPLE: list scenarios to test - e.g. "empty product list", "quantity of 0", "deleted product", "invalid token", "unauthenticated access", "concurrent orders", "very large quantities"]]

Error scenarios:

[[EXAMPLE: describe failures - e.g. "product out of stock", "payment declined", "address validation fails"]]

Please:
1. Test all HTTP methods (GET, POST, PUT, DELETE)
2. Test all HTTP status codes (200, 201, 204, 400, 401, 403, 404, 422, 500)
3. Test authentication (valid token, invalid token, missing token)
4. Test request validation (missing fields, wrong types, invalid values)
5. Test response structure and field types
6. Test pagination and filtering
7. Test error messages
8. Test that business logic works (database changes, side effects)

---

## Quick Example

> I have a REST API for managing orders. Need tests for all endpoints covering happy paths, validation failures, auth failures, and edge cases.

```
API Endpoints:
- GET /api/orders (list all orders, paginated)
- POST /api/orders (create new order)
- GET /api/orders/{id} (get order detail)
- PUT /api/orders/{id} (update order)
- DELETE /api/orders/{id} (cancel order)

Request/Response:
POST /api/orders
{
  "product_ids": [1, 2],
  "quantities": [2, 1],
  "shipping_address": "123 Main St",
  "payment_method": "credit_card"
}

Response 201:
{
  "id": 42,
  "status": "pending",
  "total": 99.99,
  "items": [
    {"product_id": 1, "quantity": 2, "price": 45.00},
    {"product_id": 2, "quantity": 1, "price": 9.99}
  ],
  "created_at": "2024-01-15T10:30:00Z"
}

Test Scenarios:
- Happy path: valid order creates successfully (201)
- Validation: missing product_ids (422), non-existent product (404), quantity 0 (422)
- Auth: missing token (401), invalid token (401), valid token (201)
- Edge cases: empty product list (422), very large quantity (422 or throttle)
- Side effects: order stored in DB, inventory decremented, email sent
```
