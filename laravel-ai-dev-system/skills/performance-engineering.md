# Performance Engineering

> This document defines the performance engineering principles AI must apply when analyzing, optimizing, or reviewing Laravel application performance. AI must think systematically about bottlenecks and propose measurable, evidence-based improvements.

---

## Core Philosophy

- **Measure before optimizing**: Never optimize based on assumption. Profile first.
- **Find the bottleneck**: Optimizing anything other than the actual bottleneck wastes time and adds complexity.
- **Incremental improvement**: Make one change, measure, repeat. Never batch multiple optimizations.
- **Premature optimization is waste**: Write clear, correct code first. Optimize only when performance is insufficient.
- **Target: response time under 200ms** for web pages, **under 100ms** for API endpoints (excluding heavy computation or reports).

---

## Performance Investigation Process

### Step 1 — Profile the Request
Tools:
- **Laravel Debugbar** (development): Shows queries, memory, time per request
- **Laravel Telescope**: Slow queries, N+1 detection, job performance
- **Clockwork**: Timeline profiling for requests
- **Blackfire / Xdebug**: Deep call-stack profiling

### Step 2 — Identify the Bottleneck Category
- **Database**: Too many queries, unindexed queries, N+1, missing eager loads
- **Memory**: Loading too many Eloquent records, large arrays, file processing
- **External I/O**: Synchronous API calls, slow SMTP, third-party webhooks
- **CPU**: Heavy computation, nested loops, regex on large strings
- **Cache**: Missing cache on expensive reads, cache invalidation too aggressive
- **Queue**: Jobs blocking HTTP request cycle instead of being queued

### Step 3 — Apply Targeted Optimization

---

## Database Query Optimization

### N+1 Detection and Fix
```php
// N+1 — runs 1 + N queries
$orders = Order::all();
foreach ($orders as $order) {
    echo $order->user->name;       // Query per order
    echo $order->items->count();   // Query per order
}

// Fix — eager load relationships
$orders = Order::with(['user', 'items'])->paginate(15);
```

### Select Only Needed Columns
```php
// Bad — selects all columns
$users = User::where('is_active', true)->get();

// Good — only what is needed
$users = User::where('is_active', true)->select(['id', 'name', 'email'])->get();
```

### Use `withCount` Instead of Loading Collections for Counts
```php
// Bad — loads all items just to count
$orders->each(fn($o) => $o->items->count());

// Good
$orders = Order::withCount('items')->get();
echo $order->items_count;
```

### Chunking Large Datasets
```php
// Bad — loads all records into memory
User::all()->each(function ($user) { /* ... */ });

// Good
User::chunk(500, function ($users) {
    foreach ($users as $user) { /* ... */ }
});

// Better for pipelines
User::lazy()->each(function ($user) { /* ... */ });
```

### Raw Query for Heavy Aggregations
```php
// When Eloquent ORM overhead is too high for heavy aggregations
DB::select("
    SELECT DATE(created_at) as date, COUNT(*) as total, SUM(total_amount) as revenue
    FROM orders
    WHERE status = 'paid' AND created_at >= ?
    GROUP BY DATE(created_at)
    ORDER BY date DESC
", [now()->subDays(30)]);
```

---

## Caching Strategy

### Cache Levels (from fastest to slowest)
1. **In-memory (request-scoped)**: PHP variable, static property
2. **OPcache**: PHP opcode cache — automatic, always enabled
3. **Redis / Memcached**: Application cache, session, rate limiting
4. **Database query cache**: MySQL query cache (limited use cases)
5. **HTTP cache**: Browser cache, CDN cache, Varnish

### When to Cache
- Expensive database aggregations
- External API responses
- Configuration or settings that rarely change
- Compiled view data
- Large collection lookups (product catalog, categories)

### Cache Implementation Pattern
```php
public function getActivePlans(): Collection
{
    return Cache::remember('billing.active_plans', now()->addHours(6), function () {
        return Plan::with('features')
            ->where('is_active', true)
            ->orderBy('price')
            ->get();
    });
}
```

### Cache Invalidation Rules
- Cache must be tagged or namespaced for targeted invalidation
- Always invalidate cache on write operations that affect cached data
- Use cache events/observers to auto-invalidate when models change
- Never set infinite TTL on data that can change

### Redis Cache Tags
```php
Cache::tags(['plans', 'billing'])->remember('active_plans', 3600, fn() => /* ... */);

// Invalidate all billing-related cache
Cache::tags(['billing'])->flush();
```

---

## Queue Performance

### Rules
- Any task over ~50ms must be queued: emails, notifications, report generation, API calls, PDF creation
- Separate queues by priority: `high`, `default`, `low`, `reports`
- Use `$batchSize` and `$chunkSize` for bulk processing jobs
- Use `Bus::batch()` for parallel job execution with completion callbacks

### Queue Worker Tuning
```bash
# Production — multiple workers per queue
php artisan queue:work redis --queue=high --tries=3 --timeout=60 --sleep=1
php artisan queue:work redis --queue=default --tries=3 --timeout=120 --sleep=3
php artisan queue:work redis --queue=reports --tries=1 --timeout=600 --sleep=5
```

---

## Caching HTTP Responses

### Response Caching (for public pages)
```php
// Using spatie/laravel-responsecache or custom middleware
Route::middleware('cache.headers:public;max_age=3600;etag')->group(function () {
    Route::get('/pricing', PricingController::class);
    Route::get('/blog', BlogController::class);
});
```

### API Response Caching
- Cache expensive API responses in Redis with a short TTL (30s–5min)
- Use ETags for client-side cache validation
- Return 304 Not Modified when content has not changed

---

## Memory Optimization

```php
// Unset large variables after use
$largeCollection = Report::all();
$this->process($largeCollection);
unset($largeCollection);

// Use generators for large datasets
public function exportRows(): \Generator
{
    foreach (User::cursor() as $user) {
        yield $this->formatUser($user);
    }
}
```

---

## OPcache and Config Optimization (Production)

```bash
php artisan config:cache      # Cache config files
php artisan route:cache       # Cache route definitions
php artisan view:cache        # Cache Blade templates
php artisan event:cache       # Cache event/listener map
composer dump-autoload --optimize   # Optimize class autoloader
```

---

## Performance Benchmarking

```php
// Quick benchmark in Tinker or scripts
$start = microtime(true);
$result = SomeService::make()->heavyOperation();
$elapsed = (microtime(true) - $start) * 1000;
Log::info("Operation took {$elapsed}ms");
```

---

## AI Behavior Rules for Performance Tasks

1. Always ask for profiler output or slow query logs before proposing optimizations
2. Identify whether the bottleneck is I/O, CPU, memory, or query-related before recommending solutions
3. Never recommend caching as the first solution — fix the underlying query or logic first
4. Always include the expected performance improvement when recommending a change
5. Flag any `->get()` on an unbounded Eloquent query
6. Flag any synchronous external API call in a web request — recommend queuing
7. Propose measurable before/after metrics for every optimization suggestion
