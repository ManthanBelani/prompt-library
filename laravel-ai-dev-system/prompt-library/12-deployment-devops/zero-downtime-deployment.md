# Zero-Downtime Deployment

## What This Does
I design your zero-downtime deployment strategy—atomic deploys, safe migrations, queue draining, load balancer setup—so users never see downtime or errors while you're deploying code.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need zero-downtime deployment. Design the strategy and setup.

Current deployment:
- Tool: [[EXAMPLE: Envoyer / git pull + supervisor restart / other]]
- Hosting: [[EXAMPLE: Forge on DigitalOcean, single server]]
- Uptime requirement: [[EXAMPLE: 99.95% SLA, no scheduled downtime]]

Traffic:
- Average requests/second: [[EXAMPLE: 50 req/s]]
- Peak traffic: [[EXAMPLE: 200 req/s during business hours]]
- Geographic distribution: [[EXAMPLE: Single region]]

Deployments:
- Frequency: [[EXAMPLE: 2-5 times per week]]
- Deployment window: [[EXAMPLE: Can deploy anytime, 24/7]]
- Rollback time acceptable: [[EXAMPLE: <5 minutes]]

Infrastructure concerns:
- [[EXAMPLE: Long-running requests (file uploads, processing)]],
- [[EXAMPLE: Database migrations that might lock tables]],
- [[EXAMPLE: Queue workers that need graceful restart]],
- [[EXAMPLE: Cache warming needed after deploy]]

Give me:
1. Complete zero-downtime deployment strategy
2. How to handle database migrations safely
3. Queue worker graceful shutdown
4. How to drain in-flight requests
5. Health check setup
6. Rollback procedure if something breaks

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

I need zero-downtime deployment. Design the strategy and setup.

Current deployment:
- Tool: Envoyer
- Hosting: Forge on DigitalOcean, single server
- Uptime requirement: 99.95% SLA, no scheduled downtime

Traffic:
- Average requests/second: 50 req/s
- Peak traffic: 200 req/s during business hours
- Geographic distribution: Single region

Deployments:
- Frequency: 2-5 times per week
- Deployment window: Can deploy anytime, 24/7
- Rollback time acceptable: <5 minutes

Infrastructure concerns:
- Long-running requests (file uploads, processing)
- Database migrations that might lock tables
- Queue workers that need graceful restart
- Cache warming needed after deploy

Give me:
1. Complete zero-downtime deployment strategy
2. How to handle database migrations safely
3. Queue worker graceful shutdown
4. How to drain in-flight requests
5. Health check setup
6. Rollback procedure if something breaks
