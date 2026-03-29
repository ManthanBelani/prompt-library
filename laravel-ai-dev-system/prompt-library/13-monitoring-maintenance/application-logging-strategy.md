# Application Logging Strategy

## What This Does
I design your logging strategy—what events matter, log levels, which channels to use, how to structure data—so production logs actually help you understand what's happening and debug issues fast.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Design a logging strategy for my Laravel app.

App context:
- Type: [[EXAMPLE: SaaS platform with user authentication, payments, data exports]]
- Traffic: [[EXAMPLE: ~50 requests/second average]]
- Critical functions: [[EXAMPLE: Payment processing, user authentication, data synchronization]]

What matters most to log:
- [[EXAMPLE: All failed payment attempts with user ID]]
- [[EXAMPLE: Authentication failures (failed logins)]]
- [[EXAMPLE: Data export completion (success/failure)]]
- [[EXAMPLE: Background job failures]]
- [[EXAMPLE: API rate limit hits]]
- [[EXAMPLE: Long-running requests (>5 seconds)]]

Current logging:
- Log driver: [[EXAMPLE: daily file logs, stored in storage/logs/]]
- Log level: [[EXAMPLE: debug in dev, notice in production]]
- Retention: [[EXAMPLE: unsure, logs are piling up]]

Desired setup:
- [[EXAMPLE: Application logs to daily files]]
- [[EXAMPLE: Error logs to Slack for alerts]]
- [[EXAMPLE: All logs to external service (Sentry/DataDog)]]
- [[EXAMPLE: Request ID correlation across log entries]]

Compliance/privacy:
- [[EXAMPLE: PII data (names, emails, addresses) must not be logged]]
- [[EXAMPLE: Credit card info must never appear in logs]]
- [[EXAMPLE: User passwords never logged]]

Give me:
1. Logging configuration (config/logging.php changes)
2. How to log at each level (debug, info, warning, error, critical)
3. Structured logging with context
4. Log channel setup (files, Slack, external services)
5. Log rotation and cleanup
6. Request ID tracking

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Design a logging strategy for my Laravel app.

App context:
- Type: SaaS platform with user authentication, payments, data exports
- Traffic: ~50 requests/second average
- Critical functions: Payment processing, user authentication, data synchronization

What matters most to log:
- All failed payment attempts with user ID
- Authentication failures (failed logins)
- Data export completion (success/failure)
- Background job failures
- API rate limit hits
- Long-running requests (>5 seconds)

Current logging:
- Log driver: daily file logs, stored in storage/logs/
- Log level: debug in dev, notice in production
- Retention: unsure, logs are piling up

Desired setup:
- Application logs to daily files
- Error logs to Slack for alerts
- All logs to external service (Sentry)
- Request ID correlation across log entries

Compliance/privacy:
- PII data (names, emails, addresses) must not be logged
- Credit card info must never appear in logs
- User passwords never logged

Give me:
1. Logging configuration (config/logging.php changes)
2. How to log at each level (debug, info, warning, error, critical)
3. Structured logging with context
4. Log channel setup (files, Slack, external services)
5. Log rotation and cleanup
6. Request ID tracking
