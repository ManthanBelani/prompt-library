# Unit Testing Strategy

## What This Does
Helps you write fast, focused unit tests for services, actions, and business logic. Tests verify behavior in isolation without databases or external services, catching bugs early and providing confidence when refactoring.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I want to write unit tests for a piece of business logic. Here's what I need to test:

The code I want to test:

```php
[[EXAMPLE: paste the class or method you want to unit test]]
```

What it's supposed to do:

[[EXAMPLE: describe the functionality in plain English - e.g. "processes a payment, validates the amount is positive, calls the payment API, updates the order status"]]

Dependencies it needs:

[[EXAMPLE: describe what this code depends on - e.g. "PaymentGateway (external API), OrderRepository, Logger"]]

Edge cases I care about:

[[EXAMPLE: list scenarios to test - e.g. "zero amount", "negative amount", "payment failure", "API timeout", "duplicate payment"]]

What should NOT happen:

[[EXAMPLE: describe incorrect behavior to prevent - e.g. "should not charge twice if called twice", "should not update order if payment fails", "should handle API failures gracefully"]]

Please:
1. Design unit tests using Arrange-Act-Assert pattern
2. Show what to mock (external services) vs test as-is (calculations)
3. Test the happy path and all edge cases
4. Show how to test exceptions and error conditions
5. Make tests clear and easy to understand
6. Show how to verify the code doesn't do what it shouldn't

---

## Quick Example

> I have a PaymentService that processes payments. It validates amounts, calls Stripe API, updates the order. I want comprehensive unit tests that verify correct behavior and catch bugs.

```php
<?php

namespace App\Services;

use App\Models\Order;
use App\Exceptions\InvalidPaymentException;

class PaymentService
{
    public function __construct(
        private PaymentGateway $gateway,
        private OrderRepository $orders,
    ) {}

    public function process(Order $order, PaymentMethod $method): void
    {
        if ($order->total <= 0) {
            throw new InvalidPaymentException("Order total must be positive");
        }

        try {
            $result = $this->gateway->charge(
                amount: $order->total,
                method: $method,
            );

            $order->update([
                'payment_id' => $result->id,
                'status' => 'paid',
            ]);
        } catch (PaymentGatewayException $e) {
            throw new InvalidPaymentException(
                "Payment failed: {$e->getMessage()}"
            );
        }
    }
}

?>
```

Write comprehensive unit tests that verify:
- Happy path: valid order processes successfully
- Edge cases: zero amount, negative amount, decimal precision
- Exceptions: payment gateway failure, invalid payment method
- State: order is updated correctly, payment ID is stored
- Side effects: never charges twice, doesn't update order if charge fails
```
