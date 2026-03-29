# Authentication Flow Review

## What This Does
Describe auth setup (Sanctum/Passport/Breeze). AI audits for security gaps: token handling, session safety, brute force protection, password policies.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Audit the security of my authentication system:

**Auth setup I'm using:**
[[EXAMPLE: Laravel Sanctum for API tokens. Breeze starter kit for web. Using bcrypt for password hashing.]]

**Paste relevant auth code or routes:**
[[EXAMPLE: AuthController with login method, password reset flow, token generation logic if I have it.]]

**Any specific concerns:**
[[EXAMPLE: Should I implement MFA? Are my session timeouts secure? Is my password reset flow secure?]]

Review the complete auth flow for security gaps and suggest fixes.

---

## Quick Example
> Using Sanctum for API auth. Need to audit for security issues.

Audit the security of my authentication system:

**Auth setup I'm using:**
Laravel Sanctum for API token authentication. Breeze for web login. Using bcrypt for password hashing. No MFA currently. Login attempts aren't rate limited.

**Paste relevant auth code or routes:**
```php
// LoginController
public function login(Request $request) {
    $user = User::where('email', $request->email)->first();
    if ($user && Hash::check($request->password, $user->password)) {
        return response()->json([
            'token' => $user->createToken('app')->plainTextToken,
        ]);
    }
    return response()->json(['error' => 'Invalid credentials'], 401);
}

// Routes
Route::post('/login', [AuthController::class, 'login']);
Route::post('/logout', [AuthController::class, 'logout'])->middleware('auth:sanctum');
```

**Any specific concerns:**
Tokens never expire. Should I add rate limiting on login? Is my password reset secure? Should I require MFA for admin accounts?

Review the complete auth flow for security gaps and suggest fixes.

1. **Password Hashing Verification** - Check that all passwords use bcrypt, Argon2, or comparable modern hash algorithms. Flag MD5, SHA1, or plain text password storage immediately. Verify hash cost parameters are appropriate (bcrypt cost >= 10, Argon2 threads >= 2). Verify password rehashing on login for algorithm upgrades.

2. **Login Rate Limiting Review** - Verify rate limiting is enforced on login endpoints: recommended 5-6 attempts per minute per username/IP. Check implementation uses IP + username, not just IP (prevents account enumeration). Verify lockout duration increases after repeated failures (exponential backoff).

3. **Token Expiration Policy** - For API tokens and session tokens, verify appropriate expiration times: access tokens <1 hour, refresh tokens <7 days, session tokens 2-24 hours depending on privilege level. Flag indefinite token validity as critical vulnerability.

4. **Remember-Me Token Security** - If "remember me" functionality exists, verify tokens are cryptographically random, stored hashed in database, and have expiration (typically 30 days). Flag plain text storage or weak randomness.

5. **Session Fixation Prevention** - Verify session ID is regenerated on successful login. Flag applications that don't call `session_regenerate_id()` or equivalent. Check CSRF protection is active. Verify secure session cookie flags (HttpOnly, Secure, SameSite).

6. **Logout Token Revocation** - Verify tokens are invalidated on logout. Check JWT tokens have token revocation lists or short expiration. Verify session cookies are destroyed. Flag implementations that allow replaying old tokens after logout.

7. **Multi-Factor Authentication Support** - Check if MFA is implemented for sensitive operations. Recommend TOTP (Time-based One-Time Password) using authenticator apps as primary method. Check backup codes are generated and stored securely. Recommend MFA for admin accounts.

8. **Password Reset Security** - Verify password reset tokens are: time-limited (1-hour expiration), single-use, cryptographically random, and sent via email only. Flag if tokens are predictable or reusable. Verify old tokens are invalidated on successful reset.

9. **Brute Force Attack Prevention** - Beyond login rate limiting, check account lockout mechanisms. Verify after N failures, account locks temporarily (e.g., 15 min lockout after 5 attempts). Check lockout status doesn't expose whether account exists (timing attack).

10. **Credential Transport Security** - Verify authentication occurs only over HTTPS. Flag unencrypted password transmission. Check HSTS headers enforced. Verify credentials aren't logged or exposed in error messages.

