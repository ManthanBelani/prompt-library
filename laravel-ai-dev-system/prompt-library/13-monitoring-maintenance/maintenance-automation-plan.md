# Maintenance Automation Plan

## What This Does
I turn your recurring maintenance tasks into scheduled automated commands with logging and failure alerts, so database cleanup, log archival, and other housekeeping runs without thinking about it.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Automate my maintenance tasks. Tell me what should run and when.

Current manual tasks:
- [[EXAMPLE: Clean up old logs (older than 30 days)]]
- [[EXAMPLE: Clear expired password reset tokens]]
- [[EXAMPLE: Delete abandoned sessions]]
- [[EXAMPLE: Archive old audit logs to long-term storage]]
- [[EXAMPLE: Prune failed queue jobs older than 7 days]]
- [[EXAMPLE: Optimize database indexes]]
- [[EXAMPLE: Clear old cache entries]]

Setup:
- Scheduler: [[EXAMPLE: Laravel scheduler (runs via cron)]]
- Cron infrastructure: [[EXAMPLE: Forge with cron tab enabled]]
- Logging: [[EXAMPLE: each task logs success/failure]]

Frequency preferences:
- Daily cleanup: [[EXAMPLE: 2am UTC (off-peak)]]
- Weekly optimization: [[EXAMPLE: Sunday 3am]]
- Monthly archival: [[EXAMPLE: First day of month]]

Notifications:
- Success: [[EXAMPLE: silent (no notification)]]
- Failure: [[EXAMPLE: Slack alert + email]]
- Summary: [[EXAMPLE: weekly report every Monday]]

Give me:
1. All maintenance tasks to automate
2. When each should run
3. Command/code for each task
4. How to set up Laravel scheduler
5. Logging and monitoring
6. Failure alerts

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Automate my maintenance tasks. Tell me what should run and when.

Current manual tasks:
- Clean up old logs (older than 30 days)
- Clear expired password reset tokens
- Delete abandoned sessions
- Archive old audit logs to long-term storage
- Prune failed queue jobs older than 7 days
- Optimize database indexes
- Clear old cache entries

Setup:
- Scheduler: Laravel scheduler (runs via cron)
- Cron infrastructure: Forge with cron tab enabled
- Logging: each task logs success/failure

Frequency preferences:
- Daily cleanup: 2am UTC (off-peak)
- Weekly optimization: Sunday 3am
- Monthly archival: First day of month

Notifications:
- Success: silent (no notification)
- Failure: Slack alert + email
- Summary: weekly report every Monday

Give me:
1. All maintenance tasks to automate
2. When each should run
3. Command/code for each task
4. How to set up Laravel scheduler
5. Logging and monitoring
6. Failure alerts
