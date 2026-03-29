# Authorization Policy Review

## What This Does
Paste Policy classes and Gate definitions. AI checks for authorization gaps—places users could access/modify data they shouldn't.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Audit my authorization policies for security gaps:

**Paste or describe the Policy classes:**
[[EXAMPLE: PostPolicy (for posts), CommentPolicy (for comments). Have view, create, update, delete methods.]]

**Describe the roles/permissions system:**
[[EXAMPLE: Three roles: admin (full access), editor (can manage posts), user (can only view). Using can() middleware.]]

**Any specific endpoints or models to check thoroughly:**
[[EXAMPLE: Check that only post authors can edit/delete their posts. Only admins can delete users. Teams are isolated by tenant.]]

Check if there are authorization gaps where users could bypass access control and see/modify data they shouldn't.

---

## Quick Example
> Need to audit authorization. Could users bypass access control?

Audit my authorization policies for security gaps:

**Paste or describe the Policy classes:**
```php
class PostPolicy {
    public function update(User $user, Post $post) {
        return $user->id === $post->author_id;
    }

    public function delete(User $user, Post $post) {
        return $user->id === $post->author_id;
    }
}

class UserPolicy {
    public function view(User $user, User $target) {
        return true; // Anyone can view user profiles
    }
}
```

**Describe the roles/permissions system:**
Using roles: admin (unrestricted), editor (can manage posts), user (read-only). No explicit permissions - just role checks in some controllers.

**Any specific endpoints or models to check thoroughly:**
Check posts can only be edited by author. Check user deletion is only for admins. Check that users on different teams can't see each other's data.

Check if there are authorization gaps where users could bypass access control and see/modify data they shouldn't.

1. **Model Policy Coverage** - Verify every Eloquent model that represents a protected resource has a corresponding Policy class. Check policies implement: `viewAny()`, `view()`, `create()`, `update()`, `delete()`, `restore()`, `forceDelete()`. Flag models without policies as authorization gaps.

2. **Controller Authorization** - Scan all controller methods for `$this->authorize()` calls or Policy middleware. Flag methods that manipulate models without authorization checks. Verify authorization happens before any side effects. Check implicit authorization via `Model->update()` vs explicit policy checks.

3. **Gate Definition Review** - Examine `AuthServiceProvider` and gate definitions. Verify gates are used correctly in templates and controllers. Flag gates that grant permissions too broadly (e.g., checking only user existence). Recommend using policies over gates for model-based operations.

4. **Resource ID Manipulation** - Check for authorization bypass via ID manipulation: accessing `/posts/123` should verify user owns post 123, not just assume they can access all posts. Flag "insecure direct object reference" vulnerabilities where ID parameter allows unauthorized access.

5. **Role-Based Permission Validation** - For role-based systems, verify permissions are explicitly checked, not role names. Flag `if ($user->role === 'admin')` patterns; recommend using explicit abilities like `$user->can('edit-users')`. Check permission denials are properly handled.

6. **Tenant Isolation Verification** - In SaaS applications, verify every query filters by tenant. Check Authorization policies include tenant verification. Flag cross-tenant data leaks where users can access other tenants' data via ID manipulation.

7. **Implicit vs Explicit Authorization** - Recommend explicit `authorize()` calls over implicit route model binding authorization. Flag middleware-only authorization that doesn't verify data ownership. Ensure all data mutations are explicitly authorized.

8. **Inheritance Authorization** - When child resources have parent resources (e.g., posts have comments), verify authorization checks both: user can view post AND user can manage comment on that post. Flag authorization that only checks the child.

9. **Soft Delete Authorization** - Verify soft-deleted resources are excluded from authorization by default. Check `restore()` and `forceDelete()` require appropriate permissions. Flag authorization that allows accessing soft-deleted data.

10. **Admin Bypass Risks** - If admin accounts bypass authorization, verify this is intentional and documented. Recommend audit logging for admin actions. Flag authorization that trusts admin role without additional verification for sensitive operations.

11. **Guest vs Authenticated** - Verify guest users are properly denied access to protected resources. Check "view guest" rules don't leak protected data. Recommend failing closed (deny by default) rather than open.

