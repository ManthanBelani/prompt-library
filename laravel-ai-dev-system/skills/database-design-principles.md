# Database Design Principles

> This document defines the database design principles AI must apply when designing schemas, writing migrations, optimizing queries, or reviewing Eloquent models in Laravel applications.

---

## Core Philosophy

- **Design for reads**: Most applications read data far more than they write. Design indexes and schema to optimize common query patterns.
- **Normalize first, denormalize deliberately**: Start with properly normalized schema. Denormalize only when there is a measurable performance need.
- **Data integrity at the database level**: Enforce constraints (foreign keys, unique, not null) in the database, not only in application code.
- **Migrations are the source of truth**: Every schema change must go through a Laravel migration. Never manually alter production databases.

---

## Table Design Standards

### Required Columns on Every Table
```php
$table->id();                  // bigint unsigned auto-increment primary key
$table->timestamps();          // created_at, updated_at
```

### Soft Deletes (when applicable)
```php
$table->softDeletes();         // deleted_at — for audit trails and recoverable data
```

### Naming Conventions
- Table names: lowercase `snake_case`, plural: `users`, `order_items`, `invoice_line_items`
- Column names: lowercase `snake_case`: `first_name`, `created_by_user_id`
- Foreign keys: `{referenced_table_singular}_id`: `user_id`, `order_id`, `invoice_id`
- Boolean columns: prefix with `is_` or `has_`: `is_active`, `has_verified_email`
- Timestamp columns: suffix with `_at`: `published_at`, `verified_at`, `cancelled_at`
- Enum-like status columns: use `status` or descriptive name: `order_status`, `payment_status`

---

## Migration Best Practices

```php
Schema::create('orders', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->foreignId('shipping_address_id')->nullable()->constrained('addresses');
    $table->string('reference', 20)->unique();
    $table->enum('status', ['pending', 'processing', 'shipped', 'delivered', 'cancelled'])
          ->default('pending');
    $table->decimal('subtotal', 10, 2)->unsigned();
    $table->decimal('tax_amount', 10, 2)->unsigned()->default(0.00);
    $table->decimal('total_amount', 10, 2)->unsigned();
    $table->string('currency', 3)->default('USD');
    $table->text('notes')->nullable();
    $table->timestamp('shipped_at')->nullable();
    $table->timestamps();
    $table->softDeletes();

    // Indexes
    $table->index('status');
    $table->index('created_at');
    $table->index(['user_id', 'status']);         // Composite index for common filter
    $table->index(['user_id', 'created_at']);     // Composite index for user order history
});
```

### Migration Rules
- One migration = one logical change (do not combine unrelated changes)
- Always define foreign key constraints
- Set `nullable()` explicitly only when NULL has business meaning
- Use `unsignedBigInteger` or `foreignId` for all foreign keys
- Add indexes at migration time, not as an afterthought
- Never modify an existing migration that has been run in production — create a new one

---

## Indexing Strategy

### When to Add Indexes
- All foreign key columns
- All columns used in `WHERE` clauses of frequent queries
- All columns used in `ORDER BY` for paginated results
- Columns used in `GROUP BY`

### Composite Index Rules
- Column order matters: place the most selective column first
- `WHERE user_id = ? AND status = ?` → index on `(user_id, status)`
- A composite index on `(A, B)` can serve queries filtering on `A` alone, but not `B` alone

### What NOT to Index
- Columns with very low cardinality (boolean, 2–3 status values on small tables)
- Columns that are almost never queried
- Every column "just in case" — indexes cost write performance

---

## Eloquent Model Standards

```php
<?php

declare(strict_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\SoftDeletes;

class Order extends Model
{
    use SoftDeletes;

    protected $fillable = [
        'user_id', 'reference', 'status', 'subtotal',
        'tax_amount', 'total_amount', 'currency', 'notes',
    ];

    protected $casts = [
        'subtotal'     => 'decimal:2',
        'tax_amount'   => 'decimal:2',
        'total_amount' => 'decimal:2',
        'shipped_at'   => 'datetime',
        'status'       => OrderStatus::class,  // PHP 8.1 Enum cast
    ];

    protected $hidden = ['deleted_at'];

    // Relationships
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    public function items(): HasMany
    {
        return $this->hasMany(OrderItem::class);
    }

    // Scopes
    public function scopeForUser(Builder $query, int $userId): Builder
    {
        return $query->where('user_id', $userId);
    }

    public function scopeStatus(Builder $query, string $status): Builder
    {
        return $query->where('status', $status);
    }
}
```

### Model Rules
- Always define `$fillable` or `$guarded` — never leave both empty
- Always define `$casts` for dates, decimals, booleans, and enums
- Always type-hint relationship methods
- Use named scopes for reusable filters — not raw queries in controllers
- Avoid model events (`creating`, `updated`) for business logic — use Observers or explicit Service calls instead

---

## Query Optimization Rules

### N+1 Prevention
```php
// Bad — N+1 query
$orders = Order::all();
foreach ($orders as $order) {
    echo $order->user->name; // Query per iteration
}

// Good — eager loading
$orders = Order::with(['user', 'items.product'])->get();
```

### Pagination
- Always paginate large result sets — never `->get()` on unbounded collections
- Use `->cursorPaginate()` for high-performance infinite scroll
- Use `->simplePaginate()` when total count is not needed

### Select Only What You Need
```php
User::select(['id', 'name', 'email'])->where('is_active', true)->get();
```

### Use `chunk` and `lazy` for Large Datasets
```php
Order::where('status', 'pending')->chunk(200, function ($orders) {
    foreach ($orders as $order) {
        ProcessOrder::dispatch($order);
    }
});
```

---

## Transaction Management

```php
DB::transaction(function () use ($data) {
    $order = Order::create($data['order']);
    foreach ($data['items'] as $item) {
        $order->items()->create($item);
    }
    $order->user->decrement('credit_balance', $order->total_amount);
    OrderPlaced::dispatch($order);
});
```

- Wrap all multi-step write operations in transactions
- Keep transactions as short as possible — do not include external API calls inside DB transactions
- Use `DB::beginTransaction()`, `DB::commit()`, `DB::rollBack()` manually for complex conditional flows

---

## AI Behavior Rules for Database Tasks

1. Always propose indexes alongside schema changes
2. Flag any relationship that could produce N+1 queries and suggest eager loading
3. Recommend transactions for any multi-step write operations
4. Never suggest `DB::statement('ALTER TABLE...')` in migrations — use Schema Builder methods
5. Always cast monetary values as `decimal:2` — never `float`
6. Flag soft-delete implications: queries must use `withTrashed()` when soft-deleted records are intentionally needed
7. For large table migrations (millions of rows), recommend online schema change tools or batched updates
