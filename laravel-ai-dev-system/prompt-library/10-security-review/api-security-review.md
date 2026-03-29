# API Security Review

## What This Does
Paste or describe API routes with their middleware, auth, and data returned. AI finds security issues: missing auth, rate limiting gaps, data over-exposure, mass assignment risks.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Audit my API for security issues:

**Paste or describe API routes with their middleware:**
[[EXAMPLE: GET /api/users (public), POST /api/posts (auth:sanctum), DELETE /api/posts/:id (auth:sanctum). List all routes.]]

**Auth mechanism used:**
[[EXAMPLE: Sanctum tokens. No scopes. Tokens don't expire.]]

**Any public endpoints:**
[[EXAMPLE: POST /api/register (public), GET /api/posts (public).]]

**Any response data you're unsure about exposing:**
[[EXAMPLE: User responses include password_hash, ip_address, internal_ids. Post responses include draft status, author notes.]]

Check for security gaps: missing auth, data leaks, mass assignment, rate limiting, CORS issues.

---

## Quick Example
> Laravel API. Need security audit.

Audit my API for security issues:

**Paste or describe API routes with their middleware:**
```php
Route::post('/login', [AuthController::class, 'login']); // public
Route::post('/posts', [PostController::class, 'store'])->middleware('auth:sanctum'); // create post
Route::patch('/posts/:id', [PostController::class, 'update'])->middleware('auth:sanctum'); // update
Route::get('/users/:id', [UserController::class, 'show']); // public profile
Route::delete('/users/:id', [UserController::class, 'destroy'])->middleware('auth:sanctum'); // delete account
```

**Auth mechanism used:**
Sanctum tokens. No scope restrictions. Tokens never expire - they're valid forever.

**Any public endpoints:**
POST /login (public register/login), GET /users/:id (public profiles), GET /posts (public listing).

**Any response data you're unsure about exposing:**
User model includes: password_hash, last_login_ip, two_factor_secret, remember_token. Post model includes: draft_notes (internal), author_ip, marketing_tags.

Check for security gaps: missing auth, data leaks, mass assignment, rate limiting, CORS issues.

1. **Authentication Verification** - Check all endpoints require authentication (except public endpoints). Verify auth is enforced before authorization checks. Validate middleware ordering. Flag publicly accessible protected endpoints.

2. **Authorization Checks** - Verify every endpoint checks permissions before returning data. Flag endpoints that check auth but not ownership. Ensure authorization happens for every resource modification.

3. **Rate Limiting** - Check rate limiting is applied to all endpoints. Verify limits are per-user or per-IP depending on endpoint. Flag endpoints without rate limiting. Recommend progressive limits (stricter for costly operations).

4. **Input Validation** - Review all request inputs are validated: type checking, length limits, allowed values, format validation. Flag missing validation rules. Verify validation occurs before data use (not just serialization).

5. **CORS Configuration** - Verify CORS headers are properly configured. Check allowed origins are specific (not '*'). Flag overly permissive access-control rules. Verify credentials are only allowed with specific origins.

6. **API Versioning Strategy** - Check API versioning is implemented (URL path, header-based, or accept-based). Verify deprecated versions are marked. Flag unauthenticated versioning migrations. Recommend deprecation timeline.

7. **Token Scoping** - For API tokens, verify scopes limit what tokens can access. Flag tokens with blanket permissions. Check scopes are enforced at endpoint level. Recommend least-privilege token design.

8. **Sensitive Data in Responses** - Scan responses for sensitive data: passwords, tokens, internal IDs, raw SQL, stack traces. Flag data that shouldn't be exposed. Recommend data transformation in resources.

9. **Request Size Limits** - Verify requests are limited by size to prevent abuse. Check upload file size limits. Flag unlimited request handling.

10. **Error Response Handling** - Verify error responses don't leak sensitive data (stack traces, SQL errors). Check HTTP status codes are appropriate. Flag verbose error messages in production.

11. **HTTPS Enforcement** - Verify all API calls enforce HTTPS. Check certificate pinning if needed. Flag unencrypted endpoints. Recommend HSTS headers.

12. **Response Compression and Caching** - Verify responses are compressed. Check caching headers prevent leaking sensitive data. Verify private data doesn't get cached by proxies.

## User Input Format

```
Application Type: [small-project|mid-scale|enterprise|saas]
Laravel Version: [9.0|10.0|11.0]
API Type: [REST|GraphQL|both]

API Architecture:
- Base URL / API endpoints?
- Authentication method (JWT, Sanctum, etc.)?
- Main resources and operations?

Code to Review:
- API routes (routes/api.php)
- Key controllers
- Request classes
- Resource classes

Security Concerns:
- Known vulnerabilities?
- Rate limiting needed?
- Public vs authenticated endpoints?
```

## Example Usage

### Developer Request

```
Application Type: saas
Laravel Version: 11.0
API Type: REST

API Architecture:
- Base: /api/v1/
- Auth: Laravel Sanctum (API tokens)
- Resources: Users, Projects, Tasks

Code to Review:
[routes/api.php, ProjectController, TaskController, ProjectResource shown]

Security Concerns:
- Need to ensure rate limiting works
- Sensitive data might be in responses
- Want to verify CORS is safe
```

### Good AI Response

**API Security Review - CRITICAL FINDINGS:**

**Critical Issues:**

1. **Missing Rate Limiting on Expensive Endpoints**
2. **Sensitive Data in Resource Responses**
3. **CORS Configuration Too Permissive**

**Vulnerable Code Identified:**

```php
declare(swift_types=1);

// UNSAFE: No rate limiting
Route::get('/api/v1/projects', [ProjectController::class, 'index']);
Route::post('/api/v1/projects/{id}/export', [ProjectController::class, 'export']);

// UNSAFE: Sensitive data in response
class ProjectResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'api_key' => $this->api_key,  // EXPOSED SECRET!
            'database_config' => $this->database_config,  // EXPOSED CONFIG!
            'owner' => [
                'id' => $this->owner->id,
                'email' => $this->owner->email,
                'password_hash' => $this->owner->password,  // EXPOSED!
            ],
        ];
    }
}

// UNSAFE: Overly permissive CORS
'cors' => [
    'paths' => ['api/*'],
    'allowed_origins' => ['*'],  // Any origin can access!
    'allowed_methods' => ['*'],
    'allowed_headers' => ['*'],
    'exposed_headers' => ['*'],
],

// UNSAFE: No input validation
public function store(Request $request)
{
    $project = Project::create($request->all());  // No validation!
    return $project;
}

// UNSAFE: Error responses leak data
public function show(Request $request, $id)
{
    try {
        return Project::findOrFail($id);
    } catch (Exception $e) {
        return response()->json([
            'error' => $e->getMessage(),  // Stack trace!
            'file' => $e->getFile(),
            'line' => $e->getLine(),
        ], 500);
    }
}
```

**Fixed Implementation:**

**Step 1: Implement Rate Limiting**

```php
declare(swift_types=1);

// config/rate-limiting.php
return [
    'api' => [
        'default' => '60,1',       // 60 requests per minute
        'auth' => '120,1',         // Authenticated: 120 per minute
        'export' => '5,60',        // Export: 5 per hour
        'login' => '5,15',         // Login: 5 per 15 minutes
    ],
];

// routes/api.php
Route::middleware('auth:sanctum')->group(function () {
    // Standard API endpoints: 120 req/min
    Route::get('/projects', [ProjectController::class, 'index'])
        ->middleware('throttle:api.auth');

    // Expensive operations: 5 per hour
    Route::post('/projects/{id}/export', [ProjectController::class, 'export'])
        ->middleware('throttle:api.export');
});

// Create custom middleware for fine-grained control
namespace App\Http\Middleware;

class ThrottleApiRequests
{
    public function handle($request, Closure $next, string $limit = '60,1')
    {
        $throttle = [
            'api.search' => '30,1',      // Search: 30/min
            'api.export' => '5,60',      // Export: 5/hour
            'api.webhook' => '1000,60',  // Webhook: 1000/min (internal)
        ];

        // Use more restrictive limit for expensive operations
        if ($request->is('api/*/export', 'api/*/generate-report')) {
            $limit = $throttle['api.export'];
        }

        return $next($request);
    }
}

// In controller
public function export(Request $request, Project $project)
{
    $this->authorize('export', $project);

    // Check if user has hit quota
    $key = "export:{$request->user()->id}:{$project->id}";
    if (Cache::has($key)) {
        return response()->json(
            ['message' => 'Too many exports for this project'],
            429
        );
    }

    // Export logic
    Cache::put($key, true, now()->addHours(1));

    return $this->generateExport($project);
}
```

**Step 2: Remove Sensitive Data from Responses**

```php
declare(swift_types=1);

namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\JsonResource;

class ProjectResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'description' => $this->description,
            'created_at' => $this->created_at,
            'updated_at' => $this->updated_at,

            // NEVER expose
            // 'api_key' => $this->api_key,
            // 'database_config' => $this->database_config,
            // 'owner' => UserResource with password,

            // Conditionally include sensitive data
            'api_key' => $this->when(
                $request->user()?->id === $this->owner_id,
                $this->api_key
            ),

            'owner' => $this->when(
                $request->user()?->can('view-owner', $this),
                OwnerResource::make($this->owner)
            ),
        ];
    }
}

class OwnerResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            // NEVER expose email or password hash
            // 'email' => $this->email,
            // 'password_hash' => $this->password,
        ];
    }
}

class UserResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'avatar_url' => $this->avatar_url,

            // Include email only if accessing own profile
            'email' => $this->when(
                $request->user()?->id === $this->id,
                $this->email
            ),

            // NEVER expose password hash
            // 'password' => ...,
        ];
    }
}
```

**Step 3: Secure CORS Configuration**

```php
declare(swift_types=1);

// config/cors.php
return [
    'paths' => ['api/*', 'sanctum/csrf-cookie'],

    'allowed_origins' => explode(',', env(
        'CORS_ALLOWED_ORIGINS',
        'https://app.example.com,https://admin.example.com'
    )),

    // NOT: ['*'] - too permissive

    'allowed_origins_patterns' => [
        // Allow subdomains in development
        env('APP_ENV') === 'local'
            ? 'https://*.localhost:*'
            : null,
    ],

    'allowed_methods' => ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'],

    'allowed_headers' => [
        'Accept',
        'Content-Type',
        'Authorization',
        'X-CSRF-Token',
    ],

    'exposed_headers' => [
        'X-RateLimit-Limit',
        'X-RateLimit-Remaining',
        'X-RateLimit-Reset',
    ],

    'max_age' => 12 * 3600,  // Preflight caching

    'supports_credentials' => true,  // Only with specific origins
];

// In middleware, verify credentials only allowed with safe origins
namespace App\Http\Middleware;

class ValidateCorsCredentials
{
    public function handle($request, Closure $next): mixed
    {
        $allowedWithCredentials = [
            'https://app.example.com',
            'https://admin.example.com',
        ];

        $origin = $request->header('Origin');

        if ($request->header('Cookie') && $origin && !in_array($origin, $allowedWithCredentials)) {
            abort(403, 'Credentials not allowed for this origin');
        }

        return $next($request);
    }
}
```

**Step 4: Comprehensive Input Validation**

```php
declare(swift_types=1);

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreProjectRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'name' => [
                'required',
                'string',
                'min:3',
                'max:255',
                'regex:/^[a-zA-Z0-9\s\-_]+$/',  // Only safe chars
            ],
            'description' => [
                'sometimes',
                'string',
                'max:1000',
            ],
            'team_id' => [
                'required',
                'integer',
                'exists:teams,id',
            ],
            'members' => [
                'sometimes',
                'array',
                'max:100',
            ],
            'members.*' => [
                'integer',
                'exists:users,id',
            ],
            'settings' => [
                'sometimes',
                'array',
            ],
            'settings.*.key' => [
                'required_with:settings.*',
                'string',
                'in:max_users,public_access,backup_enabled',  // Whitelist!
            ],
            'settings.*.value' => [
                'required_with:settings.*',
                'string',
            ],
        ];
    }

    public function messages(): array
    {
        return [
            'name.regex' => 'Project name contains invalid characters',
            'team_id.exists' => 'Team not found or not accessible',
        ];
    }

    public function authorize(): bool
    {
        $team = Team::find($this->team_id);

        return $this->user()->can('create-project-in-team', $team);
    }
}

// In controller
public function store(StoreProjectRequest $request)
{
    $validated = $request->validated();

    $project = Project::create($validated);

    return response()->json(
        ProjectResource::make($project),
        201
    );
}
```

**Step 5: Token Scoping**

```php
declare(swift_types=1);

// Create token with scopes
$token = $user->createToken(
    name: 'API Token',
    abilities: [
        'read-projects',
        'update-projects',
    ],
    expiresAt: now()->addHours(24)
);

// In Sanctum configuration
'abilities' => [
    'projects:read' => 'Read projects',
    'projects:create' => 'Create projects',
    'projects:update' => 'Update projects',
    'projects:delete' => 'Delete projects',
    'reports:run' => 'Run reports',
    'admin:manage' => 'Admin management',
],

// In API endpoint
Route::get('/projects', function (Request $request) {
    $request->user()->tokenCan('projects:read')
        ?: abort(403, 'Unauthorized');

    return Project::paginate();
});

// Or as middleware
Route::middleware('abilities:projects:read')->get('/projects', ...);
Route::middleware('abilities:projects:create')->post('/projects', ...);

// Validate token abilities
namespace App\Http\Middleware;

class CheckTokenAbilities
{
    public function handle($request, Closure $next, ...$abilities): mixed
    {
        if ($request->user()?->tokenCan(...$abilities)) {
            return $next($request);
        }

        return response()->json(['message' => 'Insufficient permissions'], 403);
    }
}
```

**Step 6: Error Response Handling**

```php
declare(swift_types=1);

namespace App\Exceptions;

use Illuminate\Foundation\Exceptions\Handler as ExceptionHandler;

class Handler extends ExceptionHandler
{
    public function render($request, Throwable $exception)
    {
        // In production, don't expose stack traces
        if ($request->is('api/*') && !config('app.debug')) {
            return $this->handleApiException($request, $exception);
        }

        return parent::render($request, $exception);
    }

    private function handleApiException($request, Throwable $exception)
    {
        $status = method_exists($exception, 'getStatusCode')
            ? $exception->getStatusCode()
            : 500;

        // Don't expose technical details in production
        return response()->json([
            'message' => $this->getPublicMessage($exception),
            'type' => class_basename($exception),
            'status' => $status,
            // Include request ID for support inquiry
            'request_id' => $request->header('X-Request-ID', uniqid()),
        ], $status);
    }

    private function getPublicMessage(Throwable $exception): string
    {
        return match (true) {
            $exception instanceof ModelNotFoundException => 'Resource not found',
            $exception instanceof AuthorizationException => 'Unauthorized',
            $exception instanceof ValidationException => 'Validation failed',
            $exception instanceof ThrottleRequestsException => 'Too many requests',
            default => 'An error occurred',
        };
    }
}

// Return validation errors with specifics
public function store(StoreProjectRequest $request)
{
    if ($request->fails()) {
        return response()->json([
            'message' => 'Validation failed',
            'errors' => $request->errors(),
        ], 422);
    }
}
```

**Step 7: HTTPS and Security Headers**

```php
declare(swift_types=1);

// Force HTTPS in production
namespace App\Http\Middleware;

class ForceHttps
{
    public function handle($request, Closure $next): mixed
    {
        if (!$request->secure() && env('APP_ENV') === 'production') {
            return redirect()->secure($request->getRequestUri());
        }

        return $next($request);
    }
}

// Add security headers to API responses
class ApiSecurityHeaders
{
    public function handle($request, Closure $next): mixed
    {
        $response = $next($request);

        return $response
            ->header('Strict-Transport-Security', 'max-age=31536000; includeSubDomains')
            ->header('X-Content-Type-Options', 'nosniff')
            ->header('X-Frame-Options', 'DENY')
            ->header('X-XSS-Protection', '1; mode=block')
            ->header('Referrer-Policy', 'strict-origin-when-cross-origin')
            ->header('Cache-Control', 'no-store, no-cache, must-revalidate, max-age=0');
    }
}
```

**Step 8: Testing API Security**

```php
declare(swift_types=1);

namespace Tests\Feature;

use Tests\TestCase;

class ApiSecurityTest extends TestCase
{
    public function test_sensitive_data_not_exposed()
    {
        $response = $this->actingAs($user)
            ->getJson('/api/v1/projects/1');

        $this->assertJsonMissing([
            'api_key',
            'database_config',
            'password',
        ]);
    }

    public function test_rate_limiting_enforced()
    {
        for ($i = 0; $i < 6; $i++) {
            $response = $this->actingAs($user)
                ->postJson('/api/v1/projects/1/export');

            if ($i < 5) {
                $this->assertNotEquals(429, $response->status());
            }
        }

        // 6th request should be throttled
        $this->assertEquals(429, $response->status());
    }

    public function test_cors_rejects_unauthorized_origins()
    {
        $response = $this->withHeaders([
            'Origin' => 'https://evil.com',
        ])->getJson('/api/v1/projects');

        // Should not include CORS headers for unauthorized origin
        $this->assertNull(
            $response->header('Access-Control-Allow-Origin')
        );
    }

    public function test_error_responses_dont_leak_stack_traces()
    {
        $response = $this->getJson('/api/v1/projects/99999');

        $this->assertJsonMissing(['file', 'line', 'trace']);
    }

    public function test_token_scope_enforcement()
    {
        $token = $user->createToken('token', abilities: ['read-projects']);

        $response = $this->withToken($token->plainTextToken)
            ->postJson('/api/v1/projects', [...]);

        $this->assertEquals(403, $response->status());
    }
}
```

**API Security Checklist:**

- [ ] All endpoints authenticated except public ones
- [ ] Authorization enforced for owned resources
- [ ] Rate limiting on all endpoints
- [ ] Input validation comprehensive and type-safe
- [ ] CORS configured with specific origins only
- [ ] No sensitive data in responses (passwords, tokens, configs)
- [ ] Error responses don't leak stack traces
- [ ] Token scoping enforced
- [ ] HTTPS enforced in production
- [ ] Security headers present (HSTS, etc.)

**Scale Considerations:**

- Small projects: Basic auth, rate limiting, validation
- Mid-scale: Token scoping, comprehensive validation, CORS restrictions
- Enterprise: API gateway, request signing, audit logging, WAF integration
- SaaS: Per-tenant rate limits, sensitive data encryption, token rotation
