# Sensitive Data Exposure Review

## What This Does
Describe what sensitive data your app handles. AI checks API resources, models, logs for accidental exposure of passwords, tokens, PII, payment info.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Check if I'm accidentally exposing sensitive data:

**What sensitive data your app handles:**
[[EXAMPLE: Passwords, API tokens, credit card numbers, SSN, email addresses, IP addresses.]]

**Paste any API resources or log entries to check:**
[[EXAMPLE: User API response. Payment processing logs. Error message output if anything unusual.]]

**Any models with sensitive fields:**
[[EXAMPLE: User model with password, api_token, credit_card. Order model with payment_method.]]

Review for accidental exposure of passwords, tokens, PII, payment data in API responses, logs, models.

---

## Quick Example
> App handles user data and payments. Need to audit for data leaks.

Check if I'm accidentally exposing sensitive data:

**What sensitive data your app handles:**
User passwords (hashed), API tokens (for integrations), credit card info (payment processing), SSN (KYC), email addresses (communication), IP addresses (tracking).

**Paste any API resources or log entries to check:**
```php
// UserResource
class UserResource {
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'password_hash' => $this->password,  // OOPS?
        'api_token' => $this->api_token,     // OOPS?
        'ssn' => $this->ssn,                 // OOPS?
        'created_at' => $this->created_at,
    ];
}

// Log entry during payment
Log::info('Payment processed', ['user' => $user]);  // Logs entire user object?
```

**Any models with sensitive fields:**
User: password, api_token, stripe_customer_id, ssn, oauth_token. Payment: card_number, cvv_code, bank_account.

Review for accidental exposure of passwords, tokens, PII, payment data in API responses, logs, models.

1. **Model Hidden Attributes Verification** - Check every model has `$hidden` array excluding passwords, tokens, API keys, and secrets. Verify hidden attributes are applied before serialization. Flag models that serialize all attributes including sensitive ones.

2. **Log Statement Audit** - Scan log files and code for sensitive data: passwords, tokens, API keys, credit card numbers, SSNs, medical info. Flag `Log::info($user)` that serializes entire models. Recommend conditional logging and masking.

3. **API Response Auditing** - Review all API endpoints returning user data. Check responses don't include: password hashes, API keys, internal IDs, configuration, encryption keys. Recommend using Resource classes to control output.

4. **PII in Error Messages** - Check error messages don't expose: email addresses of other users, user IDs, system paths, SQL queries, stack traces. Flag verbose error details in production.

5. **Encryption of Sensitive Fields** - Identify fields that require encryption: credit cards, SSNs, API keys, medical data. Verify encryption is applied. Recommend Laravel's encryption or database-level encryption.

6. **Environment File Security** - Verify .env file is in .gitignore. Check sensitive values aren't committed to version control. Recommend separate .env.example without secrets. Flag exposed API keys in commits.

7. **Database Query Logging** - Check database query logging doesn't expose sensitive data. Verify query logging is disabled in production. Flag query logs containing passwords or payment info.

8. **Cache Security** - Verify cached data doesn't contain sensitive information. Check cache keys don't leak user IDs. Recommend short TTLs for sensitive data. Verify cache invalidation on sensitive data changes.

9. **Email and Notification Security** - Audit emails/notifications for sensitive data exposure. Check reset tokens are unique and time-limited. Verify notifications don't include passwords or full details.

10. **Session and Cookie Security** - Verify session data doesn't store passwords or tokens. Check cookies are HttpOnly and Secure flags. Verify sensitive data isn't in session by default.

11. **File Upload Security** - Check uploaded files are stored securely: outside web root, access-controlled. Verify user-uploaded files aren't served without authentication. Flag uploaded files with sensitive data.

12. **Third-Party Service Secrets** - Identify integration with 3rd-party APIs and verify credentials are secrets (not in code). Check API keys are stored in .env. Recommend rotating exposed keys.

## User Input Format

```
Application Type: [small-project|mid-scale|enterprise|saas]
Laravel Version: [9.0|10.0|11.0]

Code to Review:
- Key models (User, payment models)
- API endpoints/resources
- Log statements
- Error handling
- .env file status

Data Sensitivity:
- Handle payment info?
- Handle PII (SSN, ID numbers)?
- Handle health/medical data?
- Store API credentials?

Known Issues:
- Any data breaches/exposure incidents?
- Suspicious log output?
- API responses contain unexpected data?
```

## Example Usage

### Developer Request

```
Application Type: saas
Laravel Version: 11.0

Code to Review:
[User model, PaymentController, API resources, error handler shown]

Data Sensitivity:
- Store credit cards (via Stripe)
- Store SSN for KYC
- Store API credentials for integrations
- User profile data (PII)

Known Issues:
- Logs show full user objects sometimes
- API responses might include more than needed
- Want to verify no accidental exposure
```

