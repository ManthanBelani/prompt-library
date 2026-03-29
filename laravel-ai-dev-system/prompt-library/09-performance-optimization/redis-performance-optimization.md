# Redis Performance Optimization

## What This Does
Describe your Redis usage. AI suggests improvements: better key design, cache tags, memory optimization, queue throughput tuning.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Optimize my Redis usage:

**How I currently use Redis:**
[[EXAMPLE: Cache driver for query results and user sessions. Also using it for the queue system.]]

**Specific slowness or high memory usage:**
[[EXAMPLE: Redis memory is spiking to 2GB during peak traffic (normal is 500MB). Some cache operations take 100+ ms.]]

**Current Redis config if you know it:**
[[EXAMPLE: Redis 6.0, single instance, 4GB max memory. No persistence enabled. Not using any key naming convention.]]

**Laravel Horizon metrics if available:**
[[EXAMPLE: Queue is processing 1000 jobs/minute, but memory usage keeps climbing. Workers are sometimes slow.]]

Review my Redis usage and suggest how to optimize key design, reduce memory, improve performance.

---

## Quick Example
> Redis memory spiking during peak traffic. Need to optimize usage.

Optimize my Redis usage:

**How I currently use Redis:**
Using Redis as cache driver for dashboard queries, user sessions, rate limiting, and queue jobs. Keys are stored with inconsistent naming like "user_prefs_123", "cache_posts_99", etc.

**Specific slowness or high memory usage:**
Redis memory grows from 500MB to 2.5GB during peak hours. After restarting it goes back down. Cache hit rate is only 40%. Some HMGET operations on large hashes take 150+ ms.

**Current Redis config if you know it:**
Redis 7.0 on a single 8GB server. No replication. Persistence is disabled. Keys never expire automatically - we don't set TTLs.

**Laravel Horizon metrics if available:**
Processing 2000 jobs/minute during peak. Queue sometimes backs up when jobs take too long. Memory usage in Horizon dashboard shows growing trend over 24 hours.

Review my Redis usage and suggest how to optimize key design, reduce memory, improve performance.

1. **Data Structure Selection** - Analyze usage patterns and recommend optimal Redis data structures: strings for simple values, hashes for object attributes, lists for ordered queues, sets for unique items, sorted sets for leaderboards/priority queues. Explain memory implications of each choice.

2. **Key Naming Convention Review** - Evaluate existing key naming schemes and recommend consistent namespacing: `{app}:{entity_type}:{entity_id}:{property}` (e.g., `app:user:123:preferences`). Document the convention and how it enables cache tag invalidation patterns.

3. **TTL Management Strategy** - Review all Redis operations for proper expiration setting. Ensure every key has a TTL appropriate to its purpose. Identify keys that persist indefinitely (which should be rare) and establish rules for expiration defaults.

4. **Memory Optimization Techniques** - Calculate memory usage by examining data structure efficiency. Recommend: compressing large objects before storage, storing only essential fields, using shorter key names, setting appropriate maxmemory policies, and monitoring memory consumption.

5. **Connection Pooling and Persistence** - For high-throughput scenarios, verify connection pooling is configured. Review `redis.conf` settings for backlog, timeout, and persistence strategy (AOF vs RDB). Recommend persistence strategy based on application requirements.

6. **Pipeline Usage for Batch Operations** - Identify scenarios where multiple Redis commands are issued sequentially. Recommend pipelining to batch commands and reduce network round trips. Show examples of pipelined operations in Laravel.

7. **Cluster Configuration for Scale** - For enterprise deployments needing high availability, document Redis Cluster setup: node count, replication factor, slot distribution, client configuration, and failover behavior. Show how Laravel's Redis connection handles cluster mode.

8. **Cache Stampede Prevention** - When high-traffic keys expire simultaneously, ensure locking mechanism is in place to prevent cache regeneration thundering herd. Recommend using `Cache::lock()` with proper timeout and retry logic.

9. **Anti-Pattern Detection** - Flag uses of Redis as persistent storage, unbounded list/set growth, storing large objects without compression, missing TTL expirations, and synchronous blocking operations. Provide alternatives for each anti-pattern.

