# Laravel Exception Analysis

## What This Does
Paste a Laravel exception and stack trace. AI traces the exact root cause and gives you the fix instantly.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Analyze this Laravel exception and trace the root cause:

**Exception Message:**
[[EXAMPLE: Symfony\Component\Routing\Exception\RouteNotFoundException: Route [dashboard] not defined.]]

**Stack Trace:**
[[EXAMPLE:
#0 /app/vendor/laravel/framework/src/Illuminate/Routing/RouteCollection.php(299): Illuminate\Routing\RouteCollection->get()
#1 /app/vendor/laravel/framework/src/Illuminate/Routing/Router.php(755): Illuminate\Routing\Router->url()
#2 /app/app/Http/Controllers/HomeController.php(15): route()
#3 [internal function]: App\Http\Controllers\HomeController->index()
]]

**What triggered it:**
[[EXAMPLE: Clicked the "Go to Dashboard" button on the home page after logging in.]]

**Laravel & PHP version:**
[[EXAMPLE: Laravel 11.0, PHP 8.3.2]]

Trace the exact issue step-by-step, point to the exact line of code that's broken, and give me the fix.

---

## Quick Example
> User gets "Route [dashboard] not defined" when logging in.

Analyze this Laravel exception and trace the root cause:

**Exception Message:**
Symfony\Component\Routing\Exception\RouteNotFoundException: Route [dashboard] not defined.

**Stack Trace:**
#0 /app/vendor/laravel/framework/src/Illuminate/Routing/RouteCollection.php(299): Illuminate\Routing\RouteCollection->get()
#1 /app/vendor/laravel/framework/src/Illuminate/Routing/Router.php(755): Illuminate\Routing\Router->url()
#2 /app/app/Http/Controllers/AuthController.php(42): route('dashboard')
#3 [internal function]: App\Http\Controllers\AuthController->loginStore()

**What triggered it:**
Submitted the login form with valid credentials, got redirected to the login success handler which tries to redirect to the dashboard route.

**Laravel & PHP version:**
Laravel 10.4, PHP 8.2.1

Trace the exact issue step-by-step, point to the exact line of code that's broken, and give me the fix.