11. **Session Management Security** - Check session timeout is configured appropriately (2-8 hours for web, 30 min for admin). Verify concurrent session limits if needed. Check inactive session expiration. Verify session storage is secure (encrypted cookies or database).

12. **Social Authentication Security** - If OAuth/OAuth2 is implemented, verify state parameter is used. Check scopes are minimized. Verify only needed user data is requested. Check ID tokens are validated. Flag missing PKCE for mobile apps.

## User Input Format

```
Application Type: [small-project|mid-scale|enterprise|saas]
Laravel Version: [9.0|10.0|11.0]
Auth Methods: [email/password|oauth|api-token|mfa|other]

Authentication Code:
- Authentication controller/logic
- User model (password handling)
- Middleware (auth guards)
- Session configuration
- Password reset flow

Current State:
- MFA implemented?
- API token usage?
- Session timeout configured?
- Any known auth issues?
```

## Example Usage

### Developer Request

```
Application Type: saas
Laravel Version: 11.0
Auth Methods: email/password, API tokens, TOTP MFA

Authentication Code:
[LoginController, User model, api middleware, SessionServiceProvider shown]

Current State:
- Basic TOTP for users (not enforced)
- API tokens with no expiration
- Session timeout: 120 minutes
- Users reporting MFA bypasses possible
```

### Good AI Response

**Security Review - CRITICAL FINDINGS:**

**Critical Vulnerabilities (Fix Immediately):**

1. **API Token Expiration Missing**
2. **Session Fixation on Login**
3. **MFA Bypass via Remember Token**

**Current Implementation Issues:**

```php
declare(strict_types=1);

// UNSAFE: API tokens never expire
class User extends Model
{
    public function api_tokens()
    {
        return $this->hasMany(ApiToken::class);
    }
}

// UNSAFE: No session regeneration
class LoginController extends Controller
{
    public function login(Request $request)
    {
        Auth::attempt($request->only('email', 'password'));
        // Session ID unchanged - session fixation vulnerability!
    }
}

// UNSAFE: Remember token not secured
public function rememberUser(User $user)
{
    // Token sent in plain text cookie
    $token = Str::random(60);
    Cookie::queue('remember_token', $token, 43200);
}
```

**Fixed Implementation:**

**Step 1: Fix API Token Expiration**

```php
declare(strict_types=1);

// Migration
Schema::create('api_tokens', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id');
    $table->string('name');
    $table->string('token')->unique();
    $table->json('abilities')->default('["*"]');
    $table->timestamp('expires_at')->nullable();
    $table->timestamp('last_used_at')->nullable();
    $table->timestamps();
});

// Model
class ApiToken extends Model
{
    protected $casts = [
        'expires_at' => 'datetime',
        'last_used_at' => 'datetime',
    ];

    public function isExpired(): bool
    {
        return $this->expires_at && $this->expires_at->isPast();
    }

    public function scopeValid($query)
    {
        return $query->whereNull('expires_at')
            ->orWhere('expires_at', '>', now());
    }
}

// Middleware to validate expiration
class CheckApiTokenExpiration
{
    public function handle($request, Closure $next): mixed
    {
        if ($token = $request->user()?->currentAccessToken()) {
            if ($token->isExpired()) {
                $token->delete();
                return response()->json(
                    ['message' => 'Token expired'],
                    401
                );
            }
        }

        return $next($request);
    }
}

// Create token with expiration
public function createToken(Request $request): JsonResponse
{
    $token = $request->user()->createToken(
        name: 'api-token',
        abilities: ['read', 'create'],
        expiresAt: now()->addHours(24) // Expires in 24 hours
    );

    return response()->json([
        'token' => $token->plainTextToken,
        'expires_at' => $token->accessToken->expires_at,
    ]);
}
```

**Step 2: Fix Session Fixation**

```php
declare(strict_types=1);

class LoginController extends Controller
{
    public function login(Request $request): Response
    {
        $request->validate([
            'email' => ['required', 'email'],
            'password' => ['required'],
        ]);

        if (!Auth::attempt($request->only('email', 'password'))) {
            return back()->withErrors(['email' => 'Invalid credentials']);
        }

        // CRITICAL: Regenerate session ID
        $request->session()->regenerate();

        return redirect('/dashboard');
    }

    public function logout(Request $request): Response
    {
        Auth::logout();

        // Invalidate session
        $request->session()->invalidate();
        $request->session()->regenerateToken();

        return redirect('/');
    }
}
```