10. **Pub/Sub Limitations Documentation** - If using Redis pub/sub, document that messages are not persisted and subscribers must be connected to receive. Recommend message queues (Laravel Queues) for guaranteed delivery instead.

11. **Monitor and Alerting Setup** - Recommend monitoring Redis memory usage, connection count, command latency, hit/miss rates, and eviction frequency. Show how to extract metrics from `INFO` command. Suggest alert thresholds for operational safety.

12. **Troubleshooting Command Reference** - Provide Redis CLI commands for diagnosing issues: `MEMORY STATS`, `SLOWLOG GET`, `INFO memory`, `INFO keyspace`. Show how to interpret results and identify problem patterns.

## User Input Format

```
Application Type: [small-project|mid-scale|enterprise|saas]
Laravel Version: [9.0|10.0|11.0]
Redis Setup: [single-instance|replica|cluster]

Current Usage:
- Cache driver? [redis|other]
- Session driver? [redis|other]
- Queue driver? [redis|other]
- Rate limiter? [redis|other]

Performance Issues:
- Memory usage (GB)?
- Current hit rate (%)?
- Key eviction events?
- Slowlog entries?

Data Patterns:
- Largest values (KB/MB)?
- Key count estimate?
- Expected throughput (ops/sec)?
```

## Example Usage

### Developer Request

```
Application Type: enterprise
Laravel Version: 11.0
Redis Setup: cluster (6 nodes, 3 replicas)

Current Usage:
- Cache driver: redis
- Session driver: redis
- Queue driver: redis
- Rate limiter: redis

Performance Issues:
- Memory usage: 12GB of 16GB
- Current hit rate: 62%
- Key eviction events: ~50/hour
- Slowlog shows 100+ commands taking >1000ms

Data Patterns:
- Largest values: ~10MB (serialized objects)
- Key count estimate: ~8 million keys
- Expected throughput: 50K ops/sec during peak
```

### Good AI Response

**Analysis:**

Your Redis cluster is showing signs of suboptimal configuration:

1. **Memory Pressure**: 75% utilization with frequent evictions indicates memory tuning needed
2. **Large Values**: 10MB objects should never be in cache; Redis is optimized for small to medium values
3. **Hit Rate**: 62% is below acceptable 85%+ for well-configured cache
4. **Slowlog**: 1000ms+ commands indicate serialization overhead or cluster communication delays

**Recommended Optimizations:**

**1. Data Structure Optimization:**

Before:
```php
// Storing entire objects - wasteful
Cache::put('user:123', serialize($user), 3600);
Cache::put('order:456', json_encode($order), 3600);
```

After:
```php
declare(strict_types=1);

// Using hash structures for object attributes
Cache::connection('redis')->hSet('user:123', [
    'id' => $user->id,
    'name' => $user->name,
    'email' => $user->email,
    'active' => $user->active ? '1' : '0',
]);
Cache::connection('redis')->expire('user:123', 3600);

// For large objects, compress
Cache::put(
    'order:456',
    gzcompress(json_encode($order), 9),
    3600
);
```

**2. Key Naming Convention Standardization:**

```php
declare(strict_types=1);

namespace App\Support;

class RedisKeyBuilder
{
    public static function userCache(int $userId): string
    {
        return "app:cache:user:{$userId}";
    }

    public static function userSession(string $sessionId): string
    {
        return "app:session:{$sessionId}";
    }

    public static function queueKey(string $queue): string
    {
        return "queue:{$queue}";
    }

    public static function rateLimit(string $identifier, string $action): string
    {
        return "ratelimit:{$action}:{$identifier}";
    }

    public static function reportKey(int $reportId): string
    {
        return "report:{$reportId}";
    }
}
```

Usage:
```php
Cache::put(RedisKeyBuilder::userCache($user->id), $data, 3600);
```

**3. TTL Strategy Configuration:**

