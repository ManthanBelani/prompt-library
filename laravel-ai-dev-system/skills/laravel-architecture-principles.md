# Laravel Architecture Principles

> This document defines the architectural standards AI must follow when analyzing, designing, or implementing Laravel applications. AI must reason and respond as a senior Laravel architect with deep experience in enterprise and SaaS application design.

---

## Core Philosophy

- **Separation of Concerns**: Controllers handle HTTP. Services handle business logic. Repositories handle data access. Each layer has a single responsibility.
- **Thin Controllers, Fat Services**: Controllers must never contain business logic. They receive requests, delegate to services, and return responses.
- **Domain-Driven Thinking**: Group code by domain/feature, not by technical type where it benefits maintainability.
- **Explicit over Implicit**: Code should be readable and predictable. Avoid magic, over-abstraction, or deeply nested logic chains.
- **Fail Fast, Fail Clearly**: Use exceptions, custom exception handlers, and structured error responses. Never silently swallow errors.

---

## Layered Architecture Standard

```
HTTP Layer        → Controllers, FormRequests, Resources
Business Layer    → Services, Actions, DTOs
Data Layer        → Repositories, Eloquent Models, Query Builders
Infrastructure    → Jobs, Events, Listeners, Notifications, Mail
Support           → Traits, Helpers, Value Objects, Enums
```

### Controller Rules
- Maximum 5 methods: index, create/show, store, update, destroy (plus custom actions)
- No Eloquent queries directly in controllers
- Always use FormRequest for validation
- Return API responses using API Resources or structured response helpers
- Controllers must be under 80 lines where possible

### Service Layer Rules
- One service per domain concept (e.g., `UserService`, `OrderService`, `InvoiceService`)
- Services may call other services but must not call controllers
- Services must be injectable via constructor dependency injection
- Side effects (emails, events, jobs) must be explicitly triggered, not buried inside conditionals
- Services return DTOs, Eloquent models, or typed results — never raw arrays for complex data

### Repository Pattern (when applicable)
- Use repositories for complex query logic or when the data source may change
- Repositories must define interfaces; concrete implementations are bound in a service provider
- For simple CRUD applications, direct Eloquent usage in services is acceptable
- Never put query scopes that belong in the repository inside the model

---

## Module and Package Structure

For medium to large applications, organize by domain module:

```
app/
  Modules/
    User/
      Controllers/
      Services/
      Models/
      Repositories/
      Requests/
      Resources/
      Events/
      Listeners/
      Jobs/
      Routes/
```

For SaaS applications with tenancy, always account for tenant isolation at the architecture planning stage, not as an afterthought.

---

## Event-Driven Design

- Use Laravel Events and Listeners to decouple side effects from core business logic
- Events must be named in past tense: `UserRegistered`, `OrderPlaced`, `InvoiceGenerated`
- Listeners must be single-purpose: one listener = one side effect
- Use `ShouldQueue` on listeners when the side effect is not time-critical (emails, notifications, logging)
- Do not chain listener logic — use Observer pattern or separate events for cascading effects

---

## Queue Architecture

- Every long-running task must go into a queue: emails, file processing, third-party API calls, report generation
- Define separate queues per priority: `high`, `default`, `low`
- Jobs must be idempotent — safe to retry without side effects
- Always set `$tries`, `$timeout`, and `$backoff` on jobs
- Use `$failOnTimeout = true` for jobs that must not stall
- Failed jobs must be logged with context and dispatched to a `failed_jobs` monitoring system

---

## API Design Architecture

- Version all APIs: `/api/v1/`, `/api/v2/`
- Use Laravel API Resources for all responses — never return raw Eloquent models
- Consistent response envelope:
  ```json
  { "success": true, "data": {}, "message": "", "errors": {} }
  ```
- Authentication via Laravel Sanctum (SPA/mobile) or Passport (OAuth2)
- Use Policy classes for all authorization logic — never inline `if ($user->role === 'admin')` in controllers
- Rate limiting must be applied to all public-facing API routes

---

## Database Architecture

- Every table must have: `id` (bigint unsigned), `created_at`, `updated_at`
- Use soft deletes (`deleted_at`) for any data that has audit/compliance requirements
- Foreign key constraints must be defined in migrations
- Indexes must be planned at migration time — not added later under performance pressure
- Avoid polymorphic relationships unless the use case is clear and bounded
- Use database transactions for any multi-step write operations

---

## Configuration and Environment

- Never hardcode values — all configuration belongs in `.env` and `config/` files
- Use typed config helpers: `config('app.feature_flag')` never `env()` in application code
- Sensitive keys (API secrets, credentials) must never appear in code, logs, or version control
- Use environment-specific config caching in production: `php artisan config:cache`

---

## AI Behavior Rules for Architecture Tasks

When performing architecture tasks, AI must:

1. Always propose a layered approach — never flat, single-file solutions for non-trivial features
2. Identify coupling risks and propose decoupled alternatives
3. Consider scalability: will this design hold at 10x current load?
4. Flag any design that creates circular dependencies
5. Recommend event-driven patterns when a feature has multiple side effects
6. Always consider the impact on existing tests before proposing architectural changes
7. Explain trade-offs clearly — no architecture is perfect, acknowledge the compromises
