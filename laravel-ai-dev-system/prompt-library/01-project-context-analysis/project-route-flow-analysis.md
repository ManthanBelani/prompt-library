# Project Route Flow Analysis

## What This Does
AI traces what happens when each route is hit — the complete request flow through middleware, controllers, services, and back to the response.

## How To Use
Copy the prompt below, list your routes or paste `php artisan route:list` output, then paste it to your AI.

---

## Prompt

I need to understand my routes and what happens when they're hit. Trace the complete flow from HTTP request to response.

**My Routes**
[[EXAMPLE:
POST /api/auth/login
GET /api/invoices
POST /api/invoices
GET /api/invoices/{id}
PUT /api/invoices/{id}
POST /api/payments
GET /dashboard
]]

**Route Groups & Middleware**
[[EXAMPLE: API routes use auth:sanctum and throttle:60,1. Web routes use CSRF and session. Admin routes need admin role verification.]]

**Controllers & Services They Call**
[[EXAMPLE:
- AuthController@login → AuthService->authenticate()
- InvoiceController@index → InvoiceService->getInvoices()
- PaymentController@store → PaymentService->processPayment()
]]

**Which routes are complex**
[[EXAMPLE: The POST /api/payments route validates input, calls Stripe API, updates invoice status, fires OrderPaid event, and queues a SendReceiptEmail job.]]

Please trace each route and tell me:
1. Complete middleware chain for each route
2. What controller and method handles it
3. What services get called and what they do
4. Exact database queries that run
5. Any events that fire and their listeners
6. What the HTTP response looks like
7. Authorization/permission checks
8. Performance issues or N+1 query problems

---

## Quick Example

I need to understand my routes and what happens when they're hit. Trace the complete flow from HTTP request to response.

**My Routes**
```
POST /api/auth/login
GET /api/invoices
POST /api/invoices
GET /api/invoices/{id}
PUT /api/invoices/{id}
POST /api/payments
GET /dashboard
```

**Route Groups & Middleware**
API routes use auth:sanctum and throttle:60,1. Web routes use CSRF and session. Admin routes need admin role verification.

**Controllers & Services They Call**
- AuthController@login → AuthService->authenticate()
- InvoiceController@index → InvoiceService->getInvoices()
- PaymentController@store → PaymentService->processPayment()

**Which routes are complex**
The POST /api/payments route validates input, calls Stripe API, updates invoice status, fires OrderPaid event, and queues a SendReceiptEmail job.

Please trace each route and tell me:
1. Complete middleware chain for each route
2. What controller and method handles it
3. What services get called and what they do
4. Exact database queries that run
5. Any events that fire and their listeners
6. What the HTTP response looks like
7. Authorization/permission checks
8. Performance issues or N+1 query problems
