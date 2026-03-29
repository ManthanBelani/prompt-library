# Package Replacement Suggestions

## What This Does
You tell me about a package that's not working well for you, and I'll suggest the best alternatives with migration guidance—so you know what's easier to switch to and what's involved.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I have a package I want to replace. Here's the situation.

Package to replace: [[EXAMPLE: predis/predis]]

Why I want to replace it: [[EXAMPLE: I want to use the native PhpRedis extension instead for performance, predis is slowing down our cache layer]]

What the package does in my project: [[EXAMPLE: Handles all Redis operations for caching and sessions, used throughout the app]]

Current versions running: Laravel [[EXAMPLE: 11.0]], PHP [[EXAMPLE: 8.3]], predis [[EXAMPLE: ^2.2]]

Constraints: [[EXAMPLE: We can't have downtime, but we can deploy during off-peak hours]]

What I need to know:
1. What are the best alternatives?
2. Which is easiest to migrate to?
3. Do they have compatible APIs or will my code need changes?
4. Can I run both temporarily during migration?
5. What's the migration process?

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

I have a package I want to replace. Here's the situation.

Package to replace: predis/predis

Why I want to replace it: I want to use the native PhpRedis extension instead for performance, predis is slowing down our cache layer

What the package does in my project: Handles all Redis operations for caching and sessions, used throughout the app

Current versions running: Laravel 11.0, PHP 8.3, predis ^2.2

Constraints: We can't have downtime, but we can deploy during off-peak hours

What I need to know:
1. What are the best alternatives?
2. Which is easiest to migrate to?
3. Do they have compatible APIs or will my code need changes?
4. Can I run both temporarily during migration?
5. What's the migration process?
