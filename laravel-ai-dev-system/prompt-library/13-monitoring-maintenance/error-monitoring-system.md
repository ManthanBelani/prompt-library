# Error Monitoring System

## What This Does
I design your error monitoring setup—which service to use, how to configure it, what errors to ignore, and how to get alerted when production breaks—so you catch bugs before users do.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Set up error monitoring for my production app.

Monitoring tool: [[EXAMPLE: Sentry / Bugsnag / Flare / other]]
Already have account: [[EXAMPLE: yes, with Sentry project created]]

App context:
- Framework: [[EXAMPLE: Laravel 11.0]]
- Traffic: [[EXAMPLE: 50 req/s average, 200 req/s peak]]
- Users: [[EXAMPLE: 5,000 active users]]
- SLA: [[EXAMPLE: 99.9% uptime required]]

Errors to track:
- [[EXAMPLE: All exceptions in production]]
- [[EXAMPLE: Failed payments (critical)]]
- [[EXAMPLE: Failed authentication attempts]]
- [[EXAMPLE: Queue job failures]]
- [[EXAMPLE: Long-running requests (>10 seconds)]]

Errors to ignore:
- [[EXAMPLE: HTTP 404 (too noisy)]]
- [[EXAMPLE: HTTP 429 (rate limited, expected)]]
- [[EXAMPLE: TokenMismatchException (CSRF, common)]]

Alerts:
- [[EXAMPLE: Critical errors: Slack message immediately]]
- [[EXAMPLE: Error spike: If 10+ errors in 5 minutes, alert]]
- [[EXAMPLE: Daily digest: Email summary each morning]]

Setup considerations:
- [[EXAMPLE: Need to include user ID with errors for context]]
- [[EXAMPLE: Strip credit card numbers from request data]]
- [[EXAMPLE: Track deployments to correlate with errors]]

Give me:
1. Integration configuration steps
2. config/sentry.php (or equivalent) setup
3. What exceptions to ignore/filter
4. User context and custom data
5. Alert rules and notifications
6. How to test the integration

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Set up error monitoring for my production app.

Monitoring tool: Sentry
Already have account: yes, with Sentry project created

App context:
- Framework: Laravel 11.0
- Traffic: 50 req/s average, 200 req/s peak
- Users: 5,000 active users
- SLA: 99.9% uptime required

Errors to track:
- All exceptions in production
- Failed payments (critical)
- Failed authentication attempts
- Queue job failures
- Long-running requests (>10 seconds)

Errors to ignore:
- HTTP 404 (too noisy)
- HTTP 429 (rate limited, expected)
- TokenMismatchException (CSRF, common)

Alerts:
- Critical errors: Slack message immediately
- Error spike: If 10+ errors in 5 minutes, alert
- Daily digest: Email summary each morning

Setup considerations:
- Need to include user ID with errors for context
- Strip credit card numbers from request data
- Track deployments to correlate with errors

Give me:
1. Integration configuration steps
2. config/sentry.php setup
3. What exceptions to ignore/filter
4. User context and custom data
5. Alert rules and notifications
6. How to test the integration
