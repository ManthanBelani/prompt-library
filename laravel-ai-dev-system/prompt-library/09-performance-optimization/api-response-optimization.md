# API Response Optimization

## What This Does
Describe a slow API endpoint. AI optimizes queries, response caching, payload size, eager loading, compression.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Optimize this slow API endpoint:

**The slow endpoint code:**
[[EXAMPLE: GET /api/posts - lists all blog posts with author, comments, and likes. Takes 3-4 seconds currently.]]

**Current response time:**
[[EXAMPLE: Using Postman shows 3.2 seconds average. Response is about 5MB JSON. Gets slower as more posts are added.]]

**What data it returns:**
[[EXAMPLE: Post id, title, body, author object (id, name, email), comments array with author, likes count, created_at.]]

**Any query structure details:**
[[EXAMPLE: Using pagination (50 posts per page). Eager loading author with ->with('author'). Comments are lazy-loaded causing N+1.]]

Tell me what's slow, optimize the queries, pagination, response size, and caching.

---

## Quick Example
> /api/products endpoint taking 4+ seconds.

Optimize this slow API endpoint:

**The slow endpoint code:**
```php
public function index() {
    $products = Product::with('category', 'reviews')
        ->paginate(20);

    return ProductResource::collection($products);
}
```

**Current response time:**
3.5 seconds average response time. Response payload is 2.8MB per request.

**What data it returns:**
Product: id, name, description, price, sku, category (id, name), reviews (id, rating, text, author name, author email, created_at)

**Any query structure details:**
Using Laravel Debugbar shows 45 queries per request. Reviews are not being eager loaded - accessing them in the resource causes N+1.

Tell me what's slow, optimize the queries, pagination, response size, and caching.

1. **Query Count Analysis** - Review API endpoint code to count database queries per request. Identify N+1 patterns in nested responses. Recommend eager loading strategies, field selection optimization, and query consolidation. Target single-digit query counts per endpoint.

2. **Pagination Optimization** - Analyze pagination usage and recommend appropriate page sizes based on payload size. Show cursor-based pagination for large datasets. Flag inefficient offset pagination on large result sets and recommend keyset pagination or search strategies instead.

3. **Field Selection and Sparse Fieldsets** - Recommend querying only fields needed for the response. Implement sparse fieldset patterns (JSON:API style) allowing clients to request specific fields. Calculate payload reduction from selecting fewer columns.

4. **Relationship Loading Strategy** - For nested resources, analyze depth and recommend optimizations: shallow loading (IDs only), strategic eager loading, or separate API endpoints. Prevent deeply nested responses that amplify data duplication.

5. **Response Compression** - Verify gzip or brotli compression is enabled. Ensure Laravel middleware properly compresses JSON responses. Measure compression ratio (often 70-90% for JSON). Recommend compression level tuning.

6. **HTTP Caching Headers** - Implement Cache-Control headers with appropriate max-age values. Use ETags for conditional requests. Implement Last-Modified headers. Explain cache revalidation reducing bandwidth for unchanged responses.

7. **Conditional Requests (ETags)** - Show how to generate and validate ETags. Implement 304 Not Modified responses. Calculate bandwidth savings from conditional requests returning only metadata. Explain strong vs weak ETags.

8. **Response Payload Trimming** - Identify unnecessary fields in responses: internal IDs, timestamps, metadata. Recommend excluding non-essential fields or putting in separate endpoint. Calculate payload reduction percentage.

9. **Rate Limiting Headers** - Ensure rate limiting headers (X-RateLimit-*) are sent without adding payload. Implement token bucket limiting with Redis. Show impact on API reliability and client experience.

10. **JSONAPI Format Optimization** - If using JSON:API, verify specification compliance without bloat. Check compound documents aren't loading unnecessary included resources. Optimize links metadata to prevent redundancy.

11. **Error Response Optimization** - Keep error responses minimal while informative. Don't expose stack traces in production. Structure error responses consistently. Prevent error responses from being larger than successful responses.

12. **Monitoring and Metrics** - Recommend tracking response time, payload size, query count per endpoint, cache hit rates. Set up alerts for regressions. Show how to profile endpoints in production safely.

## User Input Format

```
Application Type: [small-project|mid-scale|enterprise|saas]
Laravel Version: [9.0|10.0|11.0]
API Type: [REST|GraphQL|both]

Endpoint Details:
- Endpoint path and method?
- Expected throughput (requests/sec)?
- Typical response size (KB)?
- Current response time (ms)?

Performance Issues:
- Is response time slow (target)?
- Is payload size large?
- Database query count?
- Caching implemented?

Client Context:
- Typical network (mobile/desktop/both)?
- Expected client types?
- Any client library constraints?
```

## Example Usage

### Developer Request

