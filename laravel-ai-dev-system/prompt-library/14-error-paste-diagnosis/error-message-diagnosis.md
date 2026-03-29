# Error Message Diagnosis

## What This Does
Paste any error and I'll instantly explain what it means, why it happened, and exactly how to fix it.

## How To Use
Copy the prompt below, paste your error, then paste it to your AI.

---

## Prompt

Diagnose this error:

[[EXAMPLE:
Exception: SQLSTATE[42S02]: Table or view not found: 1051 Unknown table 'users'
  at /app/vendor/laravel/framework/src/Illuminate/Database/Connection.php:464
  Stack trace:
    #0 /app/vendor/laravel/framework/src/Illuminate/Database/Connection.php(701): Illuminate\Database\Connection->runQueryCallback()
    #1 /app/vendor/laravel/framework/src/Illuminate/Database/Concerns/ManagesTransactions.php(325): Illuminate\Database\Connection->statement()
]]

What I was doing: [[EXAMPLE: Trying to seed the database with php artisan db:seed]]

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Diagnose this error:

Exception: SQLSTATE[42S02]: Table or view not found: 1051 Unknown table 'users'
  at /app/vendor/laravel/framework/src/Illuminate/Database/Connection.php:464

What I was doing: Trying to seed the database with php artisan db:seed
