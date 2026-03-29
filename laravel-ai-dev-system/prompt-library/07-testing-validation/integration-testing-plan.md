# Integration Testing Plan

## What This Does
Designs integration tests that verify multiple components working together — services with repositories, events with listeners, jobs with queues. Catches integration bugs and data flow issues that unit tests miss.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I want to write integration tests for a multi-step operation. Here's the situation:

The operation being tested:

[[EXAMPLE: describe a complete workflow - e.g. "User places order: validate items, check inventory, charge payment, decrement stock, send confirmation email, dispatch analytics event"]]

Components involved:

[[EXAMPLE: list the services/classes that work together - e.g. "OrderService, PaymentService, InventoryService, OrderRepository, PaymentGateway, NotificationService"]]

Data flow:

[[EXAMPLE: describe how data flows between components - e.g. "OrderService calls PaymentService to charge → calls InventoryService to decrement stock → dispatches OrderCompletedEvent → listener sends email"]]

Failure scenarios:

[[EXAMPLE: describe what could go wrong - e.g. "payment fails after inventory decremented", "email service down", "race condition on inventory", "database transaction isolation"]]

Side effects:

[[EXAMPLE: describe what should happen - e.g. "order record created", "payment recorded", "inventory updated", "email sent", "analytics event logged", "notification created"]]

Current issues:

[[EXAMPLE: describe problems you suspect - e.g. "sometimes inventory gets out of sync", "unclear if emails are being sent", "don't know if events fire correctly", "partial failures leave data inconsistent"]]

Please:
1. Design integration tests for the complete workflow
2. Test that all components work together correctly
3. Test data flows properly between services
4. Verify side effects (emails, events, jobs) all happen
5. Test failure scenarios and recovery
6. Verify database state after operations
7. Test that transactions keep data consistent

---

## Quick Example

> I have an order processing workflow. It validates items, charges payment, decrements inventory, sends email, and logs to analytics. Need integration tests to verify all these work together correctly.

```
Order Processing Workflow:
1. OrderService.process(items, customer, payment_method)
2. Validates items exist and are in stock
3. Calls PaymentService.charge() to process payment
4. On success, calls InventoryService.decrement()
5. Dispatches OrderCompletedEvent
6. Listener sends confirmation email
7. Analytics listener logs event

Components:
- OrderService (orchestrates)
- PaymentService (charges via Stripe)
- InventoryService (updates stock)
- OrderRepository (saves to DB)
- NotificationService (sends email)

Potential Issues:
- If payment fails, don't decrement inventory
- If inventory fails after payment, should rollback payment
- Email might not send (external service)
- Analytics must not block happy path
- Concurrent orders might over-decrement inventory

Tests Needed:
- Happy path: order created, payment charged, inventory decremented, email sent
- Payment failure: order not created, inventory not touched, no email
- Inventory failure: payment charged, but no inventory change, transaction rolled back
- Email failure: order still completes, email logged as failed
- Race condition: two concurrent orders, inventory stays correct
- Duplicate orders: prevent charging twice
```