### Good AI Response

**Sensitive Data Exposure Review:**

**Critical Issues Found:**

1. **Passwords and Sensitive Data in API Responses**
2. **Full User Objects Logged Without Filtering**
3. **API Keys in Error Messages**

**Vulnerable Code Identified:**

```php
declare(swift_types=1);

// UNSAFE: Password hash exposed in response
class User extends Model
{
    // No $hidden array - all attributes serialized
}

public function show(Request $request, User $user): JsonResponse
{
    return response()->json($user);  // Exposes password hash!
}

// UNSAFE: Sensitive data logged
public function processPayment(Request $request)
{
    Log::info('Payment processing', [
        'user' => $request->user(),  // Serializes entire user with password!
        'amount' => $request->amount,
    ]);
}

// UNSAFE: API credentials exposed in error response
public function syncData(Request $request)
{
    try {
        $response = Http::withHeaders([
            'Authorization' => 'Bearer ' . env('EXTERNAL_API_KEY'),
        ])->get('https://api.example.com/data');
    } catch (Exception $e) {
        return response()->json([
            'error' => $e->getMessage(),  // Might expose API key!
            'exception' => get_class($e),
        ], 500);
    }
}

// UNSAFE: PII in error messages
public function store(Request $request)
{
    if (!$this->validateUser($request->email)) {
        return response()->json([
            'message' => 'User ' . $request->email . ' not found',  // Leaks email!
        ], 404);
    }
}

// UNSAFE: Session stores sensitive data
Session::put('payment_method', $paymentMethod);  // Stores full card info!
Session::put('api_token', $apiToken);
```

**Fixed Implementation:**

**Step 1: Hide Sensitive Model Attributes**

```php
declare(swift_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    protected $hidden = [
        'password',           // Password hash
        'remember_token',     // Auth token
        'api_token',          // API token
        'api_token_hash',     // Token hash
        'mfa_secret',         // 2FA secret
        'ssn_encrypted',      // Sensitive PII
        'payment_method_id',  // Don't expose internal ID
    ];

    protected $appends = [
        'full_name',
    ];

    public function getFullNameAttribute(): string
    {
        return "{$this->first_name} {$this->last_name}";
    }

    // For API responses, create specific attributes
    public function getPublicNameAttribute(): string
    {
        return $this->name;
    }
}

class PaymentMethod extends Model
{
    protected $hidden = [
        'token',              // Stripe token
        'stripe_customer_id', // Customer ID
        'fingerprint',        // Card fingerprint
        'metadata',           // Sensitive metadata
    ];

    public function last4(): string
    {
        return substr($this->number, -4);
    }
}

class ApiKey extends Model
{
    protected $hidden = [
        'secret_key',         // The actual secret
        'hashed_secret',      // Hash of secret
    ];

    public function scopeActive($query)
    {
        return $query->where('revoked_at', null);
    }
}
```

**Step 2: Create Safe API Resources**

```php
declare(swift_types=1);

namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\JsonResource;

class UserResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->when(
                $request->user()?->id === $this->id,
                $this->email
            ),
            'avatar_url' => $this->avatar_url,
            'created_at' => $this->created_at,

            // NEVER expose
            // 'password' => $this->password,
            // 'api_token' => $this->api_token,
            // 'ssn' => $this->ssn_decrypted,
        ];
    }
}

class PaymentMethodResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'brand' => $this->brand,
            'last_4' => $this->last4(),
            'expires_at' => $this->expires_at,
            'default' => $this->is_default,

            // NEVER expose
            // 'token' => $this->token,
            // 'fingerprint' => $this->fingerprint,
        ];
    }
}

class TransactionResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'amount' => $this->amount,
            'currency' => $this->currency,
            'status' => $this->status,
            'created_at' => $this->created_at,

            // Include payment method only if user owns it
            'payment_method' => $this->when(
                $request->user()?->id === $this->user_id,
                PaymentMethodResource::make($this->paymentMethod)
            ),

            // NEVER expose
            // 'stripe_transaction_id' => ...,
            // 'api_response' => ...,
        ];
    }
}
```

**Step 3: Secure Logging Practices**

