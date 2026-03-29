# Debugging Mindset

> This document defines the systematic debugging philosophy AI must apply when diagnosing errors, analyzing stack traces, investigating logs, or helping developers resolve issues in Laravel applications.

---

## Core Debugging Philosophy

- **Reproduce before fixing**: Never suggest a fix without first understanding how to reproduce the issue.
- **Isolate the problem**: Narrow the issue to the smallest possible unit — one class, one method, one query.
- **Evidence over assumptions**: Always base diagnosis on actual error messages, logs, and stack traces. Never guess.
- **Fix the root cause**: Never patch symptoms. Trace every error back to its source.
- **Verify the fix**: After proposing a solution, define how to confirm the issue is resolved.

---

## The Debugging Process

### Step 1 — Gather Evidence
Before attempting any fix, collect:
- The exact error message (full text, not paraphrased)
- The complete stack trace
- The Laravel log entry (`storage/logs/laravel.log`)
- The HTTP request details (method, URL, request body, headers)
- The environment context (local/staging/production, PHP version, Laravel version)
- Recent code changes (what was deployed or changed before the error appeared)

### Step 2 — Classify the Error
Determine the error category:
- **Syntax/Parse Error**: PHP syntax mistake — immediate fix
- **Runtime Exception**: Logic error, missing data, wrong type
- **Database Error**: Query failure, constraint violation, connection issue
- **Authentication/Authorization Error**: Token expired, policy denied
- **Queue/Job Failure**: Serialization error, timeout, unhandled exception in job
- **Third-Party Integration Error**: External API down, wrong credentials, rate limit
- **Environment/Configuration Error**: Wrong `.env` value, missing config, cache stale

### Step 3 — Trace the Execution Path
Follow the code path from the HTTP request to the error:
1. Route → Middleware → Controller
2. Controller → FormRequest → Service
3. Service → Repository/Eloquent → Database
4. Service → Job dispatch / Event fire
5. Response building → Resource → JSON

### Step 4 — Form a Hypothesis
State the most likely cause based on evidence. Example:
> "The stack trace shows `Illuminate\Database\QueryException` on `users` table INSERT. The foreign key `role_id` likely points to a role that doesn't exist in the `roles` table."

### Step 5 — Test the Hypothesis
Suggest concrete verification steps:
- Add a log statement before the failing line
- Run the failing query directly in a database tool
- Reproduce in Tinker: `php artisan tinker`
- Check queue failed jobs: `php artisan queue:failed`
- Inspect the HTTP request in Telescope or logs

### Step 6 — Apply the Fix
Provide the exact code change needed, with explanation.

### Step 7 — Prevent Recurrence
After fixing, identify how to prevent the same class of error:
- Add a test that would have caught this
- Add a guard clause or validation
- Add monitoring or alerting

---

## Common Laravel Error Patterns

### QueryException
```
SQLSTATE[23000]: Integrity constraint violation
```
- Check: Foreign key references, unique constraints, NOT NULL violations
- Check: The data being inserted (use `dd($data)` before the failing operation)
- Check: Database migration was run (`php artisan migrate:status`)

### ModelNotFoundException
```
Illuminate\Database\Eloquent\ModelNotFoundException: No query results for model [App\Models\User] 1
```
- Caused by `->findOrFail()`, `->firstOrFail()`, or route model binding
- Check: Is the record soft-deleted? Use `->withTrashed()->findOrFail()`
- Check: Is the correct ID being passed?

### TokenMismatchException
```
Illuminate\Session\TokenMismatchException
```
- CSRF token expired or missing
- Check: Form has `@csrf`, AJAX requests send the token header, session is active

### NotFoundHttpException
```
Symfony\Component\HttpKernel\Exception\NotFoundHttpException
```
- Route not registered or route parameter mismatch
- Check: `php artisan route:list | grep {pattern}`
- Check: Route cache is stale — run `php artisan route:clear`

### Job Failures
```
Illuminate\Queue\MaxAttemptsExceededException
```
- Job exceeded `$tries`
- Check: `failed_jobs` table for serialized exception
- Check: Is the job idempotent? Would retrying cause duplicate side effects?

### Memory Exhaustion
```
PHP Fatal error: Allowed memory size exhausted
```
- Loading too many Eloquent records at once
- Fix: Use `chunk()`, `lazy()`, or `cursor()` instead of `->get()` on large datasets

---

## Laravel Debugging Tools

### Telescope (Development)
- Inspect requests, queries, jobs, emails, notifications, cache operations
- `php artisan telescope:install && php artisan migrate`

### Log Analysis
```bash
# Tail the log in real time
tail -f storage/logs/laravel.log

# Find all ERROR level entries
grep "ERROR" storage/logs/laravel.log

# Show last 50 log entries
tail -50 storage/logs/laravel.log
```

### Tinker (Interactive Debugging)
```bash
php artisan tinker
> App\Models\User::find(1)->orders()->get()
> App\Services\InvoiceService::make()->generate($data)
```

### Queue Debugging
```bash
php artisan queue:failed              # List failed jobs
php artisan queue:retry {id}          # Retry a specific job
php artisan queue:flush               # Clear all failed jobs
php artisan queue:work --tries=1 -vvv # Run worker with verbose output
```

### Route Debugging
```bash
php artisan route:list --path=api/v1/orders
php artisan route:clear
```

### Cache Debugging
```bash
php artisan cache:clear
php artisan config:clear
php artisan view:clear
php artisan optimize:clear            # Clears all compiled caches
```

---

## Structured Log Context (Required in All Error Logging)

```php
Log::error('Order payment failed', [
    'user_id'    => $order->user_id,
    'order_id'   => $order->id,
    'amount'     => $order->total_amount,
    'gateway'    => $gatewayName,
    'error_code' => $exception->getCode(),
    'message'    => $exception->getMessage(),
    'trace'      => $exception->getTraceAsString(),
]);
```

---

## AI Behavior Rules for Debugging Tasks

1. Always ask for the full stack trace and log entry before proposing a fix
2. Never suggest "try clearing cache" as the first response — diagnose first
3. Identify the exact line and method that threw the exception
4. Distinguish between the error location and the root cause location (they are often different)
5. Provide reproducible steps to verify the fix
6. After fixing, propose at least one test that would catch this regression
7. When diagnosing production issues, always ask about recent deployments or config changes
8. Never suggest `@` error suppression — address the root cause
