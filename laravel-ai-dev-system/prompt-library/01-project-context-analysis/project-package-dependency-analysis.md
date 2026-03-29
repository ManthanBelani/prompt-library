# Project Package Dependency Analysis

## What This Does
AI reviews all your Composer packages, explains what each does, and flags any security issues, redundancies, or outdated dependencies.

## How To Use
Copy the prompt below, paste your composer.json require section, then paste it to your AI.

---

## Prompt

Analyze my Composer dependencies and explain what each package does and why it matters.

**My composer.json require section:**
[[EXAMPLE:
"laravel/framework": "^11.0",
"laravel/sanctum": "^3.0",
"laravel/cashier": "^14.0",
"inertiajs/inertia-laravel": "^0.6",
"spatie/laravel-query-builder": "^5.0",
"spatie/laravel-permission": "^6.0",
"stripe/stripe-php": "^7.0",
"aws/aws-sdk-php": "^3.0",
"guzzlehttp/guzzle": "^7.0",
"predis/predis": "^2.0"
]]

**Packages I'm unsure about**
[[EXAMPLE: Why do I have both Sanctum and Passport? Is spatie/laravel-permission needed for my role system?]]

**Concerns**
[[EXAMPLE: Want to check for security vulnerabilities, see if anything is outdated, understand what each package is actually doing]]

Please analyze and tell me:
1. What each package does in plain English
2. How each one is used in my project
3. Any packages that might be redundant or unused
4. Security vulnerabilities or risks
5. Version constraints — are they too strict or too loose
6. Suggested updates or package replacements
7. Breaking changes before upgrading versions
8. How packages depend on each other

---

## Quick Example

Analyze my Composer dependencies and explain what each package does and why it matters.

**My composer.json require section:**
```
"laravel/framework": "^11.0",
"laravel/sanctum": "^3.0",
"laravel/cashier": "^14.0",
"inertiajs/inertia-laravel": "^0.6",
"spatie/laravel-query-builder": "^5.0",
"spatie/laravel-permission": "^6.0",
"stripe/stripe-php": "^7.0",
"aws/aws-sdk-php": "^3.0",
"guzzlehttp/guzzle": "^7.0",
"predis/predis": "^2.0"
```

**Packages I'm unsure about**
Why do I have both Sanctum and Passport? Is spatie/laravel-permission needed for my role system?

**Concerns**
Want to check for security vulnerabilities, see if anything is outdated, understand what each package is actually doing.

Please analyze and tell me:
1. What each package does in plain English
2. How each one is used in my project
3. Any packages that might be redundant or unused
4. Security vulnerabilities or risks
5. Version constraints — are they too strict or too loose
6. Suggested updates or package replacements
7. Breaking changes before upgrading versions
8. How packages depend on each other
