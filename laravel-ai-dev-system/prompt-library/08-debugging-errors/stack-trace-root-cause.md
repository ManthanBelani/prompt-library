# Stack Trace Root Cause Analysis

## What This Does
Paste a full stack trace. AI reads each frame, finds where your code went wrong, and traces it back to the root cause.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Trace this stack trace backward to find the root cause:

**Complete stack trace:**
[[EXAMPLE:
#0 /app/app/Services/ProfileService.php(45): Illuminate\Support\Facades\Eloquent->User
#1 /app/app/Http/Controllers/ProfileController.php(35): App\Services\ProfileService->getUserData()
#2 /app/vendor/laravel/framework/src/Illuminate/Routing/Controller.php(50): App\Http\Controllers\ProfileController->show()
#3 /app/vendor/laravel/framework/src/Illuminate/Routing/Route.php(200): Illuminate\Routing\Route->runController()
#4 /app/vendor/laravel/framework/src/Illuminate/Routing/Router.php(700): Illuminate\Routing\Router->dispatch()
]]

**What user was doing when it happened:**
[[EXAMPLE: Viewing their profile page after logging in. Worked fine yesterday.]]

**Any recent deployments or changes:**
[[EXAMPLE: We deployed code that added team relationships to the User model. Also changed how we load user data in ProfileService.]]

Read the stack trace from bottom to top, identify where in MY code the problem actually originates, and give me the fix.

---

## Quick Example
> User tries to view profile and gets "Trying to get property of non-object" error.

Trace this stack trace backward to find the root cause:

**Complete stack trace:**
#0 /app/app/Services/ProfileService.php(52): Trying to get property 'name' of non-object
#1 /app/app/Http/Controllers/ProfileController.php(18): App\Services\ProfileService->getUserProfile()
#2 /app/vendor/laravel/framework/src/Illuminate/Routing/Controller.php(50): App\Http\Controllers\ProfileController->show()
#3 /app/vendor/laravel/framework/src/Illuminate/Routing/Route.php(200): Illuminate\Routing\Route->runController()
#4 /app/vendor/laravel/framework/src/Illuminate/Routing/Router.php(700): Illuminate\Routing\Router->dispatch()

**What user was doing when it happened:**
Loaded their profile page after we deployed the new team features. The page worked fine before the deployment.

**Any recent deployments or changes:**
We added team_id foreign key to users table and a hasOne('Team') relationship. ProfileService now tries to load $user->team->name but team might not exist for older users.

Read the stack trace from bottom to top, identify where in MY code the problem actually originates, and give me the fix.
