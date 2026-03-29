# Memory Usage Optimization

## What This Does
Paste memory-heavy code or describe exhaustion errors. AI finds what's eating memory and fixes it with chunking, streaming, or refactoring.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Fix this memory problem:

**The memory-heavy code or operation:**
[[EXAMPLE: Our data export feature loads 500K product records from database and converts to CSV. PHP hits memory limit every time.]]

**PHP memory limit errors:**
[[EXAMPLE: Fatal error: Allowed memory size of 256M bytes exhausted (tried to allocate 134 MB) at ...ProductExporter.php line 45]]

**What the code is doing:**
[[EXAMPLE: Query loads all products with relationships (variants, images, descriptions). Builds massive array in memory before converting to CSV.]]

Tell me what's eating memory and how to fix it so it doesn't run out.

---

## Quick Example
> Large data export causes memory exhaustion.

Fix this memory problem:

**The memory-heavy code or operation:**
```php
$products = Product::with(['variants', 'images', 'descriptions'])
    ->where('published', true)
    ->get();  // Loads 500K rows with all relationships

$csv = array_map(fn($p) => [
    $p->id,
    $p->name,
    $p->variants()->count(),
    $p->images->count(),
    json_encode($p->descriptions),
], $products);

// Write to CSV
fputcsv($file, $csv);
```

**PHP memory limit errors:**
Fatal error: Allowed memory size of 512M bytes exhausted (tried to allocate 202 MB)

**What the code is doing:**
Product export endpoint that exports all products with variant counts and image metadata. Tries to load everything into memory before writing CSV.

Tell me what's eating memory and how to fix it so it doesn't run out.

1. **Unbounded Collection Detection** - Scan code for `->get()` on queries without limits. Flag loading entire tables into memory with `->all()`. Identify foreach loops over large collections. Recommend using `->cursor()` or `->chunk()` instead.

2. **Lazy Evaluation Usage** - Identify opportunities to use Laravel's lazy collection methods: `->lazy()`, `->lazyById()`, `->chunk()` for processing without loading entire result sets. Explain memory benefits of streaming versus batch processing.

3. **Variable Cleanup Patterns** - Review code for large variables that should be unset after use. Recommend `unset()` for explicit cleanup in long-running operations. Show how garbage collection can be triggered with `gc_collect_cycles()`.

4. **Data Chunking Strategy** - For bulk operations, show how to break into manageable chunks. Recommend chunk sizes based on available memory and data size. Document trade-offs between chunk size and processing speed.

5. **Generator Pattern Implementation** - Teach how to create generators for lazy data processing. Show comparison with array-based approaches. Demonstrate memory savings from generators handling unbounded data streams.

6. **Loop Memory Management** - Within loops, identify variables accumulating data (arrays growing per iteration). Recommend clearing or resetting accumulators periodically. Show how to batch insert/process and reset state.

7. **Long-Running Process Memory Leaks** - In queue workers, scheduled jobs, and CLI commands, identify sources of persistent memory growth: static properties accumulating data, unclosed connections, cached objects. Recommend periodic worker restarts if unavoidable.

8. **Peak Memory Profiling** - Recommend tools for measuring memory usage: `memory_get_peak_usage()`, Xdebug profiler, Blackfire. Show how to integrate profiling into development workflow to catch memory regressions.

9. **ORM Memory Efficiency** - Review Eloquent usage for memory anti-patterns: loading all relationships, loading unmapped columns, circular relationships. Recommend strategic `select()`, `with()`, and `without()` to minimize payload.

10. **String Concatenation Optimization** - Flag repeated string concatenation (e.g., in loops). Recommend using `implode()`, `sprintf()`, or output buffering instead. Calculate memory impact of large string building.

11. **Cache Memory Management** - Ensure cache keys are cleaned up and don't accumulate indefinitely. Recommend TTL policies and periodic cache flushing. Monitor in-memory caches for unbounded growth.

12. **Production Monitoring Setup** - Recommend memory monitoring in production: New Relic, Datadog, or custom metrics. Set alerts for abnormal memory growth. Document baselines for different application states.

## User Input Format

```
Application Type: [small-project|mid-scale|enterprise|saas]
Laravel Version: [9.0|10.0|11.0]
Execution Context: [web-request|queue-worker|scheduled-job|cli-command|other]

Memory Issue Details:
- Baseline memory usage (MB)?
- Peak memory usage (MB)?
- Memory limit configured (PHP/Laravel)?
- OOM errors occurring?

Code Patterns:
- Common data sources (queries, APIs, files)?
- Processing patterns (loops, aggregation, reporting)?
- Any long-running operations?

Scale:
- Typical data volume processed?
- Frequency of memory issues?
- Business impact?
```

