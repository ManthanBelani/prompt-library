# Laravel Exception Explanation

## What This Does
Paste a Laravel exception and I'll explain it in plain English and give you the exact fix.

## How To Use
Copy the prompt below, paste your exception, then paste it to your AI.

---

## Prompt

Explain this Laravel exception:

Exception class: [[EXAMPLE: Illuminate\Database\Eloquent\ModelNotFoundException]]

Full exception: [[EXAMPLE:
No query results for model [App\Models\User] with [[id]] [[999]]
  at /app/vendor/laravel/framework/src/Illuminate/Database/Eloquent/Model.php:517
]]

Stack trace: [[EXAMPLE:
#0 /app/app/Http/Controllers/UserController.php(42): App\Models\User::findOrFail()
#1 /app/vendor/laravel/framework/src/Illuminate/Routing/Controller.php(54): App\Http\Controllers\UserController->show()
]]

What I was doing: [[EXAMPLE: Clicking a user profile link for user ID 999]]

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Explain this Laravel exception:

Exception class: Illuminate\Database\Eloquent\ModelNotFoundException

Full exception: No query results for model [App\Models\User] with [[id]] [[999]]

What I was doing: Clicking a user profile link for user ID 999
