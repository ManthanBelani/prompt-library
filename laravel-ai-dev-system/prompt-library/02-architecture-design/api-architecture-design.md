# API Architecture Design

## What This Does
AI designs a complete, production-ready API — versioning, endpoints, authentication, rate limiting, pagination, error handling, all planned out.

## How To Use
Copy the prompt below, describe what your API needs to do and who uses it, then paste it to your AI.

---

## Prompt

Design a production-ready API architecture for my project.

**What the API is for**
[[EXAMPLE: E-commerce platform. Clients: web frontend (Vue), iOS app, Android app, third-party integrations.]]

**Core resources**
[[EXAMPLE: Products, Categories, Orders, Users, Cart, Payments. Expect 1000s of products, 100s of orders/day.]]

**Key operations**
[[EXAMPLE:
- Browse products with filtering, search, pagination
- Manage cart (add/remove items)
- Create/track orders
- Process payments
- View order history
]]

**Who consumes the API**
[[EXAMPLE: SPA frontend, native mobile apps, partner integrations. All need authentication.]]

**Scale expectations**
[[EXAMPLE: Expecting 10K users, 1M products eventually. Want it ready to scale.]]

**Authentication method**
[[EXAMPLE: Token-based (login gets bearer token). Mobile apps need refresh tokens. Webhooks use secret signatures.]]

**Special needs**
[[EXAMPLE: Need webhook support for payment events. Want response caching. Need admin endpoints for internal dashboards.]]

Please design:
1. API versioning strategy
2. All resource endpoints (CRUD + custom actions)
3. Request and response structure/format
4. Authentication and authorization approach
5. Rate limiting strategy
6. Pagination approach
7. Filtering and search syntax
8. Error response format
9. HTTP status codes used
10. Complete endpoint documentation

---

## Quick Example

Design a production-ready API architecture for my project.

**What the API is for**
E-commerce platform. Clients: web frontend (Vue), iOS app, Android app, third-party integrations.

**Core resources**
Products, Categories, Orders, Users, Cart, Payments. Expect 1000s of products, 100s of orders/day.

**Key operations**
- Browse products with filtering, search, pagination
- Manage cart (add/remove items)
- Create/track orders
- Process payments
- View order history

**Who consumes the API**
SPA frontend, native mobile apps, partner integrations. All need authentication.

**Scale expectations**
Expecting 10K users, 1M products eventually. Want it ready to scale.

**Authentication method**
Token-based (login gets bearer token). Mobile apps need refresh tokens. Webhooks use secret signatures.

**Special needs**
Need webhook support for payment events. Want response caching. Need admin endpoints for internal dashboards.

Please design:
1. API versioning strategy
2. All resource endpoints (CRUD + custom actions)
3. Request and response structure/format
4. Authentication and authorization approach
5. Rate limiting strategy
6. Pagination approach
7. Filtering and search syntax
8. Error response format
9. HTTP status codes used
10. Complete endpoint documentation
