# Queue Worker Setup

## What This Does
I generate the complete Supervisor configuration for your queue workers, with optimal timeouts and worker counts—so your background jobs run reliably without crashing or hanging.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need to set up queue workers in production. Give me the complete Supervisor config and setup steps.

Queue setup:
- Driver: [[EXAMPLE: Redis]]
- Queue names: [[EXAMPLE: default, emails, payments]]
- Expected jobs per day: [[EXAMPLE: ~10,000 total]]

Server:
- Hosting: [[EXAMPLE: Forge on DigitalOcean]]
- Vhost: [[EXAMPLE: myapp.com]]
- Supervisor available: [[EXAMPLE: yes, already installed]]
- Available memory: [[EXAMPLE: 2GB total, can dedicate 500MB to workers]]

Job types and timeouts:
- [[EXAMPLE: Email jobs (30 seconds)]],
- [[EXAMPLE: Payment processing (60 seconds)]],
- [[EXAMPLE: Image processing (120 seconds)]]

Concerns:
- [[EXAMPLE: Jobs sometimes hang and need to be killed automatically]]
- [[EXAMPLE: Lost jobs during restarts should be retried]]
- [[EXAMPLE: Need to scale workers up if queue depth increases]]

Give me:
1. Supervisor configuration for queue workers
2. How many workers to run for each queue
3. Timeout settings for each job type
4. How to monitor workers
5. How to restart workers safely

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

I need to set up queue workers in production. Give me the complete Supervisor config and setup steps.

Queue setup:
- Driver: Redis
- Queue names: default, emails, payments
- Expected jobs per day: ~10,000 total

Server:
- Hosting: Forge on DigitalOcean
- Vhost: myapp.com
- Supervisor available: yes, already installed
- Available memory: 2GB total, can dedicate 500MB to workers

Job types and timeouts:
- Email jobs (30 seconds)
- Payment processing (60 seconds)
- Image processing (120 seconds)

Concerns:
- Jobs sometimes hang and need to be killed automatically
- Lost jobs during restarts should be retried
- Need to scale workers up if queue depth increases

Give me:
1. Supervisor configuration for queue workers
2. How many workers to run for each queue
3. Timeout settings for each job type
4. How to monitor workers
5. How to restart workers safely
