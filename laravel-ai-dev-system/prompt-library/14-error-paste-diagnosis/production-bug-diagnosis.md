# Production Bug Diagnosis

## What This Does
You describe a bug in production with logs/errors, and I'll diagnose it and give you a safe fix strategy.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I have a production bug. Help me diagnose and fix it.

Bug description: [[EXAMPLE: User dashboard is blank for some customers, showing 500 errors]]

How many users affected: [[EXAMPLE: ~2% of active users, ~100 people]]

When it started: [[EXAMPLE: This morning around 8am UTC]]

Does it happen in staging: [[EXAMPLE: No, can't reproduce locally or in staging]]

Available logs/errors:

[[EXAMPLE:
ERROR: Call to a member function pluck() on null
  at /app/app/Http/Controllers/DashboardController.php:42
  [2024-03-17 08:15:23] processing.ERROR: Attempting to access user->accounts but null
]]

Recent changes:
- [[EXAMPLE: Deployed new caching layer yesterday]]
- [[EXAMPLE: Updated to Laravel 11.0 last week]]
- [[EXAMPLE: Migrated user account relationships yesterday]]

Environment:
- Production traffic: [[EXAMPLE: 50 users/second, peak is 200/sec]]
- Works for some users: [[EXAMPLE: yes, only some customers see the error]]

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

I have a production bug. Help me diagnose and fix it.

Bug description: User dashboard is blank for some customers, showing 500 errors

How many users affected: ~2% of active users, ~100 people

When it started: This morning around 8am UTC

Does it happen in staging: No, can't reproduce locally or in staging

Available logs/errors:

ERROR: Call to a member function pluck() on null
  at /app/app/Http/Controllers/DashboardController.php:42

Recent changes:
- Deployed new caching layer yesterday
- Updated to Laravel 11.0 last week
- Migrated user account relationships yesterday
