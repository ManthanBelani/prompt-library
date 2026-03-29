# API Design Principles

> This document defines the RESTful API design standards AI must follow when designing, implementing, or reviewing Laravel API endpoints. APIs must be consistent, predictable, secure, and developer-friendly.

---

## Core Philosophy

- **Consistency is king**: Every endpoint in the API must behave predictably. Same response shape, same error format, same conventions throughout.
- **Design for the consumer**: The API exists to serve clients (frontend, mobile, third-party). Design from the consumer's perspective, not the database's.
- **Stateless by default**: Every request must be self-contained. No server-side session state.
- **Version everything**: Never break existing clients. Version the API from day one.

---

## URL Design Standards

### RESTful Resource Naming
- Use lowercase, hyphenated nouns in plural: `/api/v1/orders`, `/api/v1/order-items`
- Nest resources to express ownership (max 2 levels deep):
  - `/api/v1/users/{user}/orders`
  - `/api/v1/orders/{order}/items`
- Never use verbs in URLs: `/api/v1/createOrder` → `/api/v1/orders` (POST)
- Actions that don't map to CRUD: use noun-based sub-resources:
  - `/api/v1/orders/{order}/cancellation` (POST to cancel)
  - `/api/v1/invoices/{invoice}/payment` (POST to pay)

### HTTP Method Usage
| Method | Purpose | Idempotent |
|--------|---------|------------|
| GET | Retrieve resource(s) | Yes |
| POST | Create a new resource | No |
| PUT | Replace an entire resource | Yes |
| PATCH | Partially update a resource | Yes |
| DELETE | Remove a resource | Yes |

---

## Versioning Strategy

All APIs must be versioned from the first release:

```
/api/v1/users
/api/v1/orders
/api/v2/users     // Breaking changes go in a new version
```

Versioning in Laravel route groups:
```php
Route::prefix('api/v1')->middleware(['api', 'auth:sanctum'])->group(function () {
    Route::apiResource('orders', OrderController::class);
    Route::apiResource('users', UserController::class);
});
```

---

## Response Envelope Standard

Every API response must use a consistent envelope:

### Success Response
```json
{
    "success": true,
    "message": "Order created successfully.",
    "data": {
        "id": 1,
        "reference": "ORD-2024-001",
        "status": "pending",
        "total_amount": "149.99",
        "currency": "USD",
        "created_at": "2024-01-15T10:30:00Z"
    }
}
```

### Paginated Response
```json
{
    "success": true,
    "message": null,
    "data": [...],
    "meta": {
        "current_page": 1,
        "last_page": 10,
        "per_page": 15,
        "total": 148
    },
    "links": {
        "first": "https://api.example.com/api/v1/orders?page=1",
        "last": "https://api.example.com/api/v1/orders?page=10",
        "prev": null,
        "next": "https://api.example.com/api/v1/orders?page=2"
    }
}
```

### Error Response
```json
{
    "success": false,
    "message": "Validation failed.",
    "errors": {
        "email": ["The email field is required."],
        "amount": ["The amount must be greater than 0."]
    }
}
```

---

## HTTP Status Codes

| Code | When to Use |
|------|------------|
| 200 | Successful GET, PATCH, PUT |
| 201 | Successful POST (resource created) |
| 204 | Successful DELETE (no content) |
| 400 | Bad request (malformed input, business logic error) |
| 401 | Unauthenticated (no valid token) |
| 403 | Unauthorized (authenticated but lacks permission) |
| 404 | Resource not found |
| 409 | Conflict (e.g., duplicate entry, state conflict) |
| 422 | Validation failed |
| 429 | Too many requests (rate limited) |
| 500 | Internal server error |
| 503 | Service unavailable (maintenance mode) |

---

## Authentication and Authorization

### Sanctum (Recommended for SPA and Mobile)
```php
Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('orders', OrderController::class);
});
```

### API Key Authentication (for third-party integrations)
- Store API keys hashed in the database
- Validate via middleware — never in controllers
- Always log API key usage for auditing

### Authorization (Policies)
```php
// Controller — never inline authorization logic
public function update(UpdateOrderRequest $request, Order $order): JsonResponse
{
    $this->authorize('update', $order);  // Uses OrderPolicy
    // ...
}
```

---

## Rate Limiting

```php
// routes/api.php
Route::middleware(['throttle:api'])->group(function () {
    // ...
});
```

Custom rate limiter in `AppServiceProvider`:
```php
RateLimiter::for('api', function (Request $request) {
    return $request->user()
        ? Limit::perMinute(60)->by($request->user()->id)
        : Limit::perMinute(10)->by($request->ip());
});
```

---

## API Resources (Response Formatting)

Never return raw Eloquent models. Always use API Resources:

```php
class OrderResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id'           => $this->id,
            'reference'    => $this->reference,
            'status'       => $this->status,
            'total_amount' => number_format($this->total_amount, 2),
            'currency'     => $this->currency,
            'user'         => new UserResource($this->whenLoaded('user')),
            'items'        => OrderItemResource::collection($this->whenLoaded('items')),
            'created_at'   => $this->created_at->toISOString(),
        ];
    }
}
```

### `whenLoaded` Rule
- Always use `$this->whenLoaded()` for relationships in resources
- Never load relationships inside resources — load them in the controller

---

## FormRequest Validation

```php
class StoreOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Order::class);
    }

    public function rules(): array
    {
        return [
            'items'              => ['required', 'array', 'min:1'],
            'items.*.product_id' => ['required', 'integer', 'exists:products,id'],
            'items.*.quantity'   => ['required', 'integer', 'min:1'],
            'currency'           => ['sometimes', 'string', 'size:3'],
            'notes'              => ['nullable', 'string', 'max:1000'],
        ];
    }

    public function messages(): array
    {
        return [
            'items.required' => 'An order must contain at least one item.',
        ];
    }
}
```

---

## API Filtering, Sorting, and Searching

Use a consistent query parameter convention:
```
GET /api/v1/orders?status=pending&sort=created_at&direction=desc&per_page=15
GET /api/v1/users?search=john&role=admin&page=2
```

Implement using Spatie Query Builder or a custom filter class — never in the controller directly.

---

## AI Behavior Rules for API Design

1. Always propose versioned routes
2. Always use API Resources — never raw `->toArray()` or `->toJson()`
3. Always use FormRequest for validation — never `$request->validate()` in controllers
4. Always use Policy classes for authorization
5. Apply rate limiting to every API route group
6. Return appropriate HTTP status codes — never always return 200
7. Design resources with `whenLoaded` for all relationship fields
8. Flag any endpoint that returns unbounded collections without pagination
