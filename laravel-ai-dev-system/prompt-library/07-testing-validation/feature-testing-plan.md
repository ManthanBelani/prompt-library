# Feature Testing Plan

## What This Does
Creates comprehensive feature tests that verify complete user journeys — from HTTP request through controller, service layer, database changes, to response. Catches integration bugs that unit tests miss.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I want to write feature tests for a complete user workflow. Here's the situation:

The feature to test:

[[EXAMPLE: describe what users do - e.g. "User creates an order: fills form with items, selects delivery address, confirms payment"]]

User inputs:

[[EXAMPLE: describe what data the user provides - e.g. "product IDs, quantities, shipping address, payment method"]]

Expected outcome:

[[EXAMPLE: describe what should happen after success - e.g. "order created in database, confirmation email sent, user redirected to order detail page, order status is 'pending'"]]

Authorization:

[[EXAMPLE: describe who can do this - e.g. "any authenticated user, but only see own orders"]]

Edge cases to test:

[[EXAMPLE: list scenarios that could go wrong - e.g. "out of stock items", "invalid address", "payment declined", "duplicate order submitted twice", "unauthenticated user trying to order"]]

Side effects:

[[EXAMPLE: describe things that should happen - e.g. "confirmation email sent", "inventory decremented", "webhook to accounting system", "analytics event logged"]]

Endpoints involved:

[[EXAMPLE: describe the HTTP flow - e.g. "GET /orders/create → shows form, POST /orders → processes, GET /orders/{id} → shows detail"]]

Please:
1. Design feature tests covering happy path and all edge cases
2. Test both authenticated and unauthenticated access
3. Verify database state changed correctly
4. Verify side effects (emails, events, jobs) happened
5. Test validation failures (bad input, missing data)
6. Show how to structure tests cleanly
7. Include assertions to catch regressions

---

## Quick Example

> I need feature tests for the order creation workflow. User fills form with items, address, and payment. System should create order, send email, decrement inventory, and redirect to confirmation page.

```
Workflow to Test:
1. GET /orders/create → shows order form
2. User fills: items (product IDs + quantities), shipping address, payment method
3. POST /orders → process the order
4. Expected: Order created, inventory decremented, email sent, redirect to /orders/{id}

Test Cases Needed:
- Happy path: valid order creates successfully
- Validation failures: missing required fields, invalid address
- Authorization: unauthenticated user gets 401, sees login redirect
- Edge cases: out of stock items, decimal quantities, duplicate submission
- Side effects: confirmation email sent with correct details, inventory updated
- Not allowed: user can't order someone else's products with discount code

Endpoints:
- GET /orders/create (shows form)
- POST /orders (process order)
- GET /orders/{id} (show confirmation)
```
