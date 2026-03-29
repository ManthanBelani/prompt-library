# Performance Improvement Suggestions

## What This Does
Identifies performance bottlenecks across your entire app — slow database queries, inefficient code, missing caches, synchronous operations that should be async, and infrastructure issues. Prioritizes improvements by impact to provide quick wins and long-term strategies.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I need to improve the performance of my app. Here's the current situation:

What feels slow:

[[EXAMPLE: describe what users experience - e.g. "product listing pages take 8 seconds to load", "admin dashboard page with 100 users is slow", "email sending blocks the request", "report generation times out"]]

Current metrics:

[[EXAMPLE: provide any measurements you have - e.g. "homepage load time: 5 seconds", "query count: 200+ on dashboard page", "TTFB: 1.2 seconds", "database queries log shows hundreds of queries per request"]]

Scale:

[[EXAMPLE: describe your workload - e.g. "1000 concurrent users during peak", "10M requests per month", "100GB database"]]

Tech stack:

[[EXAMPLE: describe your infrastructure - e.g. "Laravel 10, MySQL 8 on single server, no caching, no queue system, file-based sessions"]]

What's already been tried:

[[EXAMPLE: describe any optimization attempts - e.g. "added some database indexes", "tried Redis for caching but saw no improvement", "don't know what the bottleneck is"]]

Biggest bottleneck:

[[EXAMPLE: describe where you think the problem is - e.g. "I think it's database queries", "slow third-party API calls", "huge amount of data to process", "not sure where the problem is"]]

Please suggest:
1. The highest-impact performance improvements
2. Which to do first (quick wins before big refactors)
3. How to implement each improvement
4. Expected time/performance gains
5. How to measure improvement

---

## Quick Example

> Our e-commerce product listing pages take 8-10 seconds to load. With 1000 concurrent users, the database is slow. No caching strategy. We're probably doing N+1 queries. Where do I start?

```
Current Performance:
- Product listing page: 8-10 seconds (should be <2 seconds)
- Query count: 150+ database queries per page load
- Database CPU: 85% at peak traffic
- Cache: None (files cached in database)
- Queue system: None, all operations synchronous
- Infrastructure: Single server, MySQL 8, 16GB RAM

Problems:
1. N+1 queries: Loading products also loads categories, images, reviews per product
2. No caching: Same queries run every page load
3. No database indexes on commonly filtered columns
4. Image handling: Full resolution images loaded, not optimized
5. Slow third-party API: Inventory check on each product load

Expected gains:
- Eager loading + indexes: 8-10s → 1-2s
- Redis cache: Further 500ms reduction
- Async API calls: Prevent blocking on slow API
- Image optimization: 200ms savings per page
```