```
Application Type: saas
Laravel Version: 11.0
API Type: REST

Endpoint Details:
- GET /api/v1/projects/{id}/tasks
- Expected: 100 req/sec during peak
- Current response size: 2.4MB
- Current response time: 1200ms

Performance Issues:
- Response time too slow (target: <200ms)
- Payload size huge (includes all nested data)
- Database queries: 45+ per request
- No caching implemented

Client Context:
- Mobile and desktop clients
- Native iOS/Android apps
- Web SPA
```

### Good AI Response

**Analysis:**

Your endpoint has critical performance issues:

1. **Query Explosion**: 45+ queries for single endpoint = N+1 patterns
2. **Massive Payload**: 2.4MB response uncompressed; even compressed is 300-400KB
3. **No Caching**: Same data fetched repeatedly from database
4. **Response Time**: 1200ms vs 200ms target = 6x slower than needed

**Optimized Implementation:**

**Step 1: Eager Load and Select Strategically**

Before:
```php
declare(swift_types=1);

Route::get('/api/v1/projects/{id}/tasks', function ($id) {
    $project = Project::findOrFail($id);

    return response()->json([
        'project' => $project,
        'tasks' => $project->tasks, // N+1 on subtasks
        'team' => $project->team,   // Extra query
        'members' => $project->team->members, // Another N+1
    ]);
});

// Returns all columns for all tables
// Fetches tasks, then subtasks for each task, etc.
// Response payload: 2.4MB
```

After:
```php
declare(strict_types=1);

use App\Http\Resources\ProjectTaskResource;

Route::get('/api/v1/projects/{id}/tasks', function ($id) {
    $project = Project::query()
        ->select('id', 'name', 'description', 'team_id')
        ->with([
            'tasks' => fn($q) => $q
                ->select('id', 'project_id', 'title', 'status', 'priority', 'assigned_to')
                ->orderBy('created_at', 'desc')
                ->limit(100),
            'tasks.subtasks' => fn($q) => $q
                ->select('id', 'task_id', 'title', 'status'),
            'tasks.assignee' => fn($q) => $q
                ->select('id', 'name', 'email', 'avatar_url'),
        ])
        ->findOrFail($id);

    return response()->json(
        ProjectTaskResource::make($project)
    )->header('Cache-Control', 'public, max-age=300');
});

// Now: 3 queries total
// Payload: 280KB (compressed to ~35KB)
// Time: ~80ms
```

**Step 2: Implement Sparse Fieldsets**

```php
declare(strict_types=1);

Route::get('/api/v1/projects/{id}/tasks', function ($id, Request $request) {
    $taskFields = $request->query('fields[tasks]')
        ? explode(',', $request->query('fields[tasks]'))
        : ['id', 'title', 'status', 'assigned_to'];

    $assigneeFields = $request->query('fields[assignees]')
        ? explode(',', $request->query('fields[assignees]'))
        : ['id', 'name'];

    $project = Project::query()
        ->select('id', 'name', 'description', 'team_id')
        ->with([
            'tasks' => fn($q) => $q
                ->select(array_merge($taskFields, ['project_id']))
                ->orderBy('created_at', 'desc'),
            'tasks.assignee' => fn($q) => $q
                ->select(array_merge($assigneeFields, ['id'])),
        ])
        ->findOrFail($id);

    return response()->json($project);
});

// Usage: GET /api/v1/projects/123/tasks?fields[tasks]=id,title&fields[assignees]=id,name
// Payload: 120KB (only requested fields)
```

**Step 3: Implement Pagination**

```php
declare(swift_types=1);

Route::get('/api/v1/projects/{id}/tasks', function ($id, Request $request) {
    $perPage = min((int)$request->query('per_page', 25), 100);

    $tasks = Task::query()
        ->where('project_id', $id)
        ->select('id', 'title', 'status', 'priority', 'assigned_to')
        ->with('assignee:id,name,avatar_url')
        ->orderBy('created_at', 'desc')
        ->paginate($perPage);

    return response()->json($tasks);
});

// Usage: GET /api/v1/projects/123/tasks?per_page=25
// Response now includes pagination metadata
// Payload per request: 65KB (max)
```

**Step 4: Add ETags and Caching**