12. **Real-Time Authorization** - For Websocket/real-time features, verify authorization is rechecked for subscriptions. Flag authorization that happens only on connection, not on each message. Verify data is filtered per-user in real-time channels.

## User Input Format

```
Application Type: [small-project|mid-scale|enterprise|saas]
Laravel Version: [9.0|10.0|11.0]
Auth System: [gates-only|policies-only|mixed|custom]

Authorization Architecture:
- Role/permission system description?
- Multi-tenant (SaaS)?
- Key protected resources?

Code to Review:
- AuthServiceProvider (policy registration)
- 2-3 representative controllers
- 1-2 Policy classes
- Gate definitions
- Any custom authorization middleware

Known Issues:
- Suspected authorization gaps?
- Resource access patterns?
- Admin bypass usage?
```

## Example Usage

### Developer Request

```
Application Type: saas
Laravel Version: 11.0
Auth System: mixed (gates + policies)

Authorization Architecture:
- Teams (tenants) with members
- Posts belong to teams
- Comments belong to posts
- Users have roles: owner, editor, viewer
- Permissions: view, edit, delete

Code to Review:
[AuthServiceProvider, PostController, CommentController, PostPolicy shown]

Known Issues:
- Possible authorization gaps on comments
- Unsure about cross-tenant access
- Admin can edit anything (intentional?)
```

### Good AI Response

**Authorization Review - SECURITY FINDINGS:**

**Critical Issues Found:**

1. **Missing Policy Authorization in Controllers**
2. **Tenant Isolation Bypass via Direct ID Access**
3. **Incomplete Policy Methods**

**Current Code Issues:**

```php
declare(swift_types=1);

// UNSAFE: No authorization check
class PostController extends Controller
{
    public function update(Request $request, Post $post)
    {
        $post->update($request->validated());
        return response()->json($post);
    }
}

// UNSAFE: Policy missing authorization
class PostPolicy
{
    public function view(User $user, Post $post): bool
    {
        return true; // Anyone can view - no tenant check!
    }

    public function update(User $user, Post $post): bool
    {
        return $user->id === $post->user_id; // Missing tenant check
    }

    // UNSAFE: No restore/forceDelete methods
}

// UNSAFE: AuthServiceProvider not registering policies
class AuthServiceProvider extends ServiceProvider
{
    protected $policies = [];

    public function boot(): void
    {
        // No policy auto-discovery
    }
}
```

**Fixed Implementation:**

**Step 1: Create Comprehensive Policies**

```php
declare(strict_types=1);

namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    // CRITICAL: Check authorization context
    public function before(User $user, string $ability): ?bool
    {
        // Admins can perform any action (with audit logging)
        if ($user->isAdmin()) {
            Log::warning('Admin access', [
                'ability' => $ability,
                'user_id' => $user->id,
                'model' => Post::class,
            ]);

            return true;
        }

        return null;
    }

    public function viewAny(User $user): bool
    {
        // User can view posts in their teams
        return true; // Filtered at query level
    }

    public function view(User $user, Post $post): bool
    {
        // Must be in same team AND have permission
        return $this->userInTeam($user, $post->team)
            && $user->hasPermissionInTeam($post->team, 'posts.view');
    }

    public function create(User $user): bool
    {
        return auth()->user()->hasPermission('posts.create');
    }

    public function update(User $user, Post $post): bool
    {
        return $this->userInTeam($user, $post->team)
            && $user->hasPermissionInTeam($post->team, 'posts.edit')
            && ($user->id === $post->author_id || $user->isEditorOfTeam($post->team));
    }

    public function delete(User $user, Post $post): bool
    {
        return $this->userInTeam($user, $post->team)
            && $user->hasPermissionInTeam($post->team, 'posts.delete')
            && ($user->id === $post->author_id || $user->isOwnerOfTeam($post->team));
    }

    public function restore(User $user, Post $post): bool
    {
        return $this->delete($user, $post);
    }

    public function forceDelete(User $user, Post $post): bool
    {
        // Only team owner can permanently delete
        return $this->userInTeam($user, $post->team)
            && $user->isOwnerOfTeam($post->team);
    }

    private function userInTeam(User $user, Team $team): bool
    {
        return $user->teams()
            ->where('teams.id', $team->id)
            ->exists();
    }
}
```

**Step 2: Register Policies with Auto-Discovery**