## Example Usage

### Developer Request

```
Application Type: enterprise
Laravel Version: 11.0
Execution Context: scheduled job (daily data sync)

Memory Issue Details:
- Baseline: 40MB
- Peak: 512MB
- Limit: 512MB (running out)
- OOM errors: 2-3 times weekly

Code Patterns:
- Syncing 50K+ records from external API
- Building report aggregates
- Inserting into multiple related tables
- Long-running: 15-20 minutes

Scale:
- Typical data volume: 50K-200K records
- Frequency: Daily (once, but critical)
- Impact: Business reporting dependent on this job
```

### Good AI Response

**Analysis:**

Your sync job is hitting memory limits due to:

1. **Unbounded Data Loading**: Likely loading full dataset into memory before processing
2. **Accumulating Collections**: Building reports/aggregates in memory instead of streaming
3. **Peak Memory = Configured Limit**: No safety margin, causing OOM on data spikes
4. **Long Duration**: 15-20 minutes increases chance of memory fragmentation

**Optimized Implementation:**

**Step 1: Lazy Collection Processing**

Before:
```php
declare(strict_types=1);

public function handle(): int
{
    // Loads 50K+ records into memory at once
    $records = $this->fetchFromAPI();

    $aggregates = [];
    foreach ($records as $record) {
        $aggregates[$record['type']] = ($aggregates[$record['type']] ?? 0) + $record['amount'];
    }

    return 0;
}

private function fetchFromAPI(): array
{
    $all = [];
    $page = 1;

    while (true) {
        $response = Http::get('api/data', ['page' => $page]);
        $data = $response->json('data');

        if (empty($data)) break;

        $all = array_merge($all, $data);
        $page++;
    }

    return $all;
}
```

After:
```php
declare(strict_types=1);

use Generator;

public function handle(): int
{
    $this->logMemory('Start');

    $aggregates = [];

    foreach ($this->fetchLazy() as $record) {
        $key = $record['type'];
        $aggregates[$key] = ($aggregates[$key] ?? 0) + $record['amount'];

        if (count($aggregates) > 100) {
            $this->persistAggregates($aggregates);
            $aggregates = [];
            gc_collect_cycles();
        }
    }

    if (!empty($aggregates)) {
        $this->persistAggregates($aggregates);
    }

    $this->logMemory('End');
    return 0;
}

private function fetchLazy(): Generator
{
    $page = 1;

    while (true) {
        $this->logMemory("Fetching page {$page}");

        $response = Http::get('api/data', ['page' => $page]);
        $data = $response->json('data');

        if (empty($data)) {
            break;
        }

        foreach ($data as $record) {
            yield $record;
        }

        $page++;
        gc_collect_cycles();
    }
}

private function persistAggregates(array $aggregates): void
{
    foreach ($aggregates as $type => $amount) {
        Aggregate::updateOrCreate(
            ['type' => $type, 'date' => today()],
            ['amount' => $amount]
        );
    }
}

private function logMemory(string $label): void
{
    $peak = memory_get_peak_usage(true) / 1024 / 1024;
    $current = memory_get_usage(true) / 1024 / 1024;

    Log::info("Memory [{$label}] Current: {$current}MB, Peak: {$peak}MB");
}
```

**Step 2: Chunked Database Inserts**

Instead of batch inserting 50K records at once:

```php
declare(swift_types=1);

public function syncRecords(): void
{
    $chunkSize = 1000;
    $processed = 0;

    foreach ($this->fetchLazy() as $record) {
        $this->pending[] = $record;

        if (count($this->pending) >= $chunkSize) {
            $this->insertChunk($this->pending);
            $this->pending = [];
            gc_collect_cycles();

            $processed += $chunkSize;
            Log::info("Processed {$processed} records");
        }
    }

    if (!empty($this->pending)) {
        $this->insertChunk($this->pending);
    }
}

private function insertChunk(array $records): void
{
    Record::insert($records);
}
```

**Step 3: Cursor-Based Eloquent Processing**

When querying local database:

```php
declare(strict_types=1);

// Before: Loads all records
$records = Record::where('status', 'pending')->get();

foreach ($records as $record) {
    $record->process();
}

// After: Streams one at a time
Record::where('status', 'pending')
    ->cursor()
    ->each(function ($record) {
        $record->process();
        $record->update(['status' => 'processed']);

        // Force garbage collection periodically
        static $count = 0;
        if (++$count % 100 === 0) {
            gc_collect_cycles();
        }
    });
```

