# Performance Monitoring Plan

## What This Does
I design what metrics matter for your app, which tools to use, alert thresholds, and dashboards—so you can see performance trends and catch slowdowns before users complain.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Design a performance monitoring plan for my app.

App details:
- Type: [[EXAMPLE: SaaS platform, API + web dashboard]]
- Traffic: [[EXAMPLE: 50 req/s average, 200 req/s peak]]
- Response time target: [[EXAMPLE: <500ms for 95th percentile]]
- Users: [[EXAMPLE: 5,000 concurrent, 50,000 daily]]

Critical flows to monitor:
- [[EXAMPLE: User login/authentication]]
- [[EXAMPLE: Payment processing]]
- [[EXAMPLE: Report generation]]
- [[EXAMPLE: Data export functionality]]

Monitoring tools available:
- [[EXAMPLE: New Relic / DataDog / CloudWatch / self-hosted]]
- [[EXAMPLE: Probably want to start with New Relic]]

Key metrics:
- Response time (p95, p99)
- Error rate
- Database query performance
- Cache hit rate
- Queue job duration
- Memory usage
- CPU usage

Deployment environment:
- [[EXAMPLE: Single Forge server]]
- [[EXAMPLE: PostgreSQL on managed RDS]]
- [[EXAMPLE: Redis for cache]]

Known issues:
- [[EXAMPLE: Report generation sometimes takes 30+ seconds]]
- [[EXAMPLE: Dashboard feels slow at peak times]]

Give me:
1. Core metrics to monitor
2. Alert thresholds and what triggers them
3. Dashboard setup (what to display)
4. Performance budgets (targets for each flow)
5. Tools and integration steps
6. How to analyze performance data

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Design a performance monitoring plan for my app.

App details:
- Type: SaaS platform, API + web dashboard
- Traffic: 50 req/s average, 200 req/s peak
- Response time target: <500ms for 95th percentile
- Users: 5,000 concurrent, 50,000 daily

Critical flows to monitor:
- User login/authentication
- Payment processing
- Report generation
- Data export functionality

Monitoring tools available: New Relic

Key metrics:
- Response time (p95, p99)
- Error rate
- Database query performance
- Cache hit rate
- Queue job duration
- Memory usage
- CPU usage

Known issues:
- Report generation sometimes takes 30+ seconds
- Dashboard feels slow at peak times

Give me:
1. Core metrics to monitor
2. Alert thresholds and what triggers them
3. Dashboard setup (what to display)
4. Performance budgets (targets for each flow)
5. Tools and integration steps
6. How to analyze performance data
