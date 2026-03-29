# Queue Job Error Diagnosis

## What This Does
Paste a failed queue job error and I'll explain why it failed and how to fix and retry it.

## How To Use
Copy the prompt below, paste your failed job error, then paste it to your AI.

---

## Prompt

Diagnose this failed queue job:

Exception: [[EXAMPLE:
Exception: Call to undefined method Illuminate\Support\Collection::sendEmail()
  at /app/app/Jobs/SendNotification.php:28
  Stack trace:
    #0 /app/app/Jobs/SendNotification.php(28): Illuminate\Support\Collection->sendEmail()
    #1 /app/vendor/laravel/framework/src/Illuminate/Queue/CallQueuedHandler.php(98): App\Jobs\SendNotification->handle()
]]

What the job does: [[EXAMPLE: SendNotification job that sends emails to users from a collection]]

From database: [[EXAMPLE: (optional) payload or backtrace from failed_jobs table]]

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Diagnose this failed queue job:

Exception: Call to undefined method Illuminate\Support\Collection::sendEmail()
  at /app/app/Jobs/SendNotification.php:28

What the job does: SendNotification job that sends emails to users from a collection
