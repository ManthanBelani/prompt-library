# System Health Checks

## What This Does
I design health check endpoints for your system—what to test (database, Redis, queue, storage, APIs), what to return, and how to alert when something breaks so you catch infrastructure failures automatically.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Set up system health checks for my production app.

Dependencies to health-check:
- [[EXAMPLE: PostgreSQL database]]
- [[EXAMPLE: Redis cache]]
- [[EXAMPLE: Stripe API (payment processor)]]
- [[EXAMPLE: S3 file storage]]
- [[EXAMPLE: Queue workers (Supervisor)]]

Monitoring:
- Uptime monitor: [[EXAMPLE: use Betterstack / Pingdom / UptimeRobot / custom]]
- Check frequency: [[EXAMPLE: every 30 seconds]]
- Alert if down: [[EXAMPLE: Slack + email]]

Setup:
- Health check endpoint: [[EXAMPLE: GET /health or /api/health]]
- Include which checks: [[EXAMPLE: all above + response time, memory usage]]
- Response format: [[EXAMPLE: JSON with status and details]]

Alert thresholds:
- [[EXAMPLE: Database response >200ms = warning]]
- [[EXAMPLE: Redis response >100ms = warning]]
- [[EXAMPLE: Any dependency unreachable = critical]]
- [[EXAMPLE: Queue lag >500 jobs = warning]]

Give me:
1. Health check controller code
2. What to test and failure conditions
3. Response format (JSON structure)
4. Setup with uptime monitoring service
5. Alert rules and notifications
6. How to use with load balancers

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Set up system health checks for my production app.

Dependencies to health-check:
- PostgreSQL database
- Redis cache
- Stripe API (payment processor)
- S3 file storage
- Queue workers (Supervisor)

Monitoring:
- Uptime monitor: Betterstack
- Check frequency: every 30 seconds
- Alert if down: Slack + email

Setup:
- Health check endpoint: GET /health
- Include which checks: all above + response time, memory usage
- Response format: JSON with status and details

Alert thresholds:
- Database response >200ms = warning
- Redis response >100ms = warning
- Any dependency unreachable = critical
- Queue lag >500 jobs = warning

Give me:
1. Health check controller code
2. What to test and failure conditions
3. Response format (JSON structure)
4. Setup with uptime monitoring service
5. Alert rules and notifications
6. How to use with load balancers
