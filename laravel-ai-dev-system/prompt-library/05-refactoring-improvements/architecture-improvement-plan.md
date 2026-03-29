# Architecture Improvement Plan

## What This Does
Analyzes your current app architecture, identifies structural problems and bottlenecks, then creates a prioritized roadmap for improvements. Balances the effort against benefit, suggesting quick wins first, then bigger changes. Works for small apps to enterprise systems.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need an architecture improvement plan for my Laravel app. Here's the current situation:

Codebase size:

[[EXAMPLE: small (under 20k lines), medium (20-100k lines), or large (100k+ lines)]]

Team size:

[[EXAMPLE: number of developers actively working on this - e.g. "3 developers", "15 developers"]]

Scale:

[[EXAMPLE: describe data/traffic - e.g. "10k users, 1M requests/month", "100k users, processing 10k orders daily"]]

Main features:

[[EXAMPLE: list the core features/domains - e.g. "user management, subscriptions, payments, email notifications, admin dashboard"]]

Current pain points:

[[EXAMPLE: describe what's hard about the codebase - e.g. "everything is in controllers, no services, 500-line controllers, can't add features without breaking things, tests are slow and flaky"]]

Current structure:

```
[[EXAMPLE: paste the app/ directory structure or describe it - e.g.:
app/
├─ Http/Controllers/ (50+ files, controllers are huge)
├─ Models/ (100+ files, mixed concerns)
├─ Services/ (scattered, no clear organization)
├─ Jobs/ (100+ jobs, hard to find what you need)
└─ Helpers/ (tangled utility functions)
]]
```

I'd like:

[[EXAMPLE: describe what you want to achieve - e.g. "faster feature development, clearer code organization, easier onboarding, better testability"]]

Please create a:
1. Current state assessment (strengths and weaknesses)
2. A prioritized improvement roadmap (phases, timeline)
3. Concrete step-by-step migration plan for the first phase
4. Suggested new directory structure
5. Success metrics to track progress

---

## Quick Example

> Our Laravel app has grown from 5 to 15 developers. Codebase is 80k lines. Feature requests that should take 2 days take a week because nobody understands how the system works. Controllers are 300-500 lines. Tests are slow. We need an architecture plan.

```
Codebase: 80k lines, growing
Team: 15 developers
Scale: 50k users, 500k daily requests
Main features: User accounts, subscriptions, billing, notifications, reporting

Current pain points:
- No clear domain separation
- Controllers are 300+ lines mixing HTTP and business logic
- Business logic scattered across models, helpers, and middleware
- No event system — side effects hardcoded everywhere
- Feature tests take 30+ seconds each and are flaky
- Adding a new feature touches 6-7 different files with unclear connections
- New developers take 2-3 weeks to understand how to add a basic feature

Current structure:
app/
├─ Http/Controllers/ (35 files, avg 400 lines)
├─ Models/ (80 files, mixed concerns)
├─ Services/ (loose collection, no organization)
├─ Jobs/ (50 files scattered)
├─ Helpers/ (helpers.php is 2000 lines)
├─ Middleware/ (custom middleware for auth, logging, etc)
└─ Commands/ (admin commands, mixed organization)

Goal: Make the codebase maintainable, help new developers onboard faster, reduce time to add features.
```
