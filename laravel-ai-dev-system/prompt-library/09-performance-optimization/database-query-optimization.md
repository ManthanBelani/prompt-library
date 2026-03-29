# Database Query Optimization

## What This Does
Paste slow or inefficient Eloquent/SQL code. AI fixes N+1 queries, adds proper eager loading, suggests indexes, optimizes query structure.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Optimize this slow database query or Eloquent code:

**The slow query or Eloquent code:**
[[EXAMPLE:
$posts = Post::with('author')->get();
foreach ($posts as $post) {
    $post->comments_count = $post->comments()->count();
    $post->author_name = $post->author->name;
}
]]

**Execution time if you have it:**
[[EXAMPLE: Debugbar shows 800ms for 50 posts. When we bump to 100 posts, it takes 3+ seconds.]]

**What the query is fetching:**
[[EXAMPLE: Post listings page. Needs post id, title, author name, and comment count. About 50-100 posts per page.]]

**Approximate row counts in related tables:**
[[EXAMPLE: posts table: 50K rows, comments table: 1M rows, authors table: 1K rows.]]

Tell me what's inefficient, fix it, and estimate the performance improvement.

---

## Quick Example
> Fetching posts with author and comment counts is very slow.

Optimize this slow database query or Eloquent code:

**The slow query or Eloquent code:**
```php
$posts = Post::with('author')->get();
return view('posts.index', [
    'posts' => $posts->map(fn($post) => [
        'id' => $post->id,
        'title' => $post->title,
        'author_name' => $post->author->name,
        'comments_count' => $post->comments()->count(),
        'likes_count' => $post->likes()->count(),
    ])
]);
```

**Execution time if you have it:**
Django Debug Toolbar shows 3.2 seconds for 50 posts. Spiking to 4-5 seconds under load.

**What the query is fetching:**
Posts listing page. Needs post id, title, author name, comment count, and likes count. Typical page shows 50 posts.

**Approximate row counts in related tables:**
posts: 50K, comments: 1.2M, likes: 800K, authors: 2K

Tell me what's inefficient, fix it, and estimate the performance improvement.
