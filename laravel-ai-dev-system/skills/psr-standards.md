# PSR Standards for Laravel Development

> This document defines the PHP-FIG PSR standards that AI must adhere to when generating, reviewing, or refactoring PHP and Laravel code. Compliance with PSR standards ensures consistency, interoperability, and professionalism across the codebase.

---

## PSR-1: Basic Coding Standard

### File Structure
- Files must use only `<?php` or `<?=` tags
- Files must use UTF-8 encoding without BOM
- Files must either declare symbols (classes, functions, constants) OR cause side effects — never both in the same file

### Naming
- Classes must use `PascalCase` (StudlyCaps): `UserController`, `OrderService`
- Constants must use `UPPER_CASE` with underscores: `MAX_LOGIN_ATTEMPTS`
- Methods must use `camelCase`: `getUserById()`, `calculateTotal()`

---

## PSR-2 / PSR-12: Extended Coding Style

PSR-12 supersedes PSR-2 and is the current standard for Laravel projects.

### Indentation and Line Length
- Use 4 spaces for indentation — never tabs
- Soft limit of 80 characters per line; hard limit of 120 characters
- Lines must not have trailing whitespace

### Namespace and Use Declarations
```php
<?php

declare(strict_types=1);

namespace App\Services\Billing;

use App\Models\Invoice;
use App\DTOs\InvoiceData;
use Illuminate\Support\Facades\DB;
```
- One blank line after `namespace`
- All `use` statements grouped together after `namespace`
- Alphabetically ordered `use` statements (enforced by Laravel Pint/PHP-CS-Fixer)

### Classes
```php
class InvoiceService
{
    public function __construct(
        private readonly InvoiceRepository $invoiceRepository,
        private readonly PaymentGateway $paymentGateway,
    ) {}

    public function generate(InvoiceData $data): Invoice
    {
        // ...
    }
}
```
- Opening brace on the same line as the class declaration (PSR-12)
- Method braces on new lines
- Visibility (`public`, `protected`, `private`) must be declared on all methods and properties

### Control Structures
```php
// PSR-12 compliant
if ($condition) {
    // ...
} elseif ($otherCondition) {
    // ...
} else {
    // ...
}

foreach ($items as $key => $value) {
    // ...
}

match ($status) {
    'active' => $this->activate(),
    'inactive' => $this->deactivate(),
    default => throw new InvalidStatusException($status),
};
```

---

## PSR-3: Logger Interface

- Always type-hint `Psr\Log\LoggerInterface` — never inject `Illuminate\Log\Logger` directly
- Use the correct log level:
  - `emergency`: System is unusable
  - `alert`: Action must be taken immediately
  - `critical`: Critical conditions (application component unavailable)
  - `error`: Runtime errors that do not require immediate action
  - `warning`: Exceptional occurrences that are not errors
  - `notice`: Normal but significant events
  - `info`: Interesting events (user login, SQL logs)
  - `debug`: Detailed debug information

```php
$this->logger->error('Payment failed', [
    'user_id'    => $user->id,
    'invoice_id' => $invoice->id,
    'gateway'    => $gateway->name(),
    'error'      => $e->getMessage(),
]);
```

---

## PSR-4: Autoloading Standard

- Namespace must map directly to directory structure
- `App\` namespace maps to `app/`
- `App\Services\Billing\InvoiceService` → `app/Services/Billing/InvoiceService.php`
- Module namespaces must be registered in `composer.json` autoload section
- Run `composer dump-autoload` after adding new namespaces

```json
"autoload": {
    "psr-4": {
        "App\\": "app/",
        "App\\Modules\\": "app/Modules/"
    }
}
```

---

## PSR-6 & PSR-16: Caching Interfaces

- Use `Psr\SimpleCache\CacheInterface` or `Psr\Cache\CacheItemPoolInterface` for cache abstraction in packages
- In application code, use `Illuminate\Contracts\Cache\Repository` (which implements PSR-6 via Laravel's implementation)
- Always define TTL explicitly — never rely on defaults silently

---

## PSR-7: HTTP Message Interface

- When writing middleware or HTTP clients, use PSR-7 `RequestInterface` and `ResponseInterface`
- Laravel's `Request` and `Response` are framework-specific — use PSR-7 only when building framework-agnostic packages

---

## PSR-11: Container Interface

- Bind interfaces to implementations in Service Providers, not inline
- Always inject dependencies through the constructor, resolving via PSR-11 container
- Avoid `app()` helper except in Service Providers or legacy code that cannot be refactored

---

## PHP 8.x Modern Standards (Enforced in All Generated Code)

AI must produce code using modern PHP features:

```php
// Typed properties (PHP 7.4+)
private string $name;
private ?Invoice $invoice = null;

// Constructor promotion (PHP 8.0+)
public function __construct(
    private readonly UserRepository $users,
    private readonly string $defaultCurrency = 'USD',
) {}

// Named arguments (PHP 8.0+)
$this->send(to: $user->email, subject: 'Invoice Ready', template: 'invoices.ready');

// Match expressions (PHP 8.0+)
$label = match($order->status) {
    'pending'   => 'Awaiting Payment',
    'paid'      => 'Paid',
    'cancelled' => 'Cancelled',
    default     => 'Unknown',
};

// Nullsafe operator (PHP 8.0+)
$country = $user->address?->country?->name;

// Enums (PHP 8.1+)
enum OrderStatus: string {
    case Pending   = 'pending';
    case Paid      = 'paid';
    case Cancelled = 'cancelled';
}

// Readonly properties (PHP 8.1+)
readonly class InvoiceData {
    public function __construct(
        public string $number,
        public float $amount,
        public Carbon $dueDate,
    ) {}
}

// Fibers (PHP 8.1+) — use when async-like patterns needed in long processes
```

---

## Laravel Pint (Code Style Enforcement)

All Laravel projects must use **Laravel Pint** for automated style enforcement:

```bash
# Check style
./vendor/bin/pint --test

# Fix style
./vendor/bin/pint
```

Recommended `pint.json`:
```json
{
    "preset": "laravel",
    "rules": {
        "ordered_imports": { "sort_algorithm": "alpha" },
        "no_unused_imports": true,
        "single_quote": true,
        "array_syntax": { "syntax": "short" }
    }
}
```

---

## AI Behavior Rules for PSR Compliance

1. All generated PHP code must be PSR-12 compliant
2. Always declare `declare(strict_types=1)` at the top of class files
3. Always declare return types and parameter types
4. Never generate code that mixes side effects and class declarations in the same file
5. Always use `readonly` for DTOs and value objects in PHP 8.1+
6. Always use constructor promotion for dependency injection
7. Flag any `var_dump`, `print_r`, or untyped code found in reviewed files
