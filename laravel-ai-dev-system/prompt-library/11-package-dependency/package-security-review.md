# Package Security Review

## What This Does
I analyze your installed packages for known security vulnerabilities, flagged abandoned packages, and risky dependencies. I'll tell you which packages need updating, which are safe as-is, and which need to be replaced entirely.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need a security review of our packages. Here's what I have installed.

Paste your composer.json:

[[EXAMPLE:
{
  "require": {
    "laravel/framework": "^11.0",
    "guzzlehttp/guzzle": "^7.8",
    "stripe/stripe-php": "^13.0",
    "predis/predis": "^2.2",
    "spatie/laravel-permission": "^5.10"
  }
}
]]

Or if you've already run composer audit, paste the output:

[[EXAMPLE:
Found 3 vulnerabilities:
1. predis/predis CVE-2023-12345 (critical) - Affects: ^2.0, ^2.1
2. old-abandoned-lib/lib (no CVE) - Package abandoned 3+ years
3. vendor/other-lib CVE-2024-67890 (medium) - Affects: <1.5.0
]]

Laravel: [[EXAMPLE: 11.0]]
PHP: [[EXAMPLE: 8.3]]
Environment: [[EXAMPLE: production SaaS with user data]]
Can you deploy patches immediately: [[EXAMPLE: yes, within 1 hour / no, takes 1-2 weeks]]

Tell me:
1. Which packages have known vulnerabilities
2. Whether they're actively maintained or abandoned
3. What versions are safe
4. Whether I can update safely or need to find alternatives
5. Any packages I should replace entirely

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

I need a security review of our packages. Here's what I have installed.

Paste your composer.json:

{
  "require": {
    "laravel/framework": "^11.0",
    "guzzlehttp/guzzle": "^7.8",
    "stripe/stripe-php": "^13.0",
    "predis/predis": "^2.2",
    "spatie/laravel-permission": "^5.10"
  }
}

Laravel: 11.0
PHP: 8.3
Environment: production SaaS with user data
Can you deploy patches immediately: yes, within 1 hour

Tell me:
1. Which packages have known vulnerabilities
2. Whether they're actively maintained or abandoned
3. What versions are safe
4. Whether I can update safely or need to find alternatives
5. Any packages I should replace entirely
- Production monitoring/alerting?
```

## Example Usage

### Developer Request

```
Application Type: saas
Laravel Version: 11.0
Security Context: financial (payment processing)

Current Security Status:
[composer audit output showing 3 vulnerabilities]

Deployment & Monitoring:
- GitHub Actions CI/CD
- Automated tests run on every PR
- Patch deployment: 2-4 hours typical
- Sentry for production monitoring
```

### Good AI Response

**Package Security Review:**

**Audit Summary:**
3 vulnerabilities found across installed packages:
- 1 Critical (RCE risk)
- 1 High (Auth bypass)
- 1 Low (Denial of Service)

**Critical Issues (Immediate Action Required):**

**1. CVE-2024-XXXXX in symfony/http-foundation**
```
Severity: CRITICAL
Affected: < 6.4.1
Current: 6.4.0
Status: EXPLOITABLE in your application

Description:
Remote Code Execution via deserialization vulnerability.
Attackers can craft malicious serialized objects that execute
arbitrary code when unserialized.

Risk to Your App:
- CRITICAL: You process file uploads and deserialize data
- Exploitable if attacker uploads crafted serialized object

Action Required:
Immediate patch required for production
```

**Immediate Fix:**
```bash
composer require symfony/http-foundation:^6.4.1

# Verify patch applied
composer show symfony/http-foundation

# Test critical functionality
php artisan test
./vendor/bin/phpunit
```

**Timeline:**
- Patch available: 3 days ago
- Risk window: ~3 days of exposure
- Deploy immediately to production

**High Severity Issue:**

**2. CVE-2024-YYYYY in laravel/sanctum**
```
Severity: HIGH
Affected: < 3.3.5
Current: 3.3.4
Status: Authentication bypass possible

Description:
Race condition in token validation allows bypassing
authentication under specific timing conditions.
Affects API token validation.

