# Composer Package Analysis

## What This Does
You paste your composer.json and we'll go through every package together—what each one does, whether you're actually using it, and if any are risky or abandoned. I'll also suggest what you might be missing.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need you to analyze our composer dependencies and help me understand what we have.

Here's our composer.json require section:

[[EXAMPLE:
"laravel/framework": "^11.0",
"laravel/tinker": "^2.0",
"guzzlehttp/guzzle": "^7.8",
"stripe/stripe-php": "^13.0",
"league/flysystem-aws-s3-v3": "^3.0",
"predis/predis": "^2.2"
]]

And our require-dev:

[[EXAMPLE:
"phpunit/phpunit": "^11.0",
"laravel/pint": "^1.13",
"laravel/sail": "^1.26",
"mockery/mockery": "^1.6",
"spatie/laravel-debugbar": "^4.0"
]]

We're running Laravel [[EXAMPLE: 11.0]], PHP [[EXAMPLE: 8.3]], and we're [[EXAMPLE: a SaaS platform handling payments and user uploads]].

Questions I have: [[EXAMPLE: Is stripe-php reliable? Can we replace predis? Are there security concerns?]]

Go through each package and tell me:
1. What it does
2. If we're likely using it fully
3. Any risks or concerns
4. Suggested alternatives if there are better options
5. Any packages we're probably missing

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

I need you to analyze our composer dependencies and help me understand what we have.

Here's our composer.json require section:

"laravel/framework": "^11.0",
"laravel/tinker": "^2.0",
"guzzlehttp/guzzle": "^7.8",
"stripe/stripe-php": "^13.0",
"league/flysystem-aws-s3-v3": "^3.0",
"predis/predis": "^2.2"

And our require-dev:

"phpunit/phpunit": "^11.0",
"laravel/pint": "^1.13",
"laravel/sail": "^1.26",
"mockery/mockery": "^1.6",
"spatie/laravel-debugbar": "^4.0"

We're running Laravel 11.0, PHP 8.3, and we're a SaaS platform handling payments and user uploads.

Questions I have: Is stripe-php reliable? Can we replace predis? Are there security concerns?

Go through each package and tell me:
1. What it does
2. If we're likely using it fully
3. Any risks or concerns
4. Suggested alternatives if there are better options
5. Any packages we're probably missing
