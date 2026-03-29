# Security Best Practices

> This document defines the security standards AI must apply when reviewing, designing, or implementing Laravel applications. AI must reason as a security-conscious senior engineer who treats every user input as untrusted and every external surface as potentially hostile.

---

## Core Security Philosophy

- **Defense in depth**: Apply security at every layer — not just authentication.
- **Principle of least privilege**: Users, services, and processes should have only the permissions they absolutely need.
- **Never trust user input**: Validate, sanitize, and escape all input regardless of source.
- **Fail securely**: When in doubt, deny. Errors should not reveal system internals.
- **Audit everything sensitive**: Authentication events, permission changes, financial transactions must be logged.

---

## Authentication Security

### Password Handling
```php
// Always hash with bcrypt (Laravel default) — never store plain text
User::create([
    'password' => Hash::make($request->password),
]);

// Verify password
Hash::check($request->password, $user->password)

// Force re-hash when bcrypt rounds increase
if (Hash::needsRehash($user->password)) {
    $user->update(['password' => Hash::make($request->password)]);
}
```

### Sanctum Token Best Practices
- Set token expiration: `'expiration' => 60 * 24 * 30` (30 days)
- Use token abilities to scope permissions: `$token->can('orders:read')`
- Revoke tokens on logout — never just discard client-side
- Rotate tokens on sensitive operations (password change, role change)

### Login Security
- Implement rate limiting on login: `RateLimiter::for('login', ...)`
- Lock account after N failed attempts (use `laravel/breeze` throttling or custom)
- Log all failed login attempts with IP, timestamp, user identifier
- Use `remember_me` with care — link to IP or device fingerprint if high-security

### Multi-Factor Authentication
- Implement TOTP (Time-based OTP) for admin/sensitive roles
- Do not bypass MFA for API clients — require token + MFA for privileged operations

---

## Authorization Security

### Always Use Policies
```php
// Controller — never inline role checks
public function update(Request $request, Post $post): Response
{
    $this->authorize('update', $post);  // Delegates to PostPolicy
    // ...
}
```

### Policy Rules
- Every model that can be acted on must have a Policy
- Policies must check ownership, role, and tenant context (for SaaS)
- Never use `$user->role === 'admin'` inline — use `$user->hasRole('admin')` or Policy

### Gate Definitions (for non-model permissions)
```php
Gate::define('manage-billing', function (User $user) {
    return $user->hasPermission('billing.manage');
});
```

---

## SQL Injection Prevention

Laravel's Eloquent and Query Builder use PDO parameter binding by default — **never concatenate user input into raw queries**.

```php
// VULNERABLE — never do this
DB::statement("SELECT * FROM users WHERE email = '$email'");

// SAFE — parameter binding
DB::select('SELECT * FROM users WHERE email = ?', [$email]);

// SAFE — Eloquent
User::where('email', $email)->first();

// Safe raw expression with binding
User::whereRaw('LOWER(email) = ?', [strtolower($email)])->first();
```

---

## Cross-Site Scripting (XSS) Prevention

```blade
{{-- SAFE — escaped by default --}}
{{ $user->name }}
{{ $comment->body }}

{{-- DANGEROUS — only use when HTML is trusted and sanitized --}}
{!! $sanitizedHtml !!}
```

### When Using `{!! !!}`
- Only for pre-sanitized HTML (use `HTMLPurifier` or `mews/purifier` package)
- Never for user-generated content without sanitization
- Flag in code review: every `{!! !!}` must have a comment explaining why it's safe

---

## Mass Assignment Protection

```php
// VULNERABLE — $guarded = [] with no $fillable is dangerous
class User extends Model {
    protected $guarded = []; // Never in production without explicit fillable
}

// SAFE — explicit fillable
class User extends Model {
    protected $fillable = ['name', 'email', 'password'];
}

// SAFE — explicit guarded
class User extends Model {
    protected $guarded = ['id', 'is_admin', 'email_verified_at'];
}
```

---

## CSRF Protection

- Laravel CSRF middleware is enabled by default on all web routes
- Always include `@csrf` in all forms
- AJAX requests must send `X-CSRF-TOKEN` or `X-XSRF-TOKEN` header
- Exclude only specific API routes that use token authentication (Sanctum handles this)

---

## Sensitive Data Protection

### Encryption
```php
// Encrypt sensitive data before storing
$encrypted = Crypt::encryptString($sensitiveData);

// Decrypt when needed
$decrypted = Crypt::decryptString($encrypted);
```

### Model Encryption (Laravel 9+)
```php
use Illuminate\Database\Eloquent\Casts\Encrypted;

protected $casts = [
    'ssn'           => Encrypted::class,
    'bank_account'  => EncryptedString::class,
];
```

### Hidden Fields
```php
protected $hidden = ['password', 'remember_token', 'two_factor_secret'];
```

### Never Expose in Logs
- Passwords, tokens, API keys, credit card numbers, SSNs
- Personally identifiable information (PII) in logs must be masked or excluded

---

## Environment and Configuration Security

```bash
# .env must NEVER be committed to version control
# .gitignore must include:
.env
.env.*
!.env.example
```

- Production `.env` must be managed via secrets management (AWS Secrets Manager, Vault, Envoyer)
- `APP_DEBUG=false` in all non-development environments
- `APP_ENV=production` must be set — never `local` in production
- `LOG_LEVEL=error` in production (not `debug`)

---

## File Upload Security

```php
public function upload(Request $request): void
{
    $request->validate([
        'file' => ['required', 'file', 'mimes:jpg,png,pdf', 'max:10240'],
    ]);

    // Store outside public directory
    $path = $request->file('file')->store('uploads', 'private');

    // Never use original filename — generate a unique name
    $file = $request->file('file');
    $safeName = Str::uuid() . '.' . $file->getClientOriginalExtension();
    $file->storeAs('uploads', $safeName, 'private');
}
```

**Rules:**
- Validate MIME type and file extension (separately — check both)
- Store files outside the `public/` directory
- Never execute uploaded files
- Scan uploaded files for malware in high-security applications

---

## HTTPS and Security Headers

Apply security headers via middleware:

```php
// SecurityHeadersMiddleware
$response->headers->set('X-Frame-Options', 'SAMEORIGIN');
$response->headers->set('X-Content-Type-Options', 'nosniff');
$response->headers->set('X-XSS-Protection', '1; mode=block');
$response->headers->set('Referrer-Policy', 'strict-origin-when-cross-origin');
$response->headers->set('Content-Security-Policy', "default-src 'self'");
$response->headers->set('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
```

---

## AI Behavior Rules for Security Tasks

1. Always flag any raw SQL query that includes user input without binding
2. Flag every `{!! !!}` usage and verify it has proper sanitization
3. Verify every controller method has corresponding Policy authorization
4. Check `.env` handling — flag any hardcoded credentials
5. Flag `APP_DEBUG=true` references that might leak into production config
6. Verify file uploads validate both MIME type and extension
7. Recommend rate limiting on all public-facing endpoints
8. Flag any sensitive data that appears in log statements
