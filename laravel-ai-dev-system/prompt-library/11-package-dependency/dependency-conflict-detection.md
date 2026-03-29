# Dependency Conflict Detection

## What This Does
You paste a composer error or describe a conflict and I'll diagnose what's wrong, why it happened, and give you step-by-step resolution steps—including whether to update, replace, or patch the package.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I'm getting a Composer dependency conflict and need help resolving it.

Here's the error:

[[EXAMPLE:
Your requirements:
  - laravel/framework ^11.0

laravel/framework v11.0 requires symfony/http-foundation ^7.0
stripe-php v13.0 requires symfony/http-foundation ^5.0

These requirements are conflicting with each other
]]

I was trying to: [[EXAMPLE: composer require stripe/stripe-php:^13.0]]

Current Laravel version: [[EXAMPLE: 11.0]]
Current PHP version: [[EXAMPLE: 8.3]]

What packages are conflicting and what are my options to fix it?

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

I'm getting a Composer dependency conflict and need help resolving it.

Here's the error:

Your requirements:
  - laravel/framework ^11.0

laravel/framework v11.0 requires symfony/http-foundation ^7.0
stripe-php v13.0 requires symfony/http-foundation ^5.0

These requirements are conflicting with each other

I was trying to: composer require stripe/stripe-php:^13.0

Current Laravel version: 11.0
Current PHP version: 8.3

What packages are conflicting and what are my options to fix it?