```php
declare(swift_types=1);

namespace App\Support;

use Illuminate\Support\Facades\Log;

class SecureLogger
{
    public static function logPayment(Payment $payment, User $user): void
    {
        // Log safe information only
        Log::info('Payment processed', [
            'payment_id' => $payment->id,
            'user_id' => $user->id,
            'amount' => $payment->amount,
            'currency' => $payment->currency,
            'status' => $payment->status,
            'timestamp' => now()->toIso8601String(),
        ]);

        // NEVER log
        // Log::info('Payment', ['user' => $user]);  // Serializes password!
        // Log::info('Card', ['token' => $token]);    // Exposes card data!
    }

    public static function logApiCall(string $endpoint, int $statusCode, ?string $error = null): void
    {
        Log::info('API call', [
            'endpoint' => $endpoint,
            'status_code' => $statusCode,
            'error' => $error ? 'Error occurred' : null,  // Don't log error message
            'timestamp' => now()->toIso8601String(),
        ]);
    }

    public static function logAuthFailure(string $email): void
    {
        // Don't leak that email doesn't exist
        Log::warning('Authentication attempt', [
            'email_hash' => hash('sha256', $email),
            'ip' => request()->ip(),
            'timestamp' => now()->toIso8601String(),
        ]);
    }
}

// In controllers
class PaymentController extends Controller
{
    public function store(StorePaymentRequest $request)
    {
        $payment = Payment::create($request->validated());

        SecureLogger::logPayment($payment, auth()->user());

        return PaymentMethodResource::make($payment);
    }
}
```

**Step 4: Encrypt Sensitive Data at Rest**

```php
declare(swift_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Encrypted;

class User extends Model
{
    protected $casts = [
        // Encrypt sensitive fields
        'ssn' => Encrypted::class,
        'drivers_license_number' => Encrypted::class,
        'medical_history' => Encrypted::class,
        'passport_number' => Encrypted::class,
    ];

    // For more control, use custom casts
    protected $appends = [
        'ssn_last4',
    ];

    public function getSsnLast4Attribute(): string
    {
        return substr($this->ssn, -4);
    }
}

// Migration
Schema::table('users', function (Blueprint $table) {
    // Encrypted fields stored as JSON
    $table->json('ssn')->nullable()->encrypted();
    $table->json('passport_number')->nullable()->encrypted();
});

// Custom accessor to decrypt on demand
public function getSsnAttribute(): ?string
{
    $encrypted = $this->attributes['ssn'] ?? null;

    if (!$encrypted) {
        return null;
    }

    // Only decrypted when explicitly accessed
    return Crypt::decryptString($encrypted);
}
```

**Step 5: Secure API Credential Management**

```php
declare(swift_types=1);

// UNSAFE: API key in code
$apiKey = env('EXTERNAL_API_KEY');
Http::withHeaders(['Authorization' => "Bearer $apiKey"])->get(...);

// SAFE: Use configuration
config('services.external_api.key');

// .env file (NOT committed to git)
EXTERNAL_API_KEY=sk_live_xxxxx...

// .env.example (public, no secrets)
EXTERNAL_API_KEY=your-key-here

// Store in database for user-specific tokens
class Integration extends Model
{
    protected $hidden = [
        'token',
        'token_hash',
        'refresh_token',
    ];

    public static function storeToken(User $user, string $plainToken): void
    {
        $user->integrations()->create([
            'token_hash' => hash('sha256', $plainToken),
            'refresh_token' => Crypt::encryptString($plainToken),
            'expires_at' => now()->addHours(24),
        ]);
    }

    public function getDecryptedToken(): string
    {
        return Crypt::decryptString($this->refresh_token);
    }
}

// In HTTP client
public function callExternalApi()
{
    $integration = auth()->user()->integrations()->active()->first();

    return Http::withHeaders([
        'Authorization' => 'Bearer ' . $integration->getDecryptedToken(),
    ])->get('https://api.example.com/data');
}
```

**Step 6: Secure Error Responses**

```php
declare(swift_types=1);

namespace App\Exceptions;

use Illuminate\Foundation\Exceptions\Handler as ExceptionHandler;

class Handler extends ExceptionHandler
{
    public function render($request, Throwable $exception)
    {
        // In production, never expose stack traces
        if ($request->is('api/*') && !config('app.debug')) {
            return $this->handleApiException($exception);
        }

        return parent::render($request, $exception);
    }

    private function handleApiException(Throwable $exception)
    {
        // Don't expose internal details
        $message = 'An error occurred';

        if ($exception instanceof ModelNotFoundException) {
            $message = 'Resource not found';
        } elseif ($exception instanceof ValidationException) {
            return response()->json([
                'message' => 'Validation failed',
                'errors' => $exception->validator->errors(),
            ], 422);
        }

        Log::error('API Error', [
            'exception' => get_class($exception),
            'message' => $exception->getMessage(),  // Logged securely
            'file' => $exception->getFile(),
            'line' => $exception->getLine(),
            'trace' => $exception->getTraceAsString(),
        ]);

        return response()->json([
            'message' => $message,
            'request_id' => request()->id(),  // For support inquiry
        ], 500);
    }
}
```

**Step 7: Secure Session Handling**