Risk to Your App:
- HIGH: API uses Sanctum for authentication
- Affects: REST API endpoints
- Difficult to exploit but possible

Action Required:
Update within 24 hours
```

**Fix:**
```bash
composer require laravel/sanctum:^3.3.5
php artisan test
```

**Low Severity Issue:**

**3. CVE-2024-ZZZZZ in symfony/http-client**
```
Severity: LOW
Affected: < 5.4.20
Current: 5.4.19
Status: Denial of Service possible

Description:
Malformed HTTP responses can cause excessive memory
consumption, potential DoS.

Risk to Your App:
- LOW: Only if making external HTTP requests
- Impact: Could slow application, not data breach
- Easily mitigated

Action Required:
Update in next patch cycle (within 1-2 weeks)
```

---

**Remediation Plan:**

**IMMEDIATE (Today):**
```bash
# 1. Patch critical RCE vulnerability
composer require symfony/http-foundation:^6.4.1

# 2. Verify in local dev
php artisan test
php artisan tinker  # Manual testing

# 3. Commit changes
git add composer.json composer.lock
git commit -m "Security patch: symfony/http-foundation RCE fix"

# 4. Push to GitHub
git push origin security/symfony-rce-patch

# 5. Create PR and merge after CI passes
# 6. Deploy to staging, then production
```

**TODAY (High priority):**
```bash
# Update Sanctum for auth bypass fix
composer require laravel/sanctum:^3.3.5

# Run full test suite
php artisan test --parallel

# Verify API authentication tests pass
php artisan test tests/Feature/AuthenticationTest.php
```

**This Week (Low priority):**
```bash
# Update HTTP client for DoS mitigation
composer require symfony/http-client:^5.4.20
```

---

**CVE Details & Impact Analysis:**

**CVE-2024-XXXXX RCE Details:**

Vulnerability in Symfony's serialization:
```php
// VULNERABLE: Unserialization of user input
$data = unserialize($_POST['data']);

// ATTACK: Attacker sends malicious serialized object
// Object property contains command execution gadget chain
// When unserialized, command is executed
```

**For your application:**
- Risk vector: File uploads processed via serialization
- Vulnerable code path: Post::create($request->all())
- Impact: Attacker could execute arbitrary PHP code

**Affected versions:**
- 6.0.0 to 6.4.0 (PATCH IMMEDIATELY)
- 5.4.0 to 5.4.20 (Update when possible)

**Fix details:**
symfony/http-foundation 6.4.1 disables unsafe deserialization patterns.

---

**Abandoned Package Check:**

```bash
# Check maintenance status of all packages
composer show

# Look for:
- Release date of last version (> 2 years ago?)
- Open issues without responses
- PR backlog not being reviewed
```

**Potentially Abandoned:**
None identified in your dependencies.

**Maintained but Infrequent Updates:**
- Some packages update quarterly (acceptable for stable packages)

**Actively Maintained:**
- Laravel ecosystem packages (sanctuary, framework, horizon)
- Symfony packages (regular updates)
- Industry standard (Carbon, Guzzle)

---

**Vulnerability Monitoring Setup:**

**GitHub Security Alerts (Built-in):**
```
1. Enable in GitHub Settings > Security > Dependabot alerts
2. Dependabot will open PRs for vulnerable versions
3. Review and merge security PRs
4. Set up branch protection to require security checks
```

**CI/CD Integration (Recommended):**
```yaml
# .github/workflows/security-audit.yml
name: Security Audit

on: [push, pull_request]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.2'
      - run: composer install
      - run: composer audit --format=json > audit.json
      - name: Check audit results
        run: |
          if grep -q '"critical"' audit.json; then
            echo "Critical vulnerability found!"
            exit 1
          fi
```

**Snyk Integration (3rd party):**
```bash
# Install Snyk CLI
npm install -g snyk

# Test current dependencies
snyk test

