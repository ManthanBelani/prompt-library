# Docker Server Setup

## What This Does
I generate your Dockerfile, docker-compose.yml, and deployment configuration so your Laravel app runs in Docker—for local dev and production with all dependencies (PHP, Nginx, MySQL, Redis, queue workers) ready to go.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need to Dockerize my Laravel app. Generate the complete setup.

App requirements:
- Laravel version: [[EXAMPLE: 11.0]]
- PHP version needed: [[EXAMPLE: 8.3]]
- Database: [[EXAMPLE: MySQL 8.0]]
- Cache: [[EXAMPLE: Redis]]
- Queue workers: [[EXAMPLE: yes, 2 workers needed]]
- Additional services: [[EXAMPLE: none / Elasticsearch / etc]]

Deployment targets:
- Development: [[EXAMPLE: Docker Desktop locally]]
- Production: [[EXAMPLE: DigitalOcean App Platform / AWS ECS / self-managed]]

Current stack:
- Package manager: [[EXAMPLE: Composer, npm]]
- Frontend build: [[EXAMPLE: Vite]]
- Web server: [[EXAMPLE: Nginx]]

Special requirements:
- Health checks: [[EXAMPLE: yes, need /health endpoint]]
- Log aggregation: [[EXAMPLE: logs to stdout/stderr]]
- Graceful shutdown: [[EXAMPLE: yes, 30 second grace period for workers]]
- Image optimization: [[EXAMPLE: multi-stage builds to minimize size]]

Give me:
1. Dockerfile for production
2. docker-compose.yml for dev and production
3. Nginx configuration
4. Queue worker configuration in Docker
5. How to build and run locally
6. How to deploy to production

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

I need to Dockerize my Laravel app. Generate the complete setup.

App requirements:
- Laravel version: 11.0
- PHP version needed: 8.3
- Database: MySQL 8.0
- Cache: Redis
- Queue workers: yes, 2 workers needed
- Additional services: none

Deployment targets:
- Development: Docker Desktop locally
- Production: DigitalOcean App Platform

Current stack:
- Package manager: Composer, npm
- Frontend build: Vite
- Web server: Nginx

Special requirements:
- Health checks: yes, need /health endpoint
- Log aggregation: logs to stdout/stderr
- Graceful shutdown: yes, 30 second grace period for workers
- Image optimization: multi-stage builds to minimize size

Give me:
1. Dockerfile for production
2. docker-compose.yml for dev and production
3. Nginx configuration
4. Queue worker configuration in Docker
5. How to build and run locally
6. How to deploy to production