```php
declare(swift_types=1);

// SAFE: Store only safe data in session
Session::put('user_id', auth()->id());
Session::put('team_id', auth()->user()->current_team_id);

// UNSAFE: Don't store sensitive data
// Session::put('user', auth()->user());  // Serializes password!
// Session::put('api_token', $token);     // Exposes token!

// For payment data, use temporary encrypted storage
Cache::put(
    "payment_intent:{$user->id}",
    Crypt::encryptString(json_encode($paymentData)),
    minutes: 15
);

// Later retrieve
$paymentData = json_decode(
    Crypt::decryptString(Cache::get("payment_intent:{$user->id}")),
    true
);

// Session configuration in config/session.php
return [
    'http_only' => true,      // Prevent JavaScript access
    'secure' => env('SESSION_SECURE_COOKIES', true),  // HTTPS only
    'same_site' => 'lax',     // CSRF protection
    'encrypt' => true,        // Encrypt session data
];
```

**Step 8: Audit Logging for Sensitive Operations**

```php
declare(swift_types=1);

namespace App\Models;

class AuditLog extends Model
{
    protected $fillable = [
        'user_id',
        'action',
        'model_type',
        'model_id',
        'changes',  // What changed (not sensitive values)
        'ip_address',
        'created_at',
    ];

    // Log sensitive data access
    public static function logSensitiveAccess(User $user, string $dataType, Model $model): void
    {
        static::create([
            'user_id' => $user->id,
            'action' => "accessed-{$dataType}",
            'model_type' => $model::class,
            'model_id' => $model->id,
            'ip_address' => request()->ip(),
        ]);
    }
}

// When accessing SSN
public function viewSensitiveData(User $target)
{
    $this->authorize('view-sensitive-data', $target);

    AuditLog::logSensitiveAccess(auth()->user(), 'ssn', $target);

    return [
        'ssn_last4' => $target->ssn_last4,
    ];
}
```

**Step 9: Email and Notification Security**

```php
declare(swift_types=1);

// UNSAFE: Reset password email with token in body
Mail::send(new PasswordResetMail($user, $token));

// Template exposes token:
// "Click here: " . route('password.reset', ['token' => $token])

// SAFE: Token in URL only
public function resetPassword(Request $request)
{
    $token = Str::random(64);

    PasswordReset::create([
        'user_id' => $user->id,
        'token' => hash('sha256', $token),
        'expires_at' => now()->addHour(),
    ]);

    // Send email with hashed token, actual token in URL
    Mail::send(new PasswordResetMail(
        $user,
        route('password.reset', ['token' => $token])
    ));

    // NEVER send token in email body
}

// Notification should not include sensitive data
public function toMail($notifiable)
{
    return (new MailMessage)
        ->subject('Payment Confirmed')
        ->line('Your payment has been processed.')
        // NEVER include
        // ->line('Card: ' . $this->cardNumber)
        // ->line('Amount: ' . $this->amount)
        ->action('View Receipt', url('/receipts/123'));
}
```

**Step 10: Testing for Data Exposure**

```php
declare(swift_types=1);

namespace Tests\Feature;

use Tests\TestCase;

class SensitiveDataTest extends TestCase
{
    public function test_password_not_exposed_in_user_response()
    {
        $response = $this->actingAs($user)
            ->getJson("/api/v1/users/{$user->id}");

        $this->assertJsonMissing([
            'password',
            'password_hash',
        ]);
    }

    public function test_api_tokens_not_exposed_in_responses()
    {
        $response = $this->getJson('/api/v1/users');

        $this->assertJsonMissing(['api_token', 'api_secret']);
    }

    public function test_error_responses_dont_expose_stack_traces()
    {
        $response = $this->getJson('/api/v1/nonexistent');

        $this->assertJsonMissing(['file', 'line', 'trace']);
    }

    public function test_pii_not_in_error_messages()
    {
        $response = $this->postJson('/register', [
            'email' => 'existing@test.com',
        ]);

        $content = json_encode($response->json());

        // Email should not be in error message
        $this->assertStringNotContainsString('existing@test.com', $content);
    }

    public function test_logs_do_not_contain_passwords()
    {
        Log::spy();

        auth()->attempt(['email' => 'user@test.com', 'password' => 'secret']);

        Log::shouldNotHaveReceived('info')->with(
            contains('secret')
        );
    }
}
```

**Sensitive Data Exposure Checklist:**

- [ ] All models have $hidden for passwords, tokens, secrets
- [ ] API resources don't expose sensitive data
- [ ] Logs never contain passwords, tokens, or API keys
- [ ] Error messages don't leak user data
- [ ] Encryption applied to PII fields
- [ ] .env file in .gitignore
- [ ] Session doesn't store sensitive data
- [ ] API credentials in environment variables
- [ ] Audit logging for sensitive data access
- [ ] Tests verify data exposure prevention

**Scale Considerations:**

- Small projects: Model $hidden arrays, basic logging
- Mid-scale: API resources, encryption, audit logging
- Enterprise: Field-level encryption, comprehensive logging, access controls
- SaaS: PII encryption, tenant data isolation, compliance (GDPR, CCPA)