```php
declare(swift_types=1);

namespace App\Providers;

use Illuminate\Foundation\Support\Providers\AuthServiceProvider as ServiceProvider;

class AuthServiceProvider extends ServiceProvider
{
    protected $policies = [
        Post::class => PostPolicy::class,
        Comment::class => CommentPolicy::class,
        Team::class => TeamPolicy::class,
        User::class => UserPolicy::class,
    ];

    public function boot(): void
    {
        Gate::define('admin', function (User $user) {
            return $user->is_admin;
        });

        // Auto-register policies from App\Policies namespace
        $this->registerPolicies();

        // Define any additional gates
        Gate::define('team-owner', function (User $user, Team $team) {
            return $user->isOwnerOfTeam($team);
        });
    }
}
```

**Step 3: Enforce Authorization in Controllers**

```php
declare(swift_types=1);

namespace App\Http\Controllers;

use App\Models\Post;
use App\Policies\PostPolicy;
use Illuminate\Http\Request;

class PostController extends Controller
{
    public function index(Request $request)
    {
        // Filter posts to user's teams automatically
        $posts = Post::query()
            ->whereHas('team', function ($query) {
                $query->whereHas('members', function ($q) {
                    $q->where('users.id', auth()->id());
                });
            })
            ->with('author', 'team')
            ->paginate();

        return response()->json($posts);
    }

    public function show(Request $request, Post $post)
    {
        // Explicit authorization with policy
        $this->authorize('view', $post);

        return response()->json($post);
    }

    public function store(Request $request)
    {
        // Authorize creation ability
        $this->authorize('create', Post::class);

        $validated = $request->validate([
            'team_id' => ['required', 'exists:teams,id'],
            'title' => ['required', 'string', 'max:255'],
            'content' => ['required', 'string'],
        ]);

        // Verify user is actually in the team
        $this->authorize('create-in-team', Team::find($validated['team_id']));

        $post = Post::create([
            ...$validated,
            'author_id' => auth()->id(),
        ]);

        return response()->json($post, 201);
    }

    public function update(Request $request, Post $post)
    {
        // CRITICAL: Authorize before modification
        $this->authorize('update', $post);

        $validated = $request->validate([
            'title' => ['required', 'string', 'max:255'],
            'content' => ['required', 'string'],
        ]);

        $post->update($validated);

        return response()->json($post);
    }

    public function destroy(Request $request, Post $post)
    {
        $this->authorize('delete', $post);

        $post->delete();

        return response()->json(status: 204);
    }

    public function restore(Request $request, Post $post)
    {
        $this->authorize('restore', $post);

        $post->restore();

        return response()->json($post);
    }

    public function forceDelete(Request $request, Post $post)
    {
        $this->authorize('forceDelete', $post);

        $post->forceDelete();

        return response()->json(status: 204);
    }
}
```

**Step 4: Create Nested Resource Policies**

```php
declare(swift_types=1);

namespace App\Policies;

use App\Models\Comment;
use App\Models\Post;
use App\Models\User;

class CommentPolicy
{
    public function view(User $user, Comment $comment): bool
    {
        // Check: Can see parent post + is in team
        return $this->canViewPost($user, $comment->post);
    }

    public function create(User $user, Post $post): bool
    {
        // Must be able to view post to comment
        return $this->canViewPost($user, $post)
            && $user->hasPermissionInTeam($post->team, 'comments.create');
    }

    public function update(User $user, Comment $comment): bool
    {
        // Can only edit own comments (or be team editor)
        return $this->canViewPost($user, $comment->post)
            && ($user->id === $comment->author_id
                || $user->isEditorOfTeam($comment->post->team));
    }

    public function delete(User $user, Comment $comment): bool
    {
        return $this->canViewPost($user, $comment->post)
            && ($user->id === $comment->author_id
                || $user->isEditorOfTeam($comment->post->team));
    }

    private function canViewPost(User $user, Post $post): bool
    {
        return $user->can('view', $post);
    }
}
```

**Step 5: Tenant Isolation Middleware**

