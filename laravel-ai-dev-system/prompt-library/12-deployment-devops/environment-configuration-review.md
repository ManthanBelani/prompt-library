# Environment Configuration Review

## What This Does
I review your .env and config settings to find missing values, insecure settings, and anything that could break in production. I'll tell you exactly what's wrong and how to fix it.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Review our environment configuration for production readiness.

Paste your .env file (redact any secrets):

[[EXAMPLE:
APP_NAME=MyApp
APP_ENV=production
APP_KEY=base64:xxxxx
APP_DEBUG=false
APP_URL=https://myapp.com

DB_CONNECTION=pgsql
DB_HOST=db.example.com
DB_PORT=5432
DB_DATABASE=myapp_prod
DB_USERNAME=app_user
DB_PASSWORD=xxxxx

CACHE_DRIVER=redis
REDIS_HOST=redis.example.com
REDIS_PORT=6379

QUEUE_CONNECTION=redis
QUEUE_DEFAULT=default

MAIL_MAILER=smtp
MAIL_HOST=smtp.sendgrid.net
MAIL_PORT=587
MAIL_USERNAME=apikey
MAIL_PASSWORD=xxxxx

STRIPE_PUBLIC_KEY=pk_live_xxxxx
STRIPE_SECRET_KEY=sk_live_xxxxx
]]

Current environment: [[EXAMPLE: production on Forge]]
Database: [[EXAMPLE: PostgreSQL managed on AWS RDS]]
What services are critical: [[EXAMPLE: Payments (Stripe), Email, Queue jobs]]

Questions:
1. Is this configuration secure for production?
2. Any missing environment variables I should add?
3. Any settings that could break things?
4. What should be different between staging and production?

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Review our environment configuration for production readiness.

APP_NAME=MyApp
APP_ENV=production
APP_KEY=base64:xxxxx
APP_DEBUG=false
APP_URL=https://myapp.com

DB_CONNECTION=pgsql
DB_HOST=db.example.com
DB_PORT=5432
DB_DATABASE=myapp_prod
DB_USERNAME=app_user
DB_PASSWORD=xxxxx

CACHE_DRIVER=redis
REDIS_HOST=redis.example.com
REDIS_PORT=6379

QUEUE_CONNECTION=redis
QUEUE_DEFAULT=default

MAIL_MAILER=smtp
MAIL_HOST=smtp.sendgrid.net
MAIL_PORT=587
MAIL_USERNAME=apikey
MAIL_PASSWORD=xxxxx

STRIPE_PUBLIC_KEY=pk_live_xxxxx
STRIPE_SECRET_KEY=sk_live_xxxxx

Current environment: production on Forge
Database: PostgreSQL managed on AWS RDS
What services are critical: Payments (Stripe), Email, Queue jobs

Questions:
1. Is this configuration secure for production?
2. Any missing environment variables I should add?
3. Any settings that could break things?
4. What should be different between staging and production?
