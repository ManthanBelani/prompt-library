# Service Layer Refactoring

## What This Does
Takes an oversized service class that's trying to do too much, identifies its distinct responsibilities, and splits it into multiple focused services. Each service has a single clear job, making the code easier to test, understand, and modify.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

My service class has grown too large and is handling too many different concerns. I need to split it into focused services.

Here's my service:

[[EXAMPLE: paste entire service class or describe it - e.g. "OrderService - 500+ lines, 20 public methods covering order operations, payment processing, inventory management, and shipping"]]

The methods and their responsibilities are:

[[EXAMPLE: list what each method does - e.g. "createOrder, processPayment, chargeCard, checkInventory, reserveItems, createShipment, calculateTax, sendConfirmation, etc."]]

It's used by:

[[EXAMPLE: list all the places that call it - e.g. "OrderController, OrderJob queue, ScheduledCommand, AdminPanel"]]

The main problem is:

[[EXAMPLE: describe the pain - e.g. "I can't unit test payment without mocking inventory. I can't refactor shipping without touching payment code. Dependencies are tangled."]]

Please:
1. Identify the natural responsibility boundaries
2. Design how to split this into 3-5 focused services
3. Show me the new services and their public methods
4. Show how OrderController and other callers should change
5. Show how the services should depend on each other

---

## Quick Example

> I've got a massive OrderService handling order creation, payments, inventory, and shipping. Let me split it into focused services.

```php
<?php

// CURRENT PROBLEM: OrderService is 600 lines with 18 methods

namespace App\Services;

class OrderService
{
    // Order operations
    public function createOrder(User $user, array $items) { /* 30 lines */ }
    public function updateOrder(Order $order, array $items) { /* 20 lines */ }
    public function deleteOrder(Order $order) { /* 15 lines */ }

    // Payment operations
    public function processPayment(Order $order, PaymentMethod $method) { /* 40 lines */ }
    public function refundPayment(Payment $payment) { /* 20 lines */ }
    public function chargeCard(PaymentMethod $method, float $amount) { /* 35 lines */ }
    public function calculateOrderTotal(Order $order) { /* 25 lines */ }
    public function calculateTax(User $user, float $amount) { /* 15 lines */ }

    // Inventory operations
    public function checkInventory($items) { /* 20 lines */ }
    public function reserveInventory(Order $order) { /* 25 lines */ }
    public function releaseInventory(Order $order) { /* 20 lines */ }

    // Shipping operations
    public function createShipment(Order $order) { /* 25 lines */ }
    public function updateShipment(Shipment $shipment, array $data) { /* 20 lines */ }
    public function cancelShipment(Shipment $shipment) { /* 15 lines */ }

    // Notifications
    public function sendOrderConfirmation(Order $order) { /* 15 lines */ }
    public function sendPaymentReceipt(Payment $payment) { /* 15 lines */ }
    public function sendShipmentNotification(Shipment $shipment) { /* 15 lines */ }
}

?>
```

This is called from OrderController, OrderJob, and other places. The problem is each service concern is tangled with the others. I can't test payment without mocking inventory logic. Help me split this into focused services.
```
