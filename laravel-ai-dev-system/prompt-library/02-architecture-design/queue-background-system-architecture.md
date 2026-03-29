# Queue & Background Job Architecture

## What This Does
AI designs a complete background job system — which tasks to queue, retry strategies, failure handling, rate limiting, and monitoring setup.

## How To Use
Copy the prompt below, list your background tasks and their requirements, then paste it to your AI.

---

## Prompt

Design a queue/background job system for my app. I need jobs planned, retries, failure handling, and monitoring.

**Tasks that should run in background**
[[EXAMPLE:
- Send emails (1000s/day)
- Generate PDFs (100s/day)
- Process CSV imports (10s/day)
- Sync external APIs (continuous)
- Send notifications
- Clear old files
- Generate reports
]]

**Criticality of each task**
[[EXAMPLE:
- Email: must succeed eventually
- PDF: can retry but user should be notified if it fails
- Import: important, user needs to know status
- API sync: should fail gracefully, not block the request
]]

**Expected volume**
[[EXAMPLE: 5000+ jobs per day. Peak at 1000/hour during business hours.]]

**External dependencies**
[[EXAMPLE: Mailgun for emails, Stripe for payments, third-party APIs for syncs.]]

**Performance requirements**
[[EXAMPLE: Emails should send within 5 minutes. Imports should complete in 10 minutes. Syncs can take longer.]]

**Monitoring needs**
[[EXAMPLE: Want to see job status, failure counts, how long jobs take, which ones fail most often.]]

Please design:
1. Queue channels and their purposes
2. Job classes for each task type
3. Retry and backoff strategies
4. Failure handling and dead-letter queue
5. Timeout settings
6. Rate limiting approach
7. Concurrent job limits (if needed)
8. Scheduled/recurring jobs (cron-like tasks)
9. Batch job processing (if needed)
10. Monitoring, alerts, and logging

---

## Quick Example

Design a queue/background job system for my app. I need jobs planned, retries, failure handling, and monitoring.

**Tasks that should run in background**
- Send emails (1000s/day)
- Generate PDFs (100s/day)
- Process CSV imports (10s/day)
- Sync external APIs (continuous)
- Send notifications
- Clear old files
- Generate reports

**Criticality of each task**
- Email: must succeed eventually
- PDF: can retry but user should be notified if it fails
- Import: important, user needs to know status
- API sync: should fail gracefully, not block the request

**Expected volume**
5000+ jobs per day. Peak at 1000/hour during business hours.

**External dependencies**
Mailgun for emails, Stripe for payments, third-party APIs for syncs.

**Performance requirements**
Emails should send within 5 minutes. Imports should complete in 10 minutes. Syncs can take longer.

**Monitoring needs**
Want to see job status, failure counts, how long jobs take, which ones fail most often.

Please design:
1. Queue channels and their purposes
2. Job classes for each task type
3. Retry and backoff strategies
4. Failure handling and dead-letter queue
5. Timeout settings
6. Rate limiting approach
7. Concurrent job limits (if needed)
8. Scheduled/recurring jobs (cron-like tasks)
9. Batch job processing (if needed)
10. Monitoring, alerts, and logging
