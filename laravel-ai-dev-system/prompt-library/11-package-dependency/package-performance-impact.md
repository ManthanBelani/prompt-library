# Package Performance Impact

## What This Does
You suspect a package is hurting performance, and I'll analyze it—tell you if it's actually the problem, what's causing the slowness, and whether to replace it, configure it differently, or use it more efficiently.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I think a package might be slowing down my app. Help me diagnose it.

Package I suspect: [[EXAMPLE: barryvdh/laravel-debugbar]]

Why I think it's slow: [[EXAMPLE: Pages take longer to load when it's enabled, seems to add 100-200ms per request]]

How I'm using it: [[EXAMPLE: In production for now, but we're trying to decide if we should disable it]]

Current setup: Laravel [[EXAMPLE: 11.0]], [[EXAMPLE: ~50 requests per second average traffic]]

What I have available:
- Profiler output or metrics: [[EXAMPLE: New Relic shows 150ms baseline, 300ms+ with debugbar]]
- Any error logs: [[EXAMPLE: No errors, just slow]]
- Request patterns: [[EXAMPLE: Mostly API calls, some dashboard views]]

Tell me:
1. Is this package actually the bottleneck or am I looking at the wrong thing?
2. If it is, what's the best way to handle it (disable, replace, or configure differently)?
3. Are there quick wins to optimize it?
4. What's the performance difference if I remove it?

---

## Quick Example
> Fully filled-in version — all [[EXAMPLE]] replaced with realistic values.

I think a package might be slowing down my app. Help me diagnose it.

Package I suspect: barryvdh/laravel-debugbar

Why I think it's slow: Pages take longer to load when it's enabled, seems to add 100-200ms per request

How I'm using it: In production for now, but we're trying to decide if we should disable it

Current setup: Laravel 11.0, ~50 requests per second average traffic

What I have available:
- Profiler output or metrics: New Relic shows 150ms baseline, 300ms+ with debugbar
- Any error logs: No errors, just slow
- Request patterns: Mostly API calls, some dashboard views

Tell me:
1. Is this package actually the bottleneck or am I looking at the wrong thing?
2. If it is, what's the best way to handle it (disable, replace, or configure differently)?
3. Are there quick wins to optimize it?
4. What's the performance difference if I remove it?
