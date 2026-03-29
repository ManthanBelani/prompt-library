# Laravel Cache Strategy

## What This Does
Describe what's slow or expensive. AI designs a caching strategy: what to cache, TTL, invalidation, which cache driver.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Design a complete caching strategy for this slow operation:

**What's slow or expensive:**
[[EXAMPLE: Loading dashboard stats hits the database on every page load. Runs 20+ queries just to show user stats, subscription status, and activity feed.]]

**How often the data actually changes:**
[[EXAMPLE: User stats update every time they do an action (frequent). Subscription status changes rarely (when they upgrade/downgrade). Activity feed updates every second.]]

**How many users hit it simultaneously:**
[[EXAMPLE: Peak traffic is 500 concurrent users. During off-peak, maybe 50.]]

**Current cache driver:**
[[EXAMPLE: Not using any cache driver yet. Just raw database queries every time.]]

Design a caching strategy: what should be cached, for how long, how to invalidate it, and which cache driver to use.

---

## Quick Example
> Dashboard stats page is slow. Queries database every load.

Design a complete caching strategy for this slow operation:

**What's slow or expensive:**
Dashboard shows: user stats (100 queries via complex aggregations), subscription status (10 queries to check features and limits), activity feed (20 queries for related data). All 3 hit the database on every page load.

**How often the data actually changes:**
User stats and activity feed update very frequently (every few seconds as users take actions). Subscription status only changes when user upgrades/downgrades (rare, maybe once a month per user).

**How many users hit it simultaneously:**
Peak traffic during business hours: ~500 concurrent users. Off-peak: ~50 concurrent.

**Current cache driver:**
Using Redis already for sessions. No cache layer currently.

Design a caching strategy: what should be cached, for how long, how to invalidate it, and which cache driver to use.

1. **Identify Cacheable Data Categories** - Analyze the application to categorize data by mutability: static config (infinite TTL), user preferences (longer TTL), frequently accessed queries (medium TTL), real-time data (short/no cache). Distinguish between data that changes rarely versus data that changes frequently.

2. **TTL Calculation Strategy** - For each cacheable item, calculate appropriate Time-To-Live values based on: data freshness requirements, update frequency, staleness tolerance, and application SLAs. Provide specific TTL recommendations (e.g., 300s for product listings, 3600s for config, 60s for user preferences).

3. **Cache Tag Architecture** - Design tag hierarchies for cache invalidation. For example: `users.{userId}`, `posts.{postId}`, `team.{teamId}.members`. Show how to use `Cache::tags()` to invalidate related items atomically without knowing all cache keys.

4. **Cache Invalidation Strategy** - Define when and how cache gets cleared: manual invalidation on writes, event-driven invalidation via model events, scheduled background invalidation, or timestamp-based expiration. Recommend event listeners for automatic invalidation on model updates.

5. **Remember Pattern Implementation** - Recommend using `remember()` and `rememberForever()` helper methods for simple scenarios. Show comparison with manual cache checks. Provide guidance on when closure-based caching becomes unmanageable and needs formal caching infrastructure.

6. **Redis vs File Cache Selection** - Evaluate cache driver choice: File cache for small apps with single server, Redis for multi-server deployments and queue integration. Document tradeoffs in data persistence, performance, and operational complexity.

7. **Distributed Cache Considerations** - For multi-server deployments, ensure cache implementation works correctly across all instances. Flag file cache as inappropriate for distributed systems. Recommend Redis with Cluster support for enterprise scale.

8. **Cache Warming Strategy** - Identify expensive computed values that should be pre-populated. Recommend artisan commands or scheduled jobs to warm cache during off-peak hours. Show how to avoid cache stampedes with locking.

9. **Monitoring and Metrics** - Recommend tracking cache hit rates, miss rates, and invalidation frequency. Show how to add logging to measure cache effectiveness. Suggest dashboard metrics for production monitoring of cache health.

10. **Application Scale Validation** - Ensure strategy accounts for project scale: small projects may not need Redis, mid-scale projects benefit from Redis with proper TTLs, enterprise deployments need cache invalidation automation and monitoring.

11. **Cache-Aside Pattern Implementation** - For scenarios where cache retrieval might fail, implement proper fallback patterns. Show error handling when cache returns null or stale data. Recommend graceful degradation.

12. **Lock-Based Cache Stampede Prevention** - When cache expires on high-traffic routes, multiple requests might simultaneously regenerate the cached value. Recommend `Cache::lock()` to ensure only one process regenerates while others wait. Show implementation with timeout.

## User Input Format

```
Application Type: [small-project|mid-scale|enterprise|saas]
Laravel Version: [9.0|10.0|11.0]
Current Cache Driver: [file|redis|memcached|none]

Data to Cache:
- [Description of frequently accessed query/computation]
- [Expected access frequency (requests/sec)]
- [Data freshness requirement (seconds)]
- [Approximate size in KB/MB]

Current Pain Points:
- Database queries per request?
- API response time targets?
- Known bottleneck areas?

Scale Parameters:
- Daily active users?
- Concurrent users?
- Number of application servers?
```

## Example Usage

### Developer Request

