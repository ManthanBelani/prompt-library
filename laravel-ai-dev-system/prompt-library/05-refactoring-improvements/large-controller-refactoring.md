# Large Controller Refactoring

## What This Does
Breaks down a fat controller by extracting business logic into a dedicated service layer, keeping the controller focused purely on HTTP concerns. Identifies where to use FormRequests for validation and where to fire events for decoupled side effects.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I've got a controller that's grown too big and does too much. Here's the code:

```php
[[EXAMPLE: entire controller class here, maybe 100+ lines]]
```

The controller [[EXAMPLE: describe what it does - e.g. "handles order creation, calculates totals, updates inventory, sends email confirmation, logs to analytics"]]

We [[EXAMPLE: describe what services/models already exist - e.g. "already have an Order model, a ProductService for inventory, and a NotificationService"]]

I'd like you to:
1. Extract the business logic into a service class (or refactor an existing one)
2. Create a FormRequest for validation
3. Keep the controller thin — just HTTP in/out
4. Identify any side effects (emails, notifications, logging) that should be fired as events instead of called directly
5. Show me the new controller, service, FormRequest, and any events

---

## Quick Example

> I've got an OrderController that handles orders but it's doing way too much. Validation, price calculation, inventory updates, email sending — all in one place. Let me refactor it into a proper service layer.

```php
I have this OrderController that needs refactoring:

<?php

namespace App\Http\Controllers;

use App\Models\Order;
use App\Models\Product;
use Illuminate\Http\Request;

class OrderController extends Controller
{
    public function store(Request $request)
    {
        // Validation mixed in
        $validated = $request->validate([
            'customer_email' => 'required|email',
            'items' => 'required|array',
            'items.*.product_id' => 'required|exists:products,id',
            'items.*.quantity' => 'required|integer|min:1',
        ]);

        // Business logic: calculate totals
        $total = 0;
        $lineItems = [];
        foreach ($validated['items'] as $item) {
            $product = Product::find($item['product_id']);
            $lineItems[] = [
                'product_id' => $product->id,
                'quantity' => $item['quantity'],
                'price' => $product->price,
                'subtotal' => $product->price * $item['quantity'],
            ];
            $total += $product->price * $item['quantity'];
        }

        // Inventory update mixed in
        foreach ($lineItems as $line) {
            $product = Product::find($line['product_id']);
            $product->stock -= $line['quantity'];
            $product->save();
        }

        // Order creation
        $order = Order::create([
            'customer_email' => $validated['customer_email'],
            'total' => $total,
            'status' => 'pending',
        ]);

        // Side effects hardcoded
        foreach ($lineItems as $line) {
            $order->items()->create([
                'product_id' => $line['product_id'],
                'quantity' => $line['quantity'],
                'price' => $line['price'],
            ]);
        }

        \Mail::send('emails.order_confirmation', ['order' => $order], function ($m) use ($validated) {
            $m->to($validated['customer_email']);
        });

        \Log::info('Order created', ['order_id' => $order->id]);

        return response()->json(['order' => $order], 201);
    }
}

?>
```

We already have Order and Product models. We'd like to use events for the email and logging so they're decoupled. Split this into a proper controller + service + FormRequest pattern.
```