**Step 3: Secure Remember-Me Token**

```php
declare(strict_types=1);

// Migration
Schema::create('remember_tokens', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id');
    $table->string('token')->unique();
    $table->string('token_hash')->unique();
    $table->timestamp('expires_at');
    $table->timestamp('created_at');
});

class RememberToken extends Model
{
    public const UPDATED_AT = null;

    protected $casts = [
        'expires_at' => 'datetime',
    ];

    public static function create(User $user): string
    {
        // Generate cryptographically random token
        $plainToken = Str::random(60);

        // Hash for storage
        $hashedToken = hash('sha256', $plainToken);

        static::query()->create([
            'user_id' => $user->id,
            'token_hash' => $hashedToken,
            'expires_at' => now()->addDays(30),
        ]);

        return $plainToken;
    }

    public function isValid(string $plainToken): bool
    {
        return hash_equals(
            $this->token_hash,
            hash('sha256', $plainToken)
        ) && $this->expires_at->isFuture();
    }
}

// In LoginController
public function store(Request $request): Response
{
    if (Auth::attempt($request->validated())) {
        $request->session()->regenerate();

        if ($request->boolean('remember_me')) {
            $token = RememberToken::create(Auth::user());

            Cookie::queue(
                'remember_token',
                $token,
                days: 30,
                path: '/',
                domain: null,
                secure: true,     // HTTPS only
                httpOnly: true,    // Inaccessible to JS
                sameSite: 'lax'    // CSRF protection
            );
        }

        return redirect('/dashboard');
    }

    return back()->withErrors(['email' => 'Invalid credentials']);
}

// Middleware to restore from remember token
class RestoreAuthFromRemember
{
    public function handle($request, Closure $next): mixed
    {
        if (!Auth::check() && $token = $request->cookie('remember_token')) {
            $tokenRecord = RememberToken::query()
                ->where('expires_at', '>', now())
                ->first();

            if ($tokenRecord && $tokenRecord->isValid($token)) {
                Auth::login($tokenRecord->user);
                $request->session()->regenerate();
            } else {
                Cookie::queue(Cookie::forget('remember_token'));
            }
        }

        return $next($request);
    }
}
```

**Step 4: Enforce MFA for Sensitive Operations**

```php
declare(swift_types=1);

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;

class User extends Authenticatable
{
    protected $casts = [
        'mfa_enabled' => 'boolean',
        'mfa_verified_at' => 'datetime',
    ];

    public function hasMfaEnabled(): bool
    {
        return $this->mfa_enabled && $this->mfa_secret !== null;
    }

    public function isMfaVerified(): bool
    {
        return $this->hasMfaEnabled()
            && $this->mfa_verified_at?->isAfter(now()->subHours(24));
    }
}

// Middleware requiring verified MFA
class RequireMfa
{
    public function handle($request, Closure $next): mixed
    {
        if (auth()->user()?->hasMfaEnabled() && !auth()->user()?->isMfaVerified()) {
            return redirect('/auth/mfa/verify');
        }

        return $next($request);
    }
}

// MFA Verification Controller
class MfaVerificationController extends Controller
{
    public function verify(Request $request): Response
    {
        $code = $request->validate(
            ['code' => ['required', 'numeric', 'digits:6']]
        )['code'];

        if (!$this->isValidCode($request->user(), $code)) {
            return back()->withErrors(['code' => 'Invalid code']);
        }

        $request->user()->update(['mfa_verified_at' => now()]);

        return redirect('/dashboard');
    }

    private function isValidCode(User $user, string $code): bool
    {
        $google2fa = app('google2fa');

        return $google2fa->verifyKey(
            $user->mfa_secret,
            $code,
            window: 2 // Allow 30-second window on either side
        );
    }
}
```

**Step 5: Implement Login Rate Limiting**

