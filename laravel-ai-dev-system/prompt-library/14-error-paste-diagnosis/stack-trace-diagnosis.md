# Stack Trace Diagnosis

## What This Does
Paste a stack trace and I'll pinpoint exactly which line in your code is failing and why.

## How To Use
Copy the prompt below, paste the complete stack trace, then paste it to your AI.

---

## Prompt

Diagnose this stack trace:

[[EXAMPLE:
Exception: Call to undefined method App\Models\Post::authorName()
  at /app/app/Http/Controllers/PostController.php:42
  Stack trace:
    #0 /app/app/Http/Controllers/PostController.php(42): App\Models\Post->authorName()
    #1 /app/vendor/laravel/framework/src/Illuminate/Routing/Controller.php(54): App\Http\Controllers\PostController->show()
    #2 /app/vendor/laravel/framework/src/Illuminate/Routing/Route.php(262): call_user_func()
    #3 /app/vendor/laravel/framework/src/Illuminate/Pipeline/Pipeline.php(395): Illuminate\Routing\Route->runController()
    #4 /app/vendor/laravel/framework/src/Illuminate/Routing/Router.php(785): Illuminate\Pipeline\Pipeline->then()
]]

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Diagnose this stack trace:

Exception: Call to undefined method App\Models\Post::authorName()
  at /app/app/Http/Controllers/PostController.php:42
  Stack trace:
    #0 /app/app/Http/Controllers/PostController.php(42): App\Models\Post->authorName()
    #1 /app/vendor/laravel/framework/src/Illuminate/Routing/Controller.php(54): App\Http\Controllers\PostController->show()