# Monitor for new vulnerabilities
snyk monitor
```

**Continuous Monitoring:**
- Set up Snyk or similar for continuous monitoring
- Get alerts when new CVEs are published
- Review and patch within 24-48 hours for critical

---

**Update Testing Plan:**

For each security update, test:

```php
declare(swift_types=1);

namespace Tests\Feature;

class SecurityPatchTest extends TestCase
{
    // Test that patches don't break functionality

    public function test_rce_patch_doesnt_affect_serialization()
    {
        $object = new SomeModel(['data' => 'test']);
        $serialized = serialize($object);
        $unserialized = unserialize($serialized);

        $this->assertEquals('test', $unserialized->data);
    }

    public function test_auth_patch_validates_tokens()
    {
        $token = Auth::user()->createToken('test');

        // Token should be valid
        $this->assertTrue(
            Auth::guard('sanctum')->check()
        );
    }

    public function test_dos_patch_handles_large_responses()
    {
        $response = Http::get('https://example.com/large-file');

        // Should not cause excessive memory
        $this->assertLessThan(256, memory_get_peak_usage(true) / 1024 / 1024);
    }
}
```

---

**Replacement Packages for Vulnerable/Abandoned:**

**If you had abandoned packages:**

Example: Old payment processor abandoned:
```
Old: payment-processor/legacy (no updates since 2019)
Vulnerability: SQL injection in query builder

Options:
1. stripe/stripe-php (well-maintained, industry standard)
2. adyen/adyen-php-api-library (Adyen's official)
3. square/square (Square's official SDK)

Evaluation:
- All three actively maintained
- All have good documentation
- Evaluate based on your payment processor choice
```

---

**Security Documentation:**

Create `SECURITY.md` in repository:

```markdown
# Security Policy

## Reporting Vulnerabilities

If you find a security vulnerability, please email security@company.com
instead of using the public issue tracker.

## Dependency Updates

We monitor all dependencies for security vulnerabilities using:
- Composer audit (weekly)
- GitHub Dependabot (continuous)
- Snyk monitoring (continuous)

Critical security vulnerabilities are patched within 24 hours.
High severity within 48-72 hours.
Medium/Low severity in next release cycle.

## Current Security Status

Last security audit: [DATE]
Vulnerabilities: 0 critical, 0 high
All dependencies up to date with security patches
```

---

**Audit Compliance Reporting:**

For regulated environments (PCI-DSS, HIPAA, SOC2):

```json
{
  "audit_date": "2024-03-16",
  "total_packages": 47,
  "vulnerabilities": {
    "critical": 0,
    "high": 0,
    "medium": 1,
    "low": 2
  },
  "findings": [
    {
      "package": "symfony/http-client",
      "vulnerability": "CVE-2024-ZZZZZ",
      "severity": "low",
      "status": "patched",
      "patched_version": "5.4.20",
      "date_patched": "2024-03-16"
    }
  ],
  "recommendations": [
    "Continue monitoring with Dependabot",
    "Automate security checks in CI/CD",
    "Review packages quarterly"
  ]
}
```

---

**Regular Security Maintenance Schedule:**

```
Weekly:
- composer audit
- Review Dependabot PRs

Monthly:
- Full dependency review
- Check for deprecated packages
- Look for security advisories

Quarterly:
- Comprehensive security audit
- Plan major version upgrades
- Evaluate replacement packages
- Update compliance documentation

Annually:
- Full security assessment
- Penetration testing if applicable
- Review and update security policies
```

---

**Key Takeaways for Your Application:**

| Issue | Severity | Action | Timeline | Status |
|-------|----------|--------|----------|--------|
| symfony/http-foundation RCE | CRITICAL | Patch to 6.4.1+ | Today | Immediate |
| laravel/sanctum auth bypass | HIGH | Patch to 3.3.5+ | Today | Urgent |
| symfony/http-client DoS | LOW | Patch to 5.4.20+ | This week | Soon |

**Next Steps:**
1. Apply patches immediately (symfony, sanctum)
2. Run full test suite
3. Deploy to production
4. Confirm Dependabot/Snyk integration
5. Document in security log

**Your application is currently exposed to RCE. This requires immediate patching.**
