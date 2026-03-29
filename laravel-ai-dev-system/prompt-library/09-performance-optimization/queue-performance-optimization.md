# Queue Performance Optimization

## What This Does
Describe your queue setup and any slowness. AI suggests worker config, job chunking, queue priorities, parallelism improvements.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Optimize my queue setup:

**Current queue configuration:**
[[EXAMPLE: Using Redis driver. 2 worker processes. All jobs in single queue. No priority separation.]]

**Any backlogs or slow processing:**
[[EXAMPLE: Queue is backing up during peak hours. 5000 jobs waiting to process. Workers process about 100 jobs/minute.]]

**Types of jobs and typical duration:**
[[EXAMPLE: SendEmailJob (2-3 sec each), ProcessImageJob (10-15 sec each), UpdateStatsJob (1-2 sec each). Mixes fast and slow jobs.]]

Tell me how to optimize workers, split queues, adjust concurrency, and process jobs faster.

---

## Quick Example
> Queue backing up during peak hours. Jobs piling up.

Optimize my queue setup:

**Current queue configuration:**
Using database driver (MySQL). 1 supervisor process with 4 workers. All jobs go into single "default" queue. Workers start with 1GB memory limit.

**Any backlogs or slow processing:**
Queue has 3000+ pending jobs during 9-5 business hours. Taking 45 minutes to clear after hours close. ProcessReportJob jobs are slow (30+ seconds each) and block faster SendEmailJob jobs.

**Types of jobs and typical duration:**
SendEmailJob: 2-3 seconds, 50% of jobs | ProcessReportJob: 30-40 seconds, 20% of jobs | UpdateAnalyticsJob: 1-2 seconds, 30% of jobs

Tell me how to optimize workers, split queues, adjust concurrency, and process jobs faster.

1. **Queue Separation Strategy** - Analyze job types and recommend separating queues by priority: critical (emails, notifications), standard (batch processing), low-priority (analytics, cleanup). Show how to route different jobs to different queues and configure worker pools accordingly.

2. **Worker Process Tuning** - Review queue worker configuration for: `--sleep` (idle wait time), `--timeout` (max job duration), `--tries` (retry attempts), `--backoff` (exponential backoff), `--memory` (memory limit). Provide specific values based on job characteristics and server resources.

3. **Job Payload Optimization** - Identify bloated job payloads (serialized objects, large arrays). Recommend storing references (IDs, keys) instead of full objects. Calculate memory savings by comparing serialized object sizes versus ID storage.

4. **Job Chunking and Batch Processing** - For bulk operations, recommend breaking into smaller chunks. Show how to use `Bus::batch()` for grouped job execution with progress tracking. Provide guidance on optimal chunk sizes based on job complexity.

5. **Reduce Job Frequency** - Identify jobs that run too often or redundantly. Recommend debouncing (e.g., consolidating multiple user actions into single job), rate limiting, and combining similar jobs into batches.

6. **Connection Pool Optimization** - For database-heavy jobs, verify connection pooling is configured. Recommend job middleware to manage database connections efficiently. Document connection limit and how job count should relate to it.

7. **Supervisor Configuration** - Review supervisor process management for workers. Recommend process counts, restart policies, and output log configuration. Ensure supervisor processes workers reliably across server restarts.

8. **Queue Monitoring and Metrics** - Recommend tracking: queue length, job processing time, job failure rate, worker utilization, and queue lag. Show how to extract these metrics and integrate with monitoring systems.

9. **Job Failure Handling** - Ensure failed jobs are properly handled: logged, notified, and retryable. Recommend max retry attempts and backoff strategies to prevent hammering resources on permanent failures.

10. **Memory Leak Prevention** - Flag patterns that cause memory leaks in long-running workers: unclosed database connections, accumulated objects in static properties, unbounded collections. Recommend periodic worker restarts if leaks are unavoidable.

11. **Distributed Job Processing** - For multiple servers, verify queue is shared (Redis/database). Recommend scaling workers horizontally by increasing supervisor processes across machines. Document how to balance job distribution.

12. **Graceful Shutdown Handling** - Ensure workers properly handle SIGTERM signals for graceful shutdown. Recommend timeout values that allow in-flight jobs to complete before hard termination.

## User Input Format

