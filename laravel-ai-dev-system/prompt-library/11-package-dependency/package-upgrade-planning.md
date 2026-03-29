# Package Upgrade Planning

## What This Does
You tell me which packages you want to upgrade and I'll give you a step-by-step safe plan—including breaking change warnings, compatibility checks, and what code changes are needed before you run composer update.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I want to upgrade some packages and need a safe plan. Here's what I'm upgrading.

Packages to upgrade:
- [[EXAMPLE: laravel/framework from ^10.0 to ^11.0]]
- [[EXAMPLE: stripe/stripe-php from ^12.0 to ^14.0]]
- [[EXAMPLE: laravel/horizon from ^5.0 to ^7.0]]

Current Laravel version: [[EXAMPLE: 10.0]]
Current PHP version: [[EXAMPLE: 8.1]]

Features that use these packages: [[EXAMPLE: Payment processing in stripe, queue monitoring via Horizon, everything routing/validation via framework]]

Can you show me:
1. Which breaking changes will affect my code
2. The safest order to upgrade
3. What code I need to change before running composer update
4. How to test after each upgrade
5. If any of these upgrades require other package updates

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

I want to upgrade some packages and need a safe plan. Here's what I'm upgrading.

Packages to upgrade:
- laravel/framework from ^10.0 to ^11.0
- stripe/stripe-php from ^12.0 to ^14.0
- laravel/horizon from ^5.0 to ^7.0

Current Laravel version: 10.0
Current PHP version: 8.1

Features that use these packages: Payment processing in stripe, queue monitoring via Horizon, everything routing/validation via framework

Can you show me:
1. Which breaking changes will affect my code
2. The safest order to upgrade
3. What code I need to change before running composer update
4. How to test after each upgrade
5. If any of these upgrades require other package updates
