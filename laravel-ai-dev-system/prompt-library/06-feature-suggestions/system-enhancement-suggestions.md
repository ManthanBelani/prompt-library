# System Enhancement Suggestions

## What This Does
Audits your technical infrastructure and suggests enhancements for reliability, security, and operational excellence — audit trails, soft deletes, rate limiting, caching strategies, error tracking, monitoring, and resilience patterns that prevent data loss and outages.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I want to improve the technical foundation and reliability of my Laravel app. Here's the current state:

Application type:

[[EXAMPLE: SaaS, marketplace, e-commerce, internal tool, API service]]

Current scale:

[[EXAMPLE: number of users, requests per month or per second, data volume - e.g. "5k users, 10M requests/month, 50GB database"]]

Tech stack:

[[EXAMPLE: describe your infrastructure - e.g. "Laravel 10, MySQL 8, Redis for sessions only, no caching strategy, single server, manual backups, no monitoring"]]

Current pain points:

[[EXAMPLE: describe what's broken or missing - e.g. "users accidentally delete data with no recovery", "don't know who changed what in the database", "errors happen silently without alerts", "slow queries during peak traffic", "API timeouts with no retry logic", "can't scale beyond single server", "no way to restore deleted data"]]

Compliance or security needs:

[[EXAMPLE: GDPR, HIPAA, SOC2, CCPA, PCI compliance, or "none yet but planning to grow"]]

Biggest technical concern:

[[EXAMPLE: "data loss", "performance degradation", "errors going unnoticed", "scaling issues", "inability to recover from mistakes"]]

Please suggest:
1. Which technical enhancements would have the biggest impact
2. Which to implement first (quick wins vs infrastructure changes)
3. How to implement each enhancement
4. Metrics to measure the improvement
5. Approximate effort and complexity

---

## Quick Example

> My SaaS app has 500 users and we've had 3 outages from bugs that should have been caught. Errors happen silently — we don't know until customers complain. No audit trail of who changed what. Deleted data is gone forever. Database is slow at peak times. What should we fix first?

```
Current Setup:
- Laravel 9, single server
- MySQL database
- File-based sessions
- No caching
- No audit logging
- Hard deletes (no recovery)
- No error monitoring
- Manual backups
- No rate limiting

Problems:
1. Data Loss: User deletes their data, no recovery possible
2. Visibility: Errors happen, nobody knows until customer complains
3. Compliance: No audit trail of changes
4. Performance: Database slow at 500 concurrent users
5. Reliability: Payment processing sometimes fails with no retry
6. Scaling: Can't add more load without rewriting for distributed system

What I need:
- Ability to recover deleted data
- Audit logging to see who changed what
- Error alerts so we know problems before users do
- Faster database queries
- Automatic retries for external APIs
- Plan to handle 2x growth
```