```php
declare(strict_types=1);

use Illuminate\Support\Facades\Cache;

Route::get('/api/v1/projects/{id}/tasks', function ($id, Request $request) {
    $cacheKey = "project.{$id}.tasks.v1";
    $perPage = min((int)$request->query('per_page', 25), 100);

    // Generate ETag
    $etagKey = "etag.{$cacheKey}.page.{$request->query('page', 1)}";
    $currentEtag = Cache::rememberForever($etagKey, function () use ($id, $perPage) {
        return md5(json_encode(
            Task::where('project_id', $id)
                ->select('id', 'title', 'status', 'priority', 'assigned_to')
                ->with('assignee:id,name')
                ->orderBy('created_at', 'desc')
                ->paginate($perPage)
                ->items()
        ));
    });

    // Check client ETag
    if ($request->header('If-None-Match') === $currentEtag) {
        return response(null, 304)
            ->header('ETag', $currentEtag)
            ->header('Cache-Control', 'public, max-age=300');
    }

    // Invalidate cache on task changes
    Task::observe(new class {
        public function created(Task $task): void
        {
            Cache::forget("etag.project.{$task->project_id}.tasks.v1.page.*");
        }

        public function updated(Task $task): void
        {
            Cache::forget("etag.project.{$task->project_id}.tasks.v1.page.*");
        }

        public function deleted(Task $task): void
        {
            Cache::forget("etag.project.{$task->project_id}.tasks.v1.page.*");
        }
    });

    $tasks = Task::query()
        ->where('project_id', $id)
        ->select('id', 'title', 'status', 'priority', 'assigned_to')
        ->with('assignee:id,name,avatar_url')
        ->orderBy('created_at', 'desc')
        ->paginate($perPage);

    return response()->json($tasks)
        ->header('ETag', $currentEtag)
        ->header('Cache-Control', 'public, max-age=300');
});
```

**Step 5: API Resource for Consistent Output**

```php
declare(strict_types=1);

namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\JsonResource;

class TaskResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'status' => $this->status,
            'priority' => $this->priority,
            'assignee' => AssigneeResource::make($this->whenLoaded('assignee')),
            'created_at' => $this->created_at->toIso8601String(),
        ];
    }
}

class AssigneeResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'avatar_url' => $this->avatar_url,
        ];
    }
}
```

**Step 6: Middleware for Response Compression**

```php
declare(swift_types=1);

namespace App\Http\Middleware;

use Closure;

class CompressResponse
{
    public function handle($request, Closure $next): mixed
    {
        $response = $next($request);

        if ($request->acceptsJson() && strlen($response->getContent()) > 1024) {
            $response->header('Content-Encoding', 'gzip');
            $response->setContent(gzcompress($response->getContent(), 6));
        }

        return $response;
    }
}
```

Or use built-in middleware in Apache/Nginx:

```nginx
# .htaccess for Apache
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE application/json
    AddOutputFilterByType DEFLATE text/html text/plain text/xml
</IfModule>
```

**Step 7: Monitor Query Count per Endpoint**

```php
declare(strict_types=1);

namespace App\Http\Middleware;

use Closure;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;

class LogQueryCount
{
    public function handle($request, Closure $next): mixed
    {
        $count = 0;
        DB::listen(function () use (&$count) {
            $count++;
        });

        $response = $next($request);

        Log::info('API Request', [
            'path' => $request->path(),
            'queries' => $count,
            'memory_mb' => memory_get_peak_usage(true) / 1024 / 1024,
        ]);

        $response->header('X-Query-Count', $count);

        return $response;
    }
}
```

**Step 8: Add Cache-Control Headers Globally**

```php
declare(strict_types=1);

namespace App\Http\Middleware;

use Closure;

class SetCacheHeaders
{
    private const CACHE_RULES = [
        'api/v1/projects' => 'public, max-age=300',
        'api/v1/tasks' => 'private, max-age=60',
        'api/v1/users' => 'private, max-age=120',
    ];

    public function handle($request, Closure $next): mixed
    {
        $response = $next($request);

        foreach (self::CACHE_RULES as $pattern => $cacheControl) {
            if ($request->is($pattern . '*')) {
                $response->header('Cache-Control', $cacheControl);
                break;
            }
        }

        return $response;
    }
}
```

**Expected Improvements:**

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Response Time | 1200ms | 80ms | 93% reduction |
| Payload Size | 2.4MB | 65KB | 97% reduction |
| Compressed Size | 300KB | 8KB | 97% reduction |
| Database Queries | 45+ | 3 | 93% reduction |
| Repeat Requests | Full | 304 (cached) | 100% bandwidth saved |

**Mobile Impact:**

- Assuming 3G (1.6 Mbps): 2.4MB = 12s → 65KB = 0.3s
- For 100 req/sec: Bandwidth savings = 2.3GB/sec → 6.5MB/sec

**Client Implementation (JavaScript):**

```javascript
// Sparse fieldsets
fetch('/api/v1/projects/123/tasks?fields[tasks]=id,title&per_page=25')
    .then(r => r.json())
    .then(data => { /* handle */ });

// With caching
const cache = new Map();
async function fetchTasks(projectId) {
    if (cache.has(projectId)) {
        return cache.get(projectId);
    }

    const response = await fetch(`/api/v1/projects/${projectId}/tasks`);
    if (response.status === 304) {
        return cache.get(projectId); // Use cached
    }

    const data = await response.json();
    cache.set(projectId, data);
    return data;
}
```

**Scaling Considerations:**

- At 1000 req/sec: CDN caching becomes essential
- For multi-region: Geographically replicate read-only data
- SaaS: Isolate tenant queries with database-level filtering