```php
declare(strict_types=1);

// config/cache.php
return [
    'ttl' => [
        'session' => 7200,           // 2 hours
        'user' => 3600,              // 1 hour
        'query' => 300,              // 5 minutes
        'config' => 86400,           // 24 hours
        'ratelimit' => 60,           // 1 minute
        'temporary' => 120,          // 2 minutes
    ],
];

// In service class
Cache::put(
    RedisKeyBuilder::userCache($id),
    $data,
    config('cache.ttl.user')
);
```

**4. Compression for Large Values:**

```php
declare(strict_types=1);

namespace App\Support;

class RedisCompression
{
    public static function compress(mixed $data): string
    {
        return gzcompress(json_encode($data), 9);
    }

    public static function decompress(string $data): mixed
    {
        return json_decode(gzuncompress($data), true);
    }
}

// Usage
Cache::put(
    'large:report:' . $reportId,
    RedisCompression::compress($largeReport),
    3600
);

$report = RedisCompression::decompress(
    Cache::get('large:report:' . $reportId)
);
```

**5. Pipeline for Batch Operations:**

```php
declare(strict_types=1);

// Before: Multiple round trips
foreach ($users as $user) {
    Cache::put("user:{$user->id}", $user->getCache(), 3600);
}

// After: Single pipeline
Cache::connection('redis')->pipeline(function ($pipe) use ($users) {
    foreach ($users as $user) {
        $pipe->setex(
            "app:cache:user:{$user->id}",
            3600,
            json_encode($user->getCache())
        );
    }
});
```

**6. Cache Stampede Prevention with Locks:**

```php
declare(strict_types=1);

public function getUserData(int $userId): array
{
    $key = RedisKeyBuilder::userCache($userId);

    $cached = Cache::get($key);
    if ($cached) {
        return $cached;
    }

    $lock = Cache::lock("lock:{$key}", 10);

    if ($lock->block(5)) {
        try {
            $cached = Cache::get($key);
            if ($cached) {
                return $cached;
            }

            $data = $this->loadUserData($userId);
            Cache::put($key, $data, 3600);

            return $data;
        } finally {
            $lock->release();
        }
    }

    // Lock timeout - return stale data or fresh query
    return $this->loadUserData($userId);
}
```

**7. Redis Configuration Optimization:**

Update `redis.conf` for cluster nodes:

```
maxmemory 2gb
maxmemory-policy allkeys-lru
timeout 300
tcp-backlog 511
databases 16

# AOF for persistence (for session/queue data)
appendonly yes
appendfsync everysec

# Cluster settings
cluster-node-timeout 15000
cluster-replica-validity-factor 10
```

**8. Memory Monitoring and Alerts:**

```php
declare(strict_types=1);

namespace App\Console\Commands;

use Illuminate\Console\Command;

class MonitorRedisMemory extends Command
{
    public function handle(): int
    {
        $redis = Cache::connection('redis')->getRedis();
        $info = $redis->info('memory');

        $used = $info['used_memory_human'];
        $peak = $info['peak_memory_human'];
        $evicted = $info['evicted_keys'] ?? 0;

        $this->info("Redis Memory - Used: {$used}, Peak: {$peak}, Evicted: {$evicted}");

        if ($info['used_memory_percent'] > 80) {
            $this->error('Memory usage critical!');
            // Send alert
        }

        return 0;
    }
}
```

**Expected Improvements:**

- Memory usage: 12GB → 4-5GB (60% reduction via compression and optimization)
- Hit rate: 62% → 88%+ (via proper TTL and key organization)
- Evictions: 50/hour → <5/hour
- Slowlog: 1000ms+ → <50ms

**Cluster Configuration Validation:**

Run these Redis CLI commands to validate:

```bash
redis-cli -c cluster info
redis-cli -c --stat
redis-cli -c slowlog get 10
redis-cli -c info memory
```

**SaaS Multi-Tenant Consideration:**

Add tenant isolation to keys:

```php
RedisKeyBuilder::userCache($userId)
    // Should be: app:tenant:123:cache:user:456
```

Enables bulk invalidation per tenant when needed.