```
Application Type: [small-project|mid-scale|enterprise|saas]
Laravel Version: [9.0|10.0|11.0]
Queue Driver: [redis|database|sqs|other]

Current Queue Workload:
- Job types and frequency (jobs/hour)?
- Average job processing time (seconds)?
- Peak queue depth?
- Job timeout issues?

Server Configuration:
- Worker count per server?
- Total server count?
- Available memory per server?
- CPU core count?

Performance Issues:
- Queue lag (seconds)?
- Job failure rate (%)?
- Memory usage trend?
- Known bottlenecks?
```

## Example Usage

### Developer Request

```
Application Type: saas
Laravel Version: 11.0
Queue Driver: redis

Current Queue Workload:
- Email notifications: 5000/hour
- PDF generation: 200/hour
- Data sync: 100/hour
- Analytics: 10000/hour
- Total: 15300/hour

Average job processing time:
- Email: 2 seconds
- PDF: 30 seconds
- Sync: 5 seconds
- Analytics: 1 second

Peak queue depth: 8000+ jobs
Job timeout issues: Occasional for PDF generation

Server Configuration:
- 2 worker processes per server
- 3 servers (6 total workers)
- 4GB RAM per server
- 4 CPU cores per server

Performance Issues:
- Queue lag: 300+ seconds during peak
- PDF jobs timeout frequently
- Memory creep on workers (1.5GB → 2GB over 8 hours)
- Failure rate: 5%
```

### Good AI Response

**Analysis:**

Your queue has critical bottlenecks:

1. **Insufficient Workers**: 6 workers handling 15K+ jobs/hour = 2.5 jobs/sec throughput, but jobs require 8+ seconds total processing on average
2. **Mixed Workload on Single Queue**: Fast (analytics, email) and slow (PDF) jobs competing for same workers
3. **Memory Leaks**: 33% memory growth in 8 hours indicates resource issues
4. **High Failure Rate**: 5% likely due to timeouts and resource exhaustion

**Recommended Architecture:**

**Step 1: Separate Queues by Priority**

```php
declare(strict_types=1);

// config/queue.php
return [
    'connections' => [
        'critical' => [
            'driver' => 'redis',
            'connection' => 'default',
            'queue' => 'critical',
            'retry_after' => 90,
            'block_for' => 5,
        ],
        'default' => [
            'driver' => 'redis',
            'connection' => 'default',
            'queue' => 'default',
            'retry_after' => 300,
            'block_for' => 5,
        ],
        'low' => [
            'driver' => 'redis',
            'connection' => 'default',
            'queue' => 'low',
            'retry_after' => 3600,
            'block_for' => 5,
        ],
    ],
];
```

**Step 2: Route Jobs to Appropriate Queues**

```php
declare(strict_types=1);

// Critical: Email notifications
namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;

class SendNotification implements ShouldQueue
{
    public $queue = 'critical';
    public $timeout = 30;
    public $tries = 5;
    public $backoff = [10, 30, 60];
}

// Standard: PDF generation
class GeneratePDF implements ShouldQueue
{
    public $queue = 'default';
    public $timeout = 120;
    public $tries = 3;
    public $backoff = [30, 60, 300];
}

// Low priority: Analytics
class SyncAnalytics implements ShouldQueue
{
    public $queue = 'low';
    public $timeout = 300;
    public $tries = 2;
    public $backoff = [60];
}
```

**Step 3: Optimize Job Payloads**

Before:
```php
class SendNotification implements ShouldQueue
{
    public function __construct(
        public User $user,              // Full user object
        public Order $order,            // Full order object
        public array $metadata,         // Large array
    ) {}

    public function handle(): void
    {
        // User and order loaded from serialized data
        Mail::to($this->user->email)->send(
            new NotificationMail($this->order)
        );
    }
}

// Job payload: ~3KB serialized
```

After:
```php
declare(strict_types=1);

class SendNotification implements ShouldQueue
{
    public function __construct(
        public int $userId,
        public int $orderId,
        public array $metadata,
    ) {}

    public function handle(): void
    {
        $user = User::findOrFail($this->userId);
        $order = Order::findOrFail($this->orderId);

        Mail::to($user->email)->send(
            new NotificationMail($order)
        );
    }
}

// Job payload: ~200 bytes
```

**Step 4: Implement Job Batching**

