# SQL Injection Risk Detection

## What This Does
Paste code with raw DB queries. AI scans for SQL injection vulnerabilities—unsafe string concatenation, unbound parameters, risky patterns.

## How To Use
Copy the prompt below, replace every `[[EXAMPLE: ...]]` with your own info, then paste it to your AI.

---

## Prompt

Scan this code for SQL injection vulnerabilities:

**The code to review:**
[[EXAMPLE: Controller with raw DB queries, Repositories with complex SQL, any whereRaw() or selectRaw() calls.]]

**Any raw DB queries you're specifically unsure about:**
[[EXAMPLE: Where I'm filtering by dynamic columns, or using order by with user-supplied column names.]]

Check for SQL injection risks where user input could break out of the SQL.

---

## Quick Example
> Have raw queries. Need to check if they're vulnerable to SQL injection.

Scan this code for SQL injection vulnerabilities:

**The code to review:**
```php
// UserRepository
public function searchByDynamic($column, $value) {
    return DB::table('users')
        ->where($column, '=', $value)  // User controls column name
        ->get();
}

// ProductController
public function filter($sortBy) {
    return Product::orderByRaw("$sortBy DESC")->get();  // Concatenating user input
}

// Dashboard
public function getStats($status) {
    return DB::raw("SELECT * FROM orders WHERE status = '$status'");  // No binding
}
```

**Any raw DB queries you're specifically unsure about:**
The searchByDynamic() method - users submit a column name they want to search. The orderByRaw() with dynamic sort. The getStats() query where status comes from request.

Check for SQL injection risks where user input could break out of the SQL.

1. **Raw SQL Pattern Detection** - Search for `DB::raw()`, `whereRaw()`, `selectRaw()`, `orderByRaw()`, `havingRaw()`, and direct SQL assignments. Flag any that concatenate user input directly. Check if user input is properly parameterized.

2. **Concatenation Risk Analysis** - Identify string concatenation or interpolation in SQL contexts. Flag patterns like `WHERE id = $userId` or `ORDER BY $column`. Even if input appears validated, recommend parameterized queries instead of validation.

3. **Parameter Binding Verification** - For raw queries using parameters, verify bindings are provided as second argument. Check order of bindings matches placeholder positions. Flag positional vs named bindings for clarity.

4. **Dynamic Column Selection** - When selecting/ordering/filtering by dynamic columns, verify column whitelisting is used. Recommend `selectRaw()` with array binding for column names. Flag allowing arbitrary column names from user input.

5. **LIKE Query Safety** - For LIKE queries, check user input is properly escaped with `DB::escapeLike()`. Flag concatenation of wildcards with user input. Recommend using parameter binding with wildcards.

6. **Elasticsearch/Lucene Risk** - If using full-text search without escaping special characters, flag as injection vector. Recommend escaping or using proper query builders that escape automatically.

7. **Second-Order Injection** - Identify data retrieved from database and used in subsequent queries without re-escaping. Flag stored procedures that concatenate input. Recommend parameterization at every query level.

8. **Query Builder vs Raw** - Recommend preferring Eloquent query builder over raw SQL for all standard operations. Only use raw SQL for complex queries that builder doesn't support. Flag unnecessary raw queries.

9. **ORM Usage Validation** - Check that Eloquent model attributes accessed in queries are properly escaped. Verify `where()` method calls use array notation `where(['column' => $value])`. Flag string-based where clauses.

10. **Stored Procedure Risks** - If using stored procedures, verify parameters are passed as bindings, not concatenated. Flag sprocs that use `CONCAT()` or string building. Recommend using ORM parameters instead.

11. **Migration SQL Safety** - In migrations, flag raw SQL statements. Verify schema builder methods are used instead. For necessary raw SQL, ensure no user input is embedded.

12. **Testing and Validation** - Recommend security tests that attempt SQL injection: `1' OR '1'='1`, time-based blind injection, union-based injection. Show how to validate fixes prevent attacks.

## User Input Format

```
Application Type: [small-project|mid-scale|enterprise|saas]
Laravel Version: [9.0|10.0|11.0]

Code to Scan:
- Main query files (controllers, repositories, models)
- Complex reports or filters
- Search/filter implementations
- Custom SQL in migrations

Specific Concerns:
- User input handled: [search, filters, sorting, other]?
- Raw SQL used?
- Any recent security incidents?

Context:
- Is user input validated before queries?
- Any 3rd party packages executing SQL?
```

## Example Usage

### Developer Request

```
Application Type: saas
Laravel Version: 11.0

Code to Scan:
[SearchController with search functionality, ReportGenerator with filters, UserRepository shown]

Specific Concerns:
- Search feature takes user input
- Report generator allows custom filtering
- Sorting by dynamic columns
- No validation of inputs currently

Context:
- Input is validated (required, string max)
- No 3rd party SQL execution
- No known security incidents (but concerned)
```

### Good AI Response

**SQL Injection Vulnerability Analysis:**

**Critical Vulnerabilities Found:**

1. **Raw SQL Concatenation in Search**
2. **Unsafe Column Sorting**
3. **Dynamic Table Filtering with String Interpolation**

**Vulnerable Code Identified:**

```php
declare(swift_types=1);

// CRITICAL: SQL Injection via concatenation
class SearchController extends Controller
{
    public function search(Request $request)
    {
        $query = $request->query('q');

        // Vulnerable to: 1' OR '1'='1
        $results = DB::select(
            "SELECT * FROM users WHERE name LIKE '%$query%'"
        );

        return response()->json($results);
    }
}

// CRITICAL: Dynamic column ordering allows injection
class ReportController extends Controller
{
    public function index(Request $request)
    {
        $sortBy = $request->query('sort', 'created_at');

        // Vulnerable if $sortBy = "id; DROP TABLE users;--"
        $results = User::query()
            ->orderByRaw($sortBy)
            ->get();

        return response()->json($results);
    }
}

// CRITICAL: User input in WHERE clause raw SQL
class UserRepository
{
    public function findByRole($role)
    {
        // Vulnerable to: admin' OR '1'='1
        return User::whereRaw("role = '$role'")->get();
    }
}

// DANGEROUS: Stored in database, used later (second-order injection)
class FilterRepository
{
    public function buildQuery($filterId)
    {
        $filter = Filter::find($filterId);

        // If $filter->query contains SQL injection, it's executed here
        $query = "SELECT * FROM products WHERE " . $filter->query;

        return DB::select($query);
    }
}
```

**Fixed Implementation:**

**Step 1: Safe Search with Parameterized Queries**

```php
declare(swift_types=1);

namespace App\Http\Controllers;

use Illuminate\Support\Facades\DB;

class SearchController extends Controller
{
    public function search(Request $request)
    {
        $request->validate([
            'q' => ['required', 'string', 'max:255'],
        ]);

        $query = $request->query('q');

        // SAFE: Parameter binding with LIKE escaping
        $results = DB::select(
            "SELECT id, name, email FROM users WHERE name LIKE ?",
            ['%' . DB::escapeLike($query) . '%']
        );

        return response()->json($results);
    }

    // Better approach: Use Eloquent
    public function searchEloquent(Request $request)
    {
        $request->validate([
            'q' => ['required', 'string', 'max:255'],
        ]);

        $query = $request->query('q');

        $results = User::query()
            ->where('name', 'like', $query . '%')
            ->select('id', 'name', 'email')
            ->limit(50)
            ->get();

        return response()->json($results);
    }
}
```

**Step 2: Safe Dynamic Column Sorting**

```php
declare(swift_types=1);

class ReportController extends Controller
{
    // Define allowed columns
    private const ALLOWED_SORTS = [
        'created_at',
        'updated_at',
        'name',
        'email',
        'role',
        'status',
    ];

    public function index(Request $request)
    {
        $validated = $request->validate([
            'sort' => ['sometimes', 'in:' . implode(',', self::ALLOWED_SORTS)],
            'direction' => ['sometimes', 'in:asc,desc'],
        ]);

        $sortBy = $validated['sort'] ?? 'created_at';
        $direction = $validated['direction'] ?? 'asc';

        // SAFE: Using whitelisted columns
        $results = User::query()
            ->orderBy($sortBy, $direction)
            ->paginate();

        return response()->json($results);
    }

    // For complex sorting
    public function complexSort(Request $request)
    {
        $validated = $request->validate([
            'sort_by' => ['sometimes', 'array'],
            'sort_by.*' => ['in:' . implode(',', self::ALLOWED_SORTS)],
        ]);

        $query = User::query();

        foreach ($validated['sort_by'] ?? [] as $column) {
            $query->orderBy($column);
        }

        return response()->json($query->paginate());
    }
}
```

**Step 3: Safe Dynamic Filtering**

```php
declare(swift_types=1);

class UserRepository
{
    // SAFE: Using parameter binding
    public function findByRole(string $role)
    {
        return User::query()
            ->where('role', $role)
            ->get();
    }

    // SAFE: Multiple conditions
    public function filterUsers(array $filters)
    {
        $query = User::query();

        if (!empty($filters['role'])) {
            $query->where('role', $filters['role']);
        }

        if (!empty($filters['status'])) {
            $query->where('status', $filters['status']);
        }

        if (!empty($filters['created_after'])) {
            $query->whereDate('created_at', '>=', $filters['created_after']);
        }

        return $query->get();
    }

    // SAFE: Using raw SQL with bindings
    public function complexFilter(string $role, string $status)
    {
        return User::query()
            ->whereRaw(
                'role = ? AND status = ?',
                [$role, $status]
            )
            ->get();
    }
}
```

**Step 4: Safe LIKE Queries**

```php
declare(swift_types=1);

class ProductSearch
{
    // UNSAFE: Vulnerable to LIKE injection
    public function searchUnsafe($term)
    {
        return Product::whereRaw(
            "name LIKE '%$term%'"
        )->get();
    }

    // SAFE: Using escapeLike + parameter binding
    public function searchSafe($term)
    {
        return Product::query()
            ->where('name', 'like', DB::escapeLike($term) . '%')
            ->get();
    }

    // SAFE: Using custom LIKE with wildcards
    public function advancedSearch(array $filters)
    {
        $query = Product::query();

        if (!empty($filters['search'])) {
            $search = $filters['search'];

            // Escape wildcards before binding
            $escaped = DB::escapeLike($search);

            $query->where(function ($q) use ($escaped) {
                $q->where('name', 'like', '%' . $escaped . '%')
                    ->orWhere('description', 'like', '%' . $escaped . '%');
            });
        }

        return $query->get();
    }
}
```

**Step 5: Safe Stored Procedure Usage**

```php
declare(swift_types=1);

// UNSAFE: Concatenating input
class ReportGenerator
{
    public function generateReport($userId, $year)
    {
        $sql = "CALL generate_user_report($userId, $year)";
        return DB::select($sql);
    }
}

// SAFE: Using bindings
class SafeReportGenerator
{
    public function generateReport(int $userId, int $year)
    {
        return DB::select(
            'CALL generate_user_report(?, ?)',
            [$userId, $year]
        );
    }

    // Or with named parameters
    public function generateReportNamed(int $userId, int $year)
    {
        return DB::select(
            'CALL generate_user_report(:userId, :year)',
            [
                'userId' => $userId,
                'year' => $year,
            ]
        );
    }
}
```

**Step 6: Prevent Second-Order Injection**

```php
declare(swift_types=1);

// UNSAFE: Stored SQL that's executed later
class FilterRepository
{
    public function saveFilter(int $userId, string $sqlCondition)
    {
        // If $sqlCondition is malicious, it's safe to store
        // But executing it later requires parameterization

        Filter::create([
            'user_id' => $userId,
            'condition' => $sqlCondition, // Malicious condition stored
        ]);
    }

    public function executeFilter(int $filterId)
    {
        $filter = Filter::find($filterId);

        // UNSAFE: Direct concatenation of stored condition
        return DB::select("SELECT * FROM products WHERE " . $filter->condition);
    }
}

// SAFE: Build query dynamically with validation
class SafeFilterRepository
{
    public function executeFilter(int $filterId)
    {
        $filter = Filter::find($filterId);

        // Store structured filter, not raw SQL
        $conditions = json_decode($filter->conditions, true);

        $query = Product::query();

        foreach ($conditions as $condition) {
            // Validate condition structure
            ['column' => $column, 'operator' => $operator, 'value' => $value]
                = $this->validateCondition($condition);

            $query->where($column, $operator, $value);
        }

        return $query->get();
    }

    private function validateCondition(array $condition): array
    {
        $allowed = ['price', 'category', 'status'];

        if (!in_array($condition['column'], $allowed)) {
            throw new \InvalidArgumentException('Invalid column');
        }

        if (!in_array($condition['operator'], ['=', '>', '<', 'like'])) {
            throw new \InvalidArgumentException('Invalid operator');
        }

        return $condition;
    }
}
```

**Step 7: Safe Migration SQL**

```php
declare(swift_types=1);

// UNSAFE: Raw SQL in migration
Schema::create('reports', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    // Avoid raw SQL
    // DB::statement('ALTER TABLE reports ADD CONSTRAINT check_name ...');
});

// SAFE: Use schema builder
Schema::create('reports', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->timestamps();
    $table->index('created_at');
});

// If raw SQL needed, never use input
Schema::table('reports', function (Blueprint $table) {
    DB::statement('ALTER TABLE reports ADD CONSTRAINT check_status CHECK (status IN (\'draft\', \'published\'))');
});
```

**Step 8: Testing for SQL Injection**

```php
declare(swift_types=1);

namespace Tests\Feature;

use Tests\TestCase;

class SqlInjectionTest extends TestCase
{
    public function test_search_prevents_sql_injection()
    {
        // Test basic SQL injection payloads
        $payloads = [
            "1' OR '1'='1",
            "admin' --",
            "1' UNION SELECT * FROM users --",
            "1'; DROP TABLE users; --",
        ];

        foreach ($payloads as $payload) {
            $response = $this->getJson("/search?q={$payload}");

            // Should not error or leak data
            $this->assertTrue(
                $response->status() === 200 || $response->status() === 422
            );
        }
    }

    public function test_sorting_whitelist_prevents_injection()
    {
        $response = $this->getJson('/report?sort=id;DROP TABLE users');

        // Should reject invalid sort column
        $this->assertNotContains('DROP TABLE', $response->content());
    }

    public function test_like_escaping_prevents_wildcard_injection()
    {
        $response = $this->getJson('/search?q=test%_');

        // Should not treat % and _ as wildcards
        $this->assertDatabaseHas('search_logs', [
            'query' => 'test%_',
        ]);
    }

    public function test_parameter_binding_escapes_quotes()
    {
        $response = $this->postJson('/users/filter', [
            'role' => "admin' OR '1'='1",
        ]);

        // Should return no results or error, not all users
        $this->assertEquals(0, count($response->json('data')));
    }
}
```

**Step 9: Code Review Checklist**

Create a checklist for code reviews:

```php
// Checklist items to verify:
// - [ ] No DB::raw() with concatenation
// - [ ] No whereRaw() without parameter binding
// - [ ] No orderByRaw() without whitelisting
// - [ ] No user input in LIKE without escapeLike()
// - [ ] Sorting columns whitelisted
// - [ ] Table names hardcoded or validated
// - [ ] All SQL uses parameter binding
// - [ ] No second-order injection via stored data
```

**Step 10: Automated Detection with Static Analysis**

```bash
# Use Laravel-specific linters
composer require --dev larastan/larastan
php ./vendor/bin/phpstan analyse

# Or create custom rule to detect raw SQL patterns
# Scan for: DB::raw, whereRaw, selectRaw patterns
# Flag if user input is concatenated
```

**Database User Permissions (Defense in Depth):**

```sql
-- Database user for application has limited permissions
GRANT SELECT, INSERT, UPDATE, DELETE ON production_db.* TO 'app_user'@'localhost';

-- No administrative privileges
-- No ALTER, CREATE, DROP, FILE, RELOAD privileges

-- For read-only reporting user
GRANT SELECT ON production_db.* TO 'report_user'@'localhost';

-- Prevents damage even if SQL injection occurs
```

**Summary of Fixes Applied:**

| Vulnerability | Before | After | Status |
|---------------|--------|-------|--------|
| Search injection | Concatenation | Parameter binding + escapeLike | Fixed |
| Column sort injection | Raw $sortBy | Whitelist validation | Fixed |
| WHERE clause injection | String interpolation | Eloquent where() | Fixed |
| Second-order injection | Stored SQL execution | Structured data + validation | Fixed |
| LIKE wildcard injection | User input + wildcards | Escaped input | Fixed |

**Recommendations:**

1. Enable strict query logging to detect injection attempts
2. Implement query rate limiting per user
3. Add WAF rules for SQL injection patterns
4. Regular security audits of new queries
5. Automated testing with SQL injection payloads
6. Use parameterized query tools in all layers
