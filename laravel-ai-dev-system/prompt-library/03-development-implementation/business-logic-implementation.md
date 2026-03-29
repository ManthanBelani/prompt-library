# Business Logic Implementation

## What This Does
AI implements complex business logic inside a proper Laravel Service class. This is where you put the "smarts" of your app — rules, calculations, side effects, all wrapped in clean, testable code.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need a service class to handle complex business logic. Here's what I need:

**Service name:** [[EXAMPLE: OrderProcessingService]]

**What it does:** [[EXAMPLE: Processes a customer order: validates all items are in stock, reserves inventory, calculates shipping cost based on address, applies tax rules, creates the order in the database, records payment, and triggers side effects like sending confirmation email, creating shipping label, and notifying the warehouse.]]

**Inputs (parameters):** [[EXAMPLE: Cart object containing items with quantities, Customer object, delivery address with zip code, payment method (credit card or account credit)]]

**Outputs (return value):** [[EXAMPLE: Returns the created Order object with all relationships loaded, or throws OrderProcessingException with a specific message on any failure]]

**Business rules and conditions:** [[EXAMPLE:
- All items must be in stock before creating the order
- Inventory is immediately reserved once validated
- Shipping calculated via ShippingService based on weight and zip code
- Tax calculated via TaxService based on delivery address
- Payment must succeed before order is created
- If payment fails, reserved inventory is released
- Orders under $50 have flat $5 shipping, over $100 is free
- High-value orders over $10k require manual review and are marked pending_review
]]

**Side effects:** [[EXAMPLE: Send order confirmation email, dispatch OrderCreated event, trigger SendOrderConfirmationEmail job, create ShippingLabel record, post to warehouse queue, update customer loyalty points]]

**Error handling:** [[EXAMPLE: Throw OutOfStockException if any item unavailable, PaymentFailedException if payment fails, InvalidAddressException if zip code invalid, OrderProcessingException for other errors]]

Generate the complete Service class with __construct() with dependency injection, process() main method with all logic, private helper methods for calculations, proper exception handling, and full type hints and docblocks.

---

## Quick Example
> Here is a fully filled-in version of the prompt above with all [[EXAMPLE]] parts replaced by realistic values.

I need a service class to handle complex business logic. Here's what I need:

**Service name:** OrderProcessingService

**What it does:** Processes a customer order: validates all items are in stock, reserves inventory, calculates shipping cost based on address, applies tax rules, creates the order in the database, records payment, and triggers side effects like sending confirmation email, creating shipping label, and notifying the warehouse.

**Inputs (parameters):** Cart object containing items with quantities, Customer object, delivery address with zip code, payment method (credit card or account credit)

**Outputs (return value):** Returns the created Order object with all relationships loaded, or throws OrderProcessingException with a specific message on any failure

**Business rules and conditions:**
- All items must be in stock before creating the order
- Inventory is immediately reserved once validated
- Shipping calculated via ShippingService based on weight and zip code
- Tax calculated via TaxService based on delivery address
- Payment must succeed before order is created
- If payment fails, reserved inventory is released
- Orders under $50 have flat $5 shipping, over $100 is free
- High-value orders over $10k require manual review and are marked pending_review

**Side effects:** Send order confirmation email, dispatch OrderCreated event, trigger SendOrderConfirmationEmail job, create ShippingLabel record, post to warehouse queue, update customer loyalty points

**Error handling:** Throw OutOfStockException if any item unavailable, PaymentFailedException if payment fails, InvalidAddressException if zip code invalid, OrderProcessingException for other errors

Generate the complete Service class with __construct() with dependency injection, process() main method with all logic, private helper methods for calculations, proper exception handling, and full type hints and docblocks.
