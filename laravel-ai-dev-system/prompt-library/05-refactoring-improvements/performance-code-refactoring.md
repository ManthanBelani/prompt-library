# Performance Code Refactoring

## What This Does
Identifies performance bottlenecks in your code and refactors them — fixes N+1 queries with eager loading, removes redundant database calls, chunks large datasets for memory efficiency, and optimizes loops. Shows concrete before/after metrics.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

I have slow code that I need to refactor for performance. Here's what's happening:

The slow code:

```php
[[EXAMPLE: paste the controller or service method that feels slow]]
```

What it does:

[[EXAMPLE: describe what the code is supposed to accomplish - e.g. "loads a list of 100 users with their recent posts, followers count, and latest comment"]]

The performance problem:

[[EXAMPLE: describe the symptom - e.g. "N+1 queries — loading 100 users causes 300+ database queries", "takes 10 seconds to load", "memory usage spikes", "times out on production"]]

Data volume:

[[EXAMPLE: typical amounts of data - e.g. "showing 100 users, each with up to 50 posts", "processing 10,000 orders monthly"]]

How I measured it:

[[EXAMPLE: how you discovered the problem - e.g. "query logs show 300+ queries", "page takes 8 seconds to load", "Laravel Debugbar shows N+1 warnings"]]

Please:
1. Identify the root cause (N+1 queries, loops with queries, redundant queries, inefficient loops, memory issues)
2. Refactor the code to fix it
3. Show me the optimized version with eager loading, batching, or chunking
4. Give me before/after metrics (query count, execution time)
5. Add any necessary database indexes
6. Show a test that verifies the optimization

---

## Quick Example

> My user admin list is slow. It shows 100 users with post counts, follower counts, and latest post titles. Query logs show 300+ queries and it takes 8 seconds. Classic N+1 problem.

```php
<?php

namespace App\Http\Controllers\Admin;

use App\Models\User;

class UserController extends Controller
{
    public function listUsers()
    {
        // This loads all users (1 query)
        $users = User::all();

        return view('admin.users', [
            'users' => $users->map(function ($user) {
                return [
                    'id' => $user->id,
                    'name' => $user->name,
                    'post_count' => $user->posts()->count(),  // Query per user!
                    'latest_post' => $user->posts()
                        ->latest()
                        ->first()
                        ?->title ?? 'No posts',  // Another query per user!
                    'followers' => $user->followers()->count(),  // And another!
                ];
            })
        ]);
    }
}

?>
```

This causes:
- 1 query to load users
- 100 queries for post counts
- 100 queries for latest posts
- 100 queries for follower counts
- Total: ~301 queries, taking 8 seconds

Optimize this to use eager loading and withCount.
```
