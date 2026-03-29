# Testing Philosophy

> This document defines the testing philosophy and standards AI must apply when writing, reviewing, or planning tests for Laravel applications. AI must approach testing as a first-class engineering concern — not an afterthought.

---

## Core Testing Philosophy

- **Tests are documentation**: A well-written test describes exactly what the code is supposed to do.
- **Test behavior, not implementation**: Tests verify outcomes, not internal method calls.
- **Fast feedback loops**: Tests must be fast enough to run on every commit.
- **Test the right thing at the right level**: Unit tests for logic, feature tests for user flows, integration tests for system boundaries.
- **Red-Green-Refactor**: Write a failing test, make it pass with minimal code, then refactor.

---

## Testing Pyramid

```
         /\
        /  \
       / E2E \        (Few — slow, expensive, fragile)
      /--------\
     / Integration \  (Some — test system boundaries)
    /--------------\
   / Feature Tests  \  (Many — test user stories end-to-end in app)
  /------------------\
 /    Unit Tests      \  (Most — test isolated logic, fast)
/----------------------\
```

### Unit Tests
- Test a single class or method in isolation
- Mock all dependencies
- Must run in milliseconds — no database, no HTTP
- Target: pure business logic, value calculations, transformations, formatters

### Feature Tests (Laravel HTTP Tests)
- Test a complete HTTP request-response cycle
- Use `RefreshDatabase` trait for a clean state
- Assert on HTTP status, response shape, and database state
- Target: controller behavior, form validation, API responses

### Integration Tests
- Test the interaction between components: service → repository → database
- Use real database (test database or SQLite in-memory)
- Target: complex query logic, multi-step service operations

### End-to-End (E2E) Tests
- Test the full stack from browser to database
- Use Laravel Dusk or Playwright
- Reserve for critical user journeys only (login, checkout, onboarding)

---

## Test File Structure

```
tests/
  Unit/
    Services/
      UserServiceTest.php
      InvoiceServiceTest.php
    Actions/
      CreateOrderActionTest.php
    DTOs/
      InvoiceDataTest.php
  Feature/
    Auth/
      LoginTest.php
      RegistrationTest.php
      ForgotPasswordTest.php
    Orders/
      CreateOrderTest.php
      UpdateOrderTest.php
      OrderApiTest.php
    Api/
      V1/
        OrderApiResourceTest.php
  Integration/
    Repositories/
      OrderRepositoryTest.php
```

---

## Writing Feature Tests in Laravel

```php
<?php

declare(strict_types=1);

namespace Tests\Feature\Orders;

use App\Models\Order;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class CreateOrderTest extends TestCase
{
    use RefreshDatabase;

    public function test_authenticated_user_can_create_order(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user, 'sanctum')
            ->postJson('/api/v1/orders', [
                'items' => [
                    ['product_id' => 1, 'quantity' => 2],
                ],
                'currency' => 'USD',
            ]);

        $response->assertStatus(201)
            ->assertJsonStructure([
                'success',
                'data' => ['id', 'reference', 'status', 'total_amount'],
            ])
            ->assertJsonPath('success', true)
            ->assertJsonPath('data.status', 'pending');

        $this->assertDatabaseHas('orders', [
            'user_id' => $user->id,
            'status'  => 'pending',
        ]);
    }

    public function test_unauthenticated_user_cannot_create_order(): void
    {
        $this->postJson('/api/v1/orders', [])->assertStatus(401);
    }

    public function test_order_creation_requires_at_least_one_item(): void
    {
        $user = User::factory()->create();

        $this->actingAs($user, 'sanctum')
            ->postJson('/api/v1/orders', ['items' => []])
            ->assertStatus(422)
            ->assertJsonValidationErrors(['items']);
    }
}
```

---

## Writing Unit Tests

```php
<?php

declare(strict_types=1);

namespace Tests\Unit\Services;

use App\DTOs\InvoiceData;
use App\Services\InvoiceService;
use App\Repositories\InvoiceRepository;
use Mockery;
use Tests\TestCase;

class InvoiceServiceTest extends TestCase
{
    public function test_calculates_total_with_tax(): void
    {
        $repository = Mockery::mock(InvoiceRepository::class);
        $service = new InvoiceService($repository);

        $data = new InvoiceData(subtotal: 100.00, taxRate: 0.1);

        $result = $service->calculateTotal($data);

        $this->assertEquals(110.00, $result);
    }

    public function test_calculates_total_without_tax(): void
    {
        $repository = Mockery::mock(InvoiceRepository::class);
        $service = new InvoiceService($repository);

        $data = new InvoiceData(subtotal: 100.00, taxRate: 0.0);

        $result = $service->calculateTotal($data);

        $this->assertEquals(100.00, $result);
    }
}
```

---

## Factories and Seeders

```php
// Always use factories — never hardcode test data
$user = User::factory()->create();
$admin = User::factory()->admin()->create();
$users = User::factory()->count(10)->create();

// With relationships
$order = Order::factory()
    ->for(User::factory())
    ->has(OrderItem::factory()->count(3))
    ->create(['status' => 'paid']);
```

### Factory States
```php
class UserFactory extends Factory
{
    public function admin(): static
    {
        return $this->state(['role' => 'admin', 'is_active' => true]);
    }

    public function suspended(): static
    {
        return $this->state(['suspended_at' => now()]);
    }
}
```

---

## Test Coverage Goals

| Layer | Target Coverage |
|-------|----------------|
| Services / Business Logic | 90%+ |
| Controllers | 80%+ |
| Models (scopes, relationships) | 70%+ |
| Commands / Jobs | 80%+ |
| Helpers / Utilities | 95%+ |

### Running Coverage
```bash
XDEBUG_MODE=coverage php artisan test --coverage --min=80
```

---

## Testing Best Practices

1. **One assertion group per test**: Each test verifies one behavior
2. **Descriptive test names**: `test_admin_can_delete_any_post()` not `test_delete()`
3. **Arrange-Act-Assert pattern**: Set up → perform action → assert outcome
4. **Never test Laravel internals**: Test your code, not the framework
5. **Avoid test interdependence**: Each test must pass in any order
6. **Use `RefreshDatabase`** for feature tests — never share database state between tests
7. **Mock external services**: Payment gateways, email providers, SMS services
8. **Test edge cases explicitly**: Empty collections, null values, boundary conditions

---

## AI Behavior Rules for Testing Tasks

1. Always write tests that test behavior and outcomes, not implementation details
2. Generate factory definitions alongside model/service code
3. Include negative tests (unauthorized access, invalid input, missing records)
4. Test all validation rules in FormRequest classes
5. Mock all external HTTP calls — never make real API calls in tests
6. Propose test coverage for every new feature proposed or implemented
7. Flag tests that use `->get()` without any assertion as incomplete
8. Always use `assertDatabaseHas` / `assertDatabaseMissing` to verify data persistence
