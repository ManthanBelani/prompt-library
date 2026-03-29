# CI/CD Pipeline Design

## What This Does
I design your complete CI/CD pipeline—tests, code quality checks, build stages, and deployment steps—so code goes from your repo to production safely and automatically, with gates at every stage.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Design a CI/CD pipeline for my Laravel project.

Project setup:
- Repository: [[EXAMPLE: GitHub]], GitHub Actions available
- Hosting: [[EXAMPLE: Laravel Forge on DigitalOcean]]
- Branch strategy: [[EXAMPLE: main for production, develop for staging, feature branches]]

What should happen:
- On pull request to develop: [[EXAMPLE: Run tests, lint, static analysis]]
- On merge to develop: [[EXAMPLE: Deploy to staging]]
- On tag to main: [[EXAMPLE: Deploy to production with zero downtime]]

Critical checks needed:
- [[EXAMPLE: PHPUnit tests must pass]],
- [[EXAMPLE: Laravel Pint code style must pass]],
- [[EXAMPLE: PHPStan static analysis level 5+]],
- [[EXAMPLE: composer audit for security vulnerabilities]]

Infrastructure:
- Database migrations: [[EXAMPLE: must run automatically, cannot fail deployment]]
- Seeders: [[EXAMPLE: should not run in production, only staging]]
- Cache: [[EXAMPLE: artisan cache:clear needed after deploy]]
- Queue workers: [[EXAMPLE: Supervisor, need graceful reload]]

Deployment:
- Current method: [[EXAMPLE: Envoyer for zero-downtime, or simple git pull]]
- Rollback needed: [[EXAMPLE: yes, must be able to rollback to previous version]]
- Monitoring: [[EXAMPLE: Sentry, New Relic, need to track deployments]]

Give me:
1. Complete pipeline configuration (GitHub Actions YAML)
2. What runs on PR vs merge vs deploy
3. How to handle database migrations safely
4. Rollback procedure
5. How to track deployment status

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

Design a CI/CD pipeline for my Laravel project.

Project setup:
- Repository: GitHub with GitHub Actions
- Hosting: Laravel Forge on DigitalOcean
- Branch strategy: main for production, develop for staging, feature branches

What should happen:
- On pull request to develop: Run tests, lint, static analysis
- On merge to develop: Deploy to staging
- On tag to main: Deploy to production with zero downtime

Critical checks needed:
- PHPUnit tests must pass
- Laravel Pint code style must pass
- PHPStan static analysis level 5+
- composer audit for security vulnerabilities

Infrastructure:
- Database migrations: must run automatically, cannot fail deployment
- Seeders: should not run in production, only staging
- Cache: artisan cache:clear needed after deploy
- Queue workers: Supervisor, need graceful reload

Deployment:
- Current method: Envoyer for zero-downtime
- Rollback needed: yes, must be able to rollback to previous version
- Monitoring: Sentry, New Relic, need to track deployments

Give me:
1. Complete pipeline configuration (GitHub Actions YAML)
2. What runs on PR vs merge vs deploy
3. How to handle database migrations safely
4. Rollback procedure
5. How to track deployment status