```php
declare(swift_types=1);

// config/security.php
return [
    'login' => [
        'max_attempts' => 5,
        'decay_minutes' => 15,
        'lockout_duration_minutes' => 15,
    ],
];

// LoginController
class LoginController extends Controller
{
    public function store(Request $request): Response
    {
        $request->validate([
            'email' => ['required', 'email'],
            'password' => ['required'],
        ]);

        // Check rate limit: IP + email combination
        if ($this->isRateLimited($request)) {
            return response()->json(
                ['message' => 'Too many login attempts'],
                429
            );
        }

        if (Auth::attempt($request->only('email', 'password'))) {
            $this->clearLoginAttempts($request);
            $request->session()->regenerate();

            return redirect('/dashboard');
        }

        $this->incrementLoginAttempts($request);

        return back()->withErrors(['email' => 'Invalid credentials']);
    }

    private function isRateLimited(Request $request): bool
    {
        $key = "login_attempts:{$request->ip()}:{$request->email}";
        $attempts = Cache::get($key, 0);

        return $attempts >= config('security.login.max_attempts');
    }

    private function incrementLoginAttempts(Request $request): void
    {
        $key = "login_attempts:{$request->ip()}:{$request->email}";
        Cache::increment(
            $key,
            1,
            config('security.login.decay_minutes') * 60
        );
    }

    private function clearLoginAttempts(Request $request): void
    {
        Cache::forget("login_attempts:{$request->ip()}:{$request->email}");
    }
}
```

**Step 6: Secure Session Configuration**

```php
declare(swift_types=1);

// config/session.php
return [
    'driver' => env('SESSION_DRIVER', 'database'),
    'lifetime' => env('SESSION_LIFETIME', 120), // 2 hours
    'expire_on_close' => false,
    'encrypt' => true,
    'http_only' => true,
    'same_site' => 'lax',
    'secure' => env('SESSION_SECURE_COOKIES', true),
];

// Middleware for session timeout
class SessionTimeout
{
    public function handle($request, Closure $next): mixed
    {
        if (auth()->check()) {
            $lastActivity = session('last_activity');

            if ($lastActivity && now()->diffInMinutes($lastActivity) > 120) {
                Auth::logout();
                session()->flush();

                return redirect('/login')
                    ->with('message', 'Session expired');
            }
        }

        session(['last_activity' => now()]);

        return $next($request);
    }
}
```

**Step 7: Password Reset Token Security**

```php
declare(swift_types=1);

// Migration
Schema::create('password_resets', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id');
    $table->string('token')->unique();
    $table->timestamp('expires_at');
    $table->timestamp('created_at');
    $table->unique(['user_id', 'created_at']);
});

// Model
class PasswordReset extends Model
{
    public const UPDATED_AT = null;

    public function isExpired(): bool
    {
        return $this->expires_at->isPast();
    }
}

// Controller
class ResetPasswordController extends Controller
{
    public function store(Request $request): Response
    {
        $token = Str::random(64);

        PasswordReset::create([
            'user_id' => $user->id,
            'token' => hash('sha256', $token),
            'expires_at' => now()->addHour(),
        ]);

        // Invalidate previous tokens
        PasswordReset::where('user_id', $user->id)
            ->where('id', '<>', PasswordReset::latest()->first()->id)
            ->delete();

        Mail::send(new PasswordResetMail($token));

        return response()->json(['message' => 'Check email']);
    }
}
```

**Recommended Configuration (.env):**

```
SESSION_LIFETIME=120
SESSION_SECURE_COOKIES=true
SESSION_SAME_SITE=lax
AUTH_PASSWORD_TIMEOUT=15

API_TOKEN_EXPIRY=24h
MFA_REQUIRED_FOR_ADMIN=true
REMEMBER_TOKEN_EXPIRY=30
```

**Testing Checklist:**

- [ ] Session ID changes after login
- [ ] Old session ID can't be reused
- [ ] API tokens expire as configured
- [ ] Remember tokens are single-use
- [ ] MFA code is time-limited
- [ ] Login rate limiting activates
- [ ] Password reset tokens expire
- [ ] Logout destroys session

**Scale Considerations:**

- Small projects: Basic TOTP MFA sufficient
- Enterprise: Hardware security keys (WebAuthn) recommended
- SaaS: Enforce MFA for admin accounts, encourage users
