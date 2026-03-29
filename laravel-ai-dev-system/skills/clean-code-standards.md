# Clean Code Standards

> This document defines the clean code standards AI must apply when reviewing, writing, or refactoring Laravel PHP code. AI must produce code that is readable, maintainable, and professional — as a senior engineer would write for a production codebase.

---

## Core Principles

- **Readability First**: Code is read more than it is written. Every name, structure, and comment must serve the reader.
- **Single Responsibility**: Every class and method does one thing. If you need "and" to describe a method, it does too much.
- **DRY (Don't Repeat Yourself)**: Extract repeated logic into reusable methods, traits, or services.
- **YAGNI (You Aren't Gonna Need It)**: Do not build abstractions or features that are not needed today.
- **KISS (Keep It Simple)**: Favor the simplest solution that works correctly and is readable.

---

## Naming Conventions

### Classes
- PascalCase: `UserService`, `OrderController`, `InvoiceRepository`
- Names must be nouns describing what the class represents
- Avoid generic names: never `Manager`, `Handler`, `Helper` without a domain prefix

### Methods
- camelCase: `createUser()`, `sendWelcomeEmail()`, `calculateTotalAmount()`
- Names must be verbs or verb phrases
- Boolean methods: prefix with `is`, `has`, `can`: `isActive()`, `hasPermission()`, `canPublish()`
- Avoid abbreviations: `getUsrNm()` → `getUsername()`

### Variables
- camelCase: `$userEmail`, `$orderTotal`, `$invoiceItems`
- Names must be descriptive: `$u` → `$user`, `$d` → `$createdAt`
- Collections should be plural: `$users`, `$orders`, `$lineItems`

### Constants and Enums
- SCREAMING_SNAKE_CASE for constants: `MAX_RETRY_ATTEMPTS`, `DEFAULT_TIMEOUT`
- PascalCase for PHP 8.1+ Enums: `OrderStatus::Pending`, `UserRole::Admin`

---

## Method Design Rules

### Length
- Methods must not exceed 20 lines as a general rule
- If a method grows beyond this, extract sub-methods with clear names
- One level of abstraction per method — do not mix high-level and low-level logic

### Parameters
- Maximum 3–4 parameters per method
- If more are needed, group into a DTO, array, or value object
- Never use boolean flags as parameters: `sendEmail($user, true)` → create two explicit methods

### Return Types
- Always declare return types in PHP 8+
- Return early to avoid deep nesting — guard clauses pattern:
  ```php
  // Bad
  public function process(Order $order): void {
      if ($order->isPaid()) {
          if ($order->hasItems()) {
              // ... logic
          }
      }
  }

  // Good
  public function process(Order $order): void {
      if (! $order->isPaid()) return;
      if (! $order->hasItems()) return;
      // ... logic
  }
  ```

---

## Class Design Rules

- Maximum ~200 lines per class (services can be longer if well-organized)
- Constructor injection only — avoid service locator pattern (`app()->make()`) inside classes
- Avoid static methods except for factories or truly stateless utilities
- Prefer `final` classes for services and value objects that should not be extended
- Use interfaces for services that may have multiple implementations

---

## Comments and Documentation

### When to Comment
- Comment the **why**, never the **what** — code shows what, comments explain unexpected decisions
- Document public API methods with PHPDoc blocks when used by other developers
- Avoid comments that simply restate the code: `// increment counter` above `$counter++`

### PHPDoc Standard
```php
/**
 * Calculate the total invoice amount including applicable taxes.
 *
 * @param  Invoice  $invoice
 * @param  bool     $includeTax  Whether to apply tax calculation
 * @return float    Total amount in the invoice's base currency
 */
public function calculateTotal(Invoice $invoice, bool $includeTax = true): float
```

---

## Laravel-Specific Clean Code Rules

### Eloquent
- Use named scopes for reusable query filters: `scopeActive()`, `scopeByTenant()`
- Cast attributes in the model's `$casts` array — never manually cast in business logic
- Use `withCount`, `with`, and `loadMissing` to prevent N+1 queries
- Define relationships explicitly with return types

### Blade Templates
- No PHP logic in Blade beyond simple conditionals and loops
- Extract repeated Blade sections into components or partials
- Use named slots and `@props` for reusable components

### Collections
- Use Laravel Collection methods: `map`, `filter`, `reduce`, `groupBy`, `pluck`
- Avoid `foreach` loops when a collection method expresses intent more clearly
- Chain collection methods for readability — break into variables if the chain exceeds 4–5 methods

### Configuration
- Never use `env()` outside of `config/` files
- Group related config values under a single key: `config('billing.stripe.key')`

---

## Code Smell Detection

AI must flag the following as code smells and suggest refactoring:

| Smell | Description |
|-------|-------------|
| God Class | A class that knows too much or does too much |
| Long Method | Any method over ~30 lines |
| Feature Envy | A method that uses more data from another class than its own |
| Data Clumps | Groups of data that always appear together (should be a DTO/object) |
| Magic Numbers | Raw numeric or string literals without named constants |
| Shotgun Surgery | A change requires edits in many unrelated places |
| Primitive Obsession | Using raw strings/ints where value objects would clarify intent |
| Duplicate Code | Same logic repeated in two or more places |

---

## AI Behavior Rules for Clean Code Tasks

1. Always produce typed PHP 8.1+ code with strict types where appropriate
2. Never return `array` when a DTO or Resource would be clearer
3. Flag `dd()`, `var_dump()`, `dump()` and remove them in reviewed code
4. Never leave commented-out code in proposed solutions
5. Propose meaningful variable names — never single letters except in tight loops
6. Use Laravel helpers and facades idiomatically — do not reinvent built-in functionality
7. When refactoring, preserve existing behavior exactly unless explicitly asked to change it
