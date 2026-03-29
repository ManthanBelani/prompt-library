# Deployment Preparation Guide

## What This Does
You're about to deploy and I'll give you a complete pre-deployment checklist—environment configuration, migrations, cache warming, queue workers, rollback plan. Nothing gets deployed without it being properly prepared.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I'm preparing to deploy. Give me a complete checklist and deployment guide.

Deployment environment: [[EXAMPLE: Laravel Forge production server, deployed via git push with Envoyer]]

What's changing in this deployment: [[EXAMPLE: New payment processing feature, database schema migration for orders table, queue jobs for invoice generation, new environment variables for Stripe API]]

Current setup:
- Hosting: [[EXAMPLE: Forge on DigitalOcean, single server, no load balancer]]
- Deployment method: [[EXAMPLE: Envoyer (zero-downtime), or git pull + artisan commands]]
- Web server: [[EXAMPLE: Nginx]]
- Queue workers: [[EXAMPLE: 2 workers on Supervisor for default queue]]
- Database: [[EXAMPLE: PostgreSQL on managed server, has automated backups]]
- Cache: [[EXAMPLE: Redis on same server]]

New dependencies or config: [[EXAMPLE: New env vars: STRIPE_API_KEY, STRIPE_WEBHOOK_SECRET]]

Concerns: [[EXAMPLE: Zero downtime required, new migration might lock tables, need to handle existing data]]

Give me:
1. Complete pre-deployment checklist
2. Environment setup steps
3. Migration strategy
4. Queue worker setup if needed
5. Rollback plan if something breaks
6. Post-deployment monitoring points

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

I'm preparing to deploy. Give me a complete checklist and deployment guide.

Deployment environment: Laravel Forge production server, deployed via Envoyer

What's changing in this deployment: New payment processing feature, database schema migration for orders table, queue jobs for invoice generation, new environment variables for Stripe API

Current setup:
- Hosting: Forge on DigitalOcean, single server, no load balancer
- Deployment method: Envoyer (zero-downtime)
- Web server: Nginx
- Queue workers: 2 workers on Supervisor for default queue
- Database: PostgreSQL with automated backups
- Cache: Redis on same server

New dependencies or config: New env vars: STRIPE_API_KEY, STRIPE_WEBHOOK_SECRET

Concerns: Zero downtime required, new migration might lock tables, need to handle existing data

Give me:
1. Complete pre-deployment checklist
2. Environment setup steps
3. Migration strategy
4. Queue worker setup if needed
5. Rollback plan if something breaks
6. Post-deployment monitoring points