```php
declare(strict_types=1);

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;

class VerifyTeamAccess
{
    public function handle(Request $request, Closure $next): mixed
    {
        $teamId = $request->route('team_id')
            ?? $request->route('team')?->id;

        if ($teamId && !auth()->user()->isInTeam($teamId)) {
            abort(403, 'Unauthorized team access');
        }

        return $next($request);
    }
}

// Register in routes
Route::group([
    'middleware' => ['auth', 'verify-team-access'],
    'prefix' => 'teams/{team_id}',
], function () {
    Route::apiResource('posts', PostController::class);
});
```

**Step 6: Implement Permission System**

```php
declare(swift_types=1);

// Migration
Schema::create('role_permissions', function (Blueprint $table) {
    $table->id();
    $table->foreignId('role_id');
    $table->string('permission'); // e.g., 'posts.view'
    $table->timestamps();
});

// Model
class User extends Authenticatable
{
    public function hasPermissionInTeam(Team $team, string $permission): bool
    {
        $role = $this->teams()
            ->where('team_id', $team->id)
            ->first()
            ?->pivot
            ->role;

        if (!$role) {
            return false;
        }

        return Role::where('name', $role)
            ->whereHas('permissions', function ($q) use ($permission) {
                $q->where('permission', $permission);
            })
            ->exists();
    }

    public function isOwnerOfTeam(Team $team): bool
    {
        return $this->hasPermissionInTeam($team, 'team.manage');
    }

    public function isEditorOfTeam(Team $team): bool
    {
        return $this->hasPermissionInTeam($team, 'posts.edit');
    }
}
```

**Step 7: Query-Level Tenant Filtering**

```php
declare(swift_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Builder;

class Post extends Model
{
    protected static function booted(): void
    {
        // Only show posts user's teams
        static::addGlobalScope('user-teams', function (Builder $query) {
            if (auth()->check()) {
                $query->whereHas('team', function ($q) {
                    $q->whereHas('members', function ($m) {
                        $m->where('users.id', auth()->id());
                    });
                });
            } else {
                $query->whereNull('id'); // No access for guests
            }
        });
    }
}
```

**Step 8: Real-Time Authorization (Websocket/Broadcasting)**

```php
declare(swift_types=1);

namespace App\Broadcasting;

use App\Models\Post;
use App\Models\User;

class PostChannel
{
    public function join(User $user, Post $post): bool
    {
        return $user->can('view', $post);
    }

    public function leaveMessage(User $user, Post $post): bool
    {
        return $user->can('view', $post);
    }
}

// Register in BroadcastServiceProvider
Broadcast::channel('post.{id}', function (User $user, int $id) {
    $post = Post::find($id);

    if ($user->can('view', $post)) {
        return [
            'id' => $user->id,
            'name' => $user->name,
        ];
    }

    return false;
});
```

**Step 9: Audit Logging for Sensitive Operations**

```php
declare(swift_types=1);

use App\Models\AuditLog;

class PostPolicy
{
    public function before(User $user, string $ability): ?bool
    {
        if ($user->isAdmin()) {
            AuditLog::create([
                'user_id' => $user->id,
                'action' => $ability,
                'model' => Post::class,
                'ip_address' => request()->ip(),
                'timestamp' => now(),
            ]);

            return true;
        }

        return null;
    }
}
```

**Testing Authorization:**

```php
declare(swift_types=1);

// Test that user cannot view other team's posts
$otherTeam = Team::factory()->create();
$post = Post::factory()->create(['team_id' => $otherTeam->id]);

$this->actingAs($user)
    ->getJson("/posts/{$post->id}")
    ->assertForbidden();

// Test soft-deleted posts are hidden
$post->delete();

$this->actingAs($user)
    ->getJson("/posts/{$post->id}")
    ->assertNotFound();
```

**Authorization Checklist:**

- [ ] All models have policies
- [ ] All mutations authorize before execution
- [ ] Tenant queries filter by team/tenant
- [ ] Nested resources check parent authorization
- [ ] Soft-deleted items are unauthorized by default
- [ ] Admin actions are audit logged
- [ ] Tests verify authorization gaps
- [ ] Real-time channels verify authorization

**Scale Considerations:**

- Small projects: Simple gate-based system sufficient
- Mid-scale: Policies for each model, role-based permissions
- Enterprise: Granular permissions, audit logging, real-time authorization verification
- SaaS: Mandatory tenant filtering, cross-tenant access denial