```php
declare(swift_types=1);

namespace App\Jobs;

use Illuminate\Bus\Batchable;
use Illuminate\Contracts\Queue\ShouldQueue;

class ProcessAnalyticsEvent implements ShouldQueue
{
    use Batchable;

    public $queue = 'low';
    public $timeout = 60;

    public function __construct(
        public int $eventId,
    ) {}

    public function handle(): void
    {
        // Process single event
        Analytics::record($this->eventId);
    }
}

// Dispatch in batches from controller
public function store(Request $request)
{
    $events = $request->validate(['events' => 'array'])['events'];

    Bus::batch(
        collect($events)
            ->map(fn($event) => new ProcessAnalyticsEvent($event['id']))
            ->all()
    )
        ->name('analytics-batch-' . now()->timestamp)
        ->dispatch();

    return response()->json(['queued' => count($events)]);
}
```

**Step 5: Worker Configuration per Queue**

Create supervisor configuration:

```ini
[program:laravel-queue-critical]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/artisan queue:work redis --queue=critical --sleep=1 --timeout=30 --tries=5 --max-jobs=100
autostart=true
autorestart=true
numprocs=4
redirect_stderr=true
stdout_logfile=/var/log/queue-critical.log

[program:laravel-queue-default]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/artisan queue:work redis --queue=default --sleep=2 --timeout=300 --tries=3 --max-jobs=50
autostart=true
autorestart=true
numprocs=6
redirect_stderr=true
stdout_logfile=/var/log/queue-default.log

[program:laravel-queue-low]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/artisan queue:work redis --queue=low --sleep=5 --timeout=300 --tries=2 --max-jobs=25
autostart=true
autorestart=true
numprocs=2
redirect_stderr=true
stdout_logfile=/var/log/queue-low.log
```

Worker breakdown:
- Critical (4 processes): 2000 emails/hour = 500/process/hour
- Default (6 processes): ~300 jobs/hour = 50/process/hour
- Low (2 processes): 10K analytics/hour = 5000/process/hour

**Step 6: Prevent Memory Leaks**

```php
declare(strict_types=1);

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\SerializesAndRestoresModelIdentifiers;

abstract class QueuedJob implements ShouldQueue
{
    use SerializesAndRestoresModelIdentifiers;

    public $timeout = 60;
    public $tries = 3;
    public $maxExceptions = 3;

    // Force worker restart after X jobs to clear memory
    public $maxJobAttempts = 100;

    protected function logMemory(): void
    {
        $memory = memory_get_peak_usage(true) / 1024 / 1024;
        \Log::debug("Queue memory: {$memory}MB");

        // If approaching limit, request restart
        if ($memory > 512) {
            \Log::warning('Memory limit approaching, worker should restart');
        }
    }
}
```

**Step 7: Queue Monitoring**

```php
declare(strict_types=1);

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\Redis;

class MonitorQueue extends Command
{
    public function handle(): int
    {
        $redis = Redis::connection();

        $queues = ['critical', 'default', 'low'];

        foreach ($queues as $queue) {
            $length = $redis->llen("queues:{$queue}");
            $this->info("{$queue}: {$length} jobs");

            if ($length > 1000) {
                $this->error("Queue {$queue} backing up!");
            }
        }

        return 0;
    }
}
```

Schedule monitoring:
```php
$schedule->command('queue:monitor')
    ->everyMinute()
    ->onOneServer();
```

**Step 8: Job Middleware for Resource Management**

```php
declare(strict_types=1);

namespace App\Http\Middleware;

use Illuminate\Queue\Middleware\RateLimitedWithRedis;

class QueueResourceMiddleware
{
    public function handle($job, $next): mixed
    {
        // Set execution deadline
        set_time_limit($job->timeout ?? 60);

        // Register shutdown handler for cleanup
        register_shutdown_function(function () {
            // Clean up resources
            gc_collect_cycles();
        });

        return $next($job);
    }
}
```

**Expected Performance Improvements:**

- Queue lag: 300s → 10-15s (95% reduction)
- Job failure rate: 5% → <0.5%
- Memory growth: 33% over 8h → <5% over 8h
- PDF timeout frequency: Occasional → Never (with 120s timeout)
- Throughput: 6 workers → 12 effective workers by specialization

**Scaling for Growth:**

If traffic increases:
1. Add more critical workers (emails are priority)
2. Add more default workers (PDFs are profitable)
3. Low-priority analytics can be batched/delayed
4. Use SQS for multi-region scaling

**Monitoring Dashboard Metrics:**

```
Queue Depth by Priority
- Critical: <10 jobs
- Default: <100 jobs
- Low: <1000 jobs

Job Processing Time P95
- Email: <5s
- PDF: <60s
- Analytics: <2s

Worker Utilization
- Target: 70-80%
```
