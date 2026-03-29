# Production Stability Review

## What This Does
I review your production setup for single points of failure, stability risks, and hardening steps—so you can identify weaknesses before they become outages.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Review my production setup for stability risks.

Current setup:
- Hosting: [[EXAMPLE: Forge on DigitalOcean, single server]]
- Database: [[EXAMPLE: PostgreSQL managed, backups enabled]]
- Cache: [[EXAMPLE: Redis on same server as app]]
- Queue: [[EXAMPLE: 2 Supervisor workers on same server]]
- Storage: [[EXAMPLE: S3 for user uploads]]
- CDN: [[EXAMPLE: CloudFlare]]

Recent incidents:
- [[EXAMPLE: Last month, Redis filled up and crashed the app]]
- [[EXAMPLE: Queue workers died silently and jobs weren't processing]]
- [[EXAMPLE: Payment processing failed due to Stripe timeout]]

Known concerns:
- [[EXAMPLE: Redis and app on same server (SPOF)]]
- [[EXAMPLE: Single server (if it goes down, everything stops)]]
- [[EXAMPLE: Queue workers not monitored]]
- [[EXAMPLE: No circuit breaker for Stripe API]]

Traffic patterns:
- Average: [[EXAMPLE: 50 req/s]]
- Peak: [[EXAMPLE: 200 req/s during business hours]]
- Acceptable downtime: [[EXAMPLE: <5 minutes per quarter]]

Give me:
1. Identify all single points of failure
2. Stability risks ranked by severity
3. Quick wins (can do this sprint)
4. Long-term improvements (need planning)
5. Monitoring/alerting gaps
6. Rollback and recovery procedures

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Review my production setup for stability risks.

Current setup:
- Hosting: Forge on DigitalOcean, single server
- Database: PostgreSQL managed, backups enabled
- Cache: Redis on same server as app
- Queue: 2 Supervisor workers on same server
- Storage: S3 for user uploads
- CDN: CloudFlare

Recent incidents:
- Last month, Redis filled up and crashed the app
- Queue workers died silently and jobs weren't processing
- Payment processing failed due to Stripe timeout

Known concerns:
- Redis and app on same server (SPOF)
- Single server (if it goes down, everything stops)
- Queue workers not monitored
- No circuit breaker for Stripe API

Traffic patterns:
- Average: 50 req/s
- Peak: 200 req/s during business hours
- Acceptable downtime: <5 minutes per quarter

Give me:
1. Identify all single points of failure
2. Stability risks ranked by severity
3. Quick wins (can do this sprint)
4. Long-term improvements (need planning)
5. Monitoring/alerting gaps
6. Rollback and recovery procedures