**Step 4: LazyById for Large Table Iteration**

```php
declare(strict_types=1);

public function recalculateAllMetrics(): void
{
    User::query()
        ->lazyById(batchSize: 100)
        ->each(function (User $user) {
            $user->recalculateMetrics();
            $user->save();
        });
}
```

**Step 5: Streaming CSV Generation**

For reports that would consume memory:

```php
declare(strict_types=1);

public function exportRecords(Response $response): Response
{
    $response->stream(function () {
        $handle = fopen('php://output', 'w');

        // Write header
        fputcsv($handle, ['ID', 'Name', 'Value']);

        // Stream data without loading all
        Record::query()
            ->cursor()
            ->each(function (Record $record) use ($handle) {
                fputcsv($handle, [
                    $record->id,
                    $record->name,
                    $record->value,
                ]);
            });

        fclose($handle);
    }, 200, [
        'Content-Type' => 'text/csv',
        'Content-Disposition' => 'attachment; filename=records.csv',
    ]);

    return $response;
}
```

**Step 6: Job Memory Limits**

```php
declare(strict_types=1);

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;

class LargeSyncJob implements ShouldQueue
{
    public $timeout = 1200; // 20 minutes
    public $tries = 1;

    public function middleware(): array
    {
        return [
            new class {
                public function handle($job, $next): mixed
                {
                    // Set memory limit higher but monitor
                    ini_set('memory_limit', '512M');

                    // Register handler for memory warnings
                    $memoryThreshold = 480; // 480MB
                    set_error_handler(function ($errno, $errstr) use ($memoryThreshold) {
                        if (strpos($errstr, 'memory') !== false) {
                            Log::critical('Memory critical: ' . $errstr);
                        }
                    });

                    return $next($job);
                }
            }
        ];
    }

    public function handle(): void
    {
        // Implementation with lazy loading
    }
}
```

**Step 7: Monitoring Memory in Commands**

```php
declare(swift_types=1);

namespace App\Console\Commands;

use Illuminate\Console\Command;

class SyncCommand extends Command
{
    protected $memoryCheckInterval = 100;
    protected $maxMemoryMB = 450;
    protected $processedCount = 0;

    public function handle(): int
    {
        $this->info('Starting sync...');

        foreach ($this->fetchLazy() as $record) {
            $this->processRecord($record);

            if (++$this->processedCount % $this->memoryCheckInterval === 0) {
                $this->checkMemory();
            }
        }

        return 0;
    }

    private function checkMemory(): void
    {
        $current = memory_get_usage(true) / 1024 / 1024;
        $peak = memory_get_peak_usage(true) / 1024 / 1024;

        $this->line("Progress: {$this->processedCount} records | " .
                   "Current: {$current}MB | Peak: {$peak}MB");

        if ($current > $this->maxMemoryMB) {
            $this->error("Memory limit approaching!");
            gc_collect_cycles();
        }
    }

    private function processRecord(array $record): void
    {
        // Processing logic
    }
}
```

**Step 8: Increase Memory Limit Safely**

In `artisan` bootstrap or command:

```php
// Set higher for this specific command
ini_set('memory_limit', '1024M');

// But add checks throughout
if (memory_get_usage(true) / 1024 / 1024 > 900) {
    throw new Exception('Memory limit critical');
}
```

**Expected Improvements:**

- Baseline: 40MB
- Peak with 50K records: 512MB → 80-100MB
- OOM errors: Daily → None
- Processing time: 15-20 min → 12-15 min (faster due to reduced GC pressure)
- Safety margin: 0 → 412MB headroom

**Production Configuration:**

For scheduler in `app/Console/Kernel.php`:

```php
$schedule->command('sync:records')
    ->daily()
    ->at('02:00')
    ->onOneServer();
```

Monitor the job:
```php
$schedule->command('queue:monitor')
    ->everyMinute()
    ->onOneServer();
```

**Testing Locally:**

Simulate memory pressure:

```bash
# Set lower memory limit to test chunking
php -d memory_limit=128M artisan sync:records

# Check peak usage
php -d memory_limit=128M artisan sync:records --verbose
```

**Scale Considerations:**

- At 500K records: Chunk size should be 500 (not 1000)
- At millions: Consider multi-stage processing with database stages instead of memory stages
- For SaaS per-tenant: Process one tenant at a time to isolate memory issues