```
Application Type: saas
Laravel Version: 11.0
Current Cache Driver: redis

Data to Cache:
- Tenant subscription status and features (accessed every request in middleware)
  - Expected: 100 req/sec per tenant
  - Freshness: 300 seconds acceptable
  - Size: ~2KB per tenant

- Product catalog with pricing (accessed by all users, changes daily)
  - Expected: 50 req/sec
  - Freshness: 3600 seconds acceptable
  - Size: ~500KB total

- User-specific preferences (accessed per request)
  - Expected: 100 req/sec
  - Freshness: 60 seconds acceptable
  - Size: ~1KB per user

Current Pain Points:
- 200-300 queries per request on product listing pages
- API endpoints responding in 2+ seconds
- Database CPU at 80% during peak hours
- Subscription verification causing repeated database hits

Scale Parameters:
- ~50,000 daily active users
- ~2,000 concurrent users during peak
- 4 application servers
- 1 shared database server
```

### Good AI Response

**Cache Strategy Design:**

Your application needs a three-tier caching architecture given SaaS scale:

**Tier 1: Tenant Subscription Cache (300s TTL)**

```php
declare(strict_types=1);

namespace App\Services;

use Illuminate\Support\Facades\Cache;

class SubscriptionService
{
    public function getTenantFeatures(int $tenantId): array
    {
        return Cache::tags(["tenant.{$tenantId}"])
            ->remember(
                "tenant.{$tenantId}.features",
                300,
                fn() => $this->loadFeaturesFromDatabase($tenantId)
            );
    }

    private function loadFeaturesFromDatabase(int $tenantId): array
    {
        return Tenant::query()
            ->where('id', $tenantId)
            ->with('subscription.plan.features')
            ->first()
            ?->getFeatureArray() ?? [];
    }

    public function invalidateTenant(int $tenantId): void
    {
        Cache::tags(["tenant.{$tenantId}"])->flush();
    }
}
```

**Tier 2: Product Catalog Cache (3600s TTL)**

```php
declare(strict_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    protected static function booted(): void
    {
        static::updated(function (Product $product) {
            Cache::tags(['products.all', "product.{$product->id}"])->flush();
        });

        static::deleted(function (Product $product) {
            Cache::tags(['products.all', "product.{$product->id}"])->flush();
        });
    }

    public static function getAllCached(): array
    {
        return Cache::tags(['products.all'])
            ->remember(
                'products.catalog',
                3600,
                fn() => static::select('id', 'name', 'price', 'slug')
                    ->active()
                    ->get()
                    ->toArray()
            );
    }
}
```

**Tier 3: User Preferences Cache (60s TTL)**

```php
declare(strict_types=1);

namespace App\Services;

use App\Models\User;
use Illuminate\Support\Facades\Cache;

class UserPreferenceService
{
    public function getPreferences(User $user): array
    {
        return Cache::tags(["user.{$user->id}"])
            ->remember(
                "user.{$user->id}.preferences",
                60,
                fn() => $user->preferences()->select('key', 'value')->get()->toArray()
            );
    }

    public function updatePreference(User $user, string $key, mixed $value): void
    {
        $user->preferences()->updateOrCreate(
            ['key' => $key],
            ['value' => $value]
        );

        Cache::tags(["user.{$user->id}"])->flush();
    }
}
```

**Cache Warming for Peak Hours:**

```php
declare(strict_types=1);

namespace App\Console\Commands;

use Illuminate\Console\Command;

class WarmProductCache extends Command
{
    protected $signature = 'cache:warm-products';

    public function handle(): int
    {
        $this->info('Warming product cache...');

        $lock = Cache::lock('cache:warm-products', 600);

        if (!$lock->block(5)) {
            $this->warn('Cache warming already in progress');
            return 1;
        }

        try {
            Product::getAllCached();
            $this->info('Product cache warmed successfully');
            return 0;
        } finally {
            $lock->release();
        }
    }
}
```

Schedule this in `app/Console/Kernel.php`:

```php
$schedule->command('cache:warm-products')
    ->dailyAt('06:00')
    ->onOneServer();
```

**Cache Invalidation in Middleware:**

```php
declare(strict_types=1);

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class CacheSubscriptionMiddleware
{
    public function handle(Request $request, Closure $next): mixed
    {
        $response = $next($request);

        if (auth()->check()) {
            $tenantId = auth()->user()->current_team_id;

            $request->attributes->put('tenant_id', $tenantId);
            $request->attributes->put('features',
                app('subscription')->getTenantFeatures($tenantId)
            );
        }

        return $response;
    }
}
```

**Performance Impact Projections:**

- **Before**: 200-300 queries/request, 2000ms response time
- **After**: ~5-10 queries/request, 200ms response time
- **Database Load**: 80% CPU → 15% CPU during peak
- **Cache Hit Rate Target**: 85%+ for Tier 1, 95%+ for Tier 2

**Monitoring Setup:**

Track these metrics in your APM (New Relic, DataDog):

```php
Cache::store('redis')
    ->increment('cache.hits');

Cache::store('redis')
    ->increment('cache.misses');
```

Add to `.env`:

```
CACHE_DRIVER=redis
REDIS_CACHE_DB=1
```

**Scaling Considerations:**

- For 200K+ users: Implement read replicas for product cache warming
- For multi-region: Use Redis Cluster with locality awareness
- During maintenance: Use Cache::remember() with graceful fallback to fresh queries
