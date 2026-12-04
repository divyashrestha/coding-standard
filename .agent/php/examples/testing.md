# Pattern: Testing

## Purpose

Use this pattern when adding or updating tests for an HTTP endpoint that uses a Form Request and an Action.

Tests should verify observable behaviour: HTTP status, response shape,
validation errors, authorization, persistence, and important failure paths.
They should not merely assert that internal methods were called.

## Applies to

- Laravel feature tests for HTTP endpoints.
- Tests for Form Request validation and authorization.
- Tests for actions that create or update domain records.
- Tests for route model binding and resource access control.
- Tests for transaction rollback and expected domain failures.

## Rules demonstrated

- Test observable behaviour rather than implementation details.
- Cover success, validation, authorization, and failure paths.
- Use deterministic and isolated tests.
- Use factories and controlled test data.
- Fake external systems at appropriate boundaries.
- Do not weaken or delete meaningful tests to make a change pass.
- Report only commands that were actually run.

## Preferred implementation

This example tests `POST /orders`, which uses:

- `PlaceOrderRequest` for validation and authorization.
- `PlaceOrder` action for the application workflow.
- `OrderResource` for the API response.

### Feature test

```php
<?php

declare(strict_types=1);

namespace Tests\Feature\Orders;

use App\Models\Order;
use App\Models\Product;
use App\Models\ShippingAddress;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class PlaceOrderTest extends TestCase
{
    use RefreshDatabase;

    public function test_authenticated_user_can_place_an_order(): void
    {
        $user = User::factory()->create();

        $product = Product::factory()->create([
            'price_minor_units' => 2500,
        ]);

        $shippingAddress = ShippingAddress::factory()->create([
            'user_id' => $user->id,
        ]);

        $response = $this->actingAs($user)
            ->postJson('/orders', [
                'items' => [
                    [
                        'product_id' => $product->id,
                        'quantity' => 2,
                    ],
                ],
                'shipping_address_id' => $shippingAddress->id,
                'notes' => 'Leave at reception.',
            ]);

        $response->assertCreated();

        $order = Order::query()
            ->where('user_id', $user->id)
            ->latest('id')
            ->firstOrFail();

        $response->assertJsonPath('data.id', $order->id);
        $response->assertJsonPath('data.status', 'pending');
        $response->assertJsonPath('data.total_minor_units', 5000);

        $this->assertDatabaseHas('orders', [
            'id' => $order->id,
            'user_id' => $user->id,
            'shipping_address_id' => $shippingAddress->id,
            'status' => 'pending',
            'total_minor_units' => 5000,
        ]);

        $this->assertDatabaseHas('order_items', [
            'order_id' => $order->id,
            'product_id' => $product->id,
            'quantity' => 2,
            'unit_price_minor_units' => 2500,
            'total_minor_units' => 5000,
        ]);
    }

    public function test_validation_fails_when_quantity_is_invalid(): void
    {
        $user = User::factory()->create();

        $product = Product::factory()->create();
        $shippingAddress = ShippingAddress::factory()->create([
            'user_id' => $user->id,
        ]);

        $response = $this->actingAs($user)
            ->postJson('/orders', [
                'items' => [
                    [
                        'product_id' => $product->id,
                        'quantity' => 0,
                    ],
                ],
                'shipping_address_id' => $shippingAddress->id,
            ]);

        $response->assertUnprocessable();

        $response->assertJsonValidationErrors([
            'items.0.quantity',
        ]);

        $this->assertDatabaseCount('orders', 0);
    }

    public function test_unauthenticated_user_cannot_place_an_order(): void
    {
        $response = $this->postJson('/orders', []);

        $response->assertUnauthorized();

        $this->assertDatabaseCount('orders', 0);
    }

    public function test_user_cannot_use_another_users_shipping_address(): void
    {
        $user = User::factory()->create();
        $otherUser = User::factory()->create();

        $product = Product::factory()->create();

        $otherUsersShippingAddress = ShippingAddress::factory()->create([
            'user_id' => $otherUser->id,
        ]);

        $response = $this->actingAs($user)
            ->postJson('/orders', [
                'items' => [
                    [
                        'product_id' => $product->id,
                        'quantity' => 1,
                    ],
                ],
                'shipping_address_id' => $otherUsersShippingAddress->id,
            ]);

        $response->assertForbidden();

        $this->assertDatabaseCount('orders', 0);
    }

    public function test_order_is_not_created_when_expected_domain_failure_occurs(): void
    {
        $user = User::factory()->create();

        $shippingAddress = ShippingAddress::factory()->create([
            'user_id' => $user->id,
        ]);

        $response = $this->actingAs($user)
            ->postJson('/orders', [
                'items' => [
                    [
                        'product_id' => 999999,
                        'quantity' => 1,
                    ],
                ],
                'shipping_address_id' => $shippingAddress->id,
            ]);

        $response->assertUnprocessable();

        $this->assertDatabaseCount('orders', 0);
        $this->assertDatabaseCount('order_items', 0);
    }
}
```

The exact assertions depend on the project's response envelope, policy behaviour, and validation rules. Adapt them to the repository's established conventions.

## What to test

Test the behaviour that matters to users and the system:

| Area | What to verify |
|---|---|
| Success path | Correct status, response shape, persisted records, and calculated values |
| Validation | Missing, invalid, malformed, and out-of-range input |
| Authorization | Unauthenticated, unauthorized, and cross-tenant access |
| Route model binding | Inaccessible or nonexistent resource handling |
| Domain failure | Expected business failures return controlled responses |
| Transaction safety | Related writes roll back when the workflow fails |
| External side effects | Jobs, emails, events, and API calls occur only when intended |
| Data exposure | Sensitive attributes and internal details are not returned |

## Testing authorization

Do not test authorization by merely checking that a route exists. Verify that an unauthorized user cannot access or modify another user's resource.

```php
public function test_user_cannot_view_another_users_order(): void
{
    $user = User::factory()->create();
    $otherUser = User::factory()->create();

    $order = Order::factory()->for($otherUser)->create();

    $response = $this->actingAs($user)
        ->getJson("/orders/{$order->id}");

    $response->assertForbidden();
}
```

For multi-tenant applications, create records in different tenants and verify that a user cannot read, update, or delete another tenant's records.

## Testing route model binding

Route model binding resolves a model from a route parameter, but it does not authorize access. Test both cases:

```php
public function test_missing_order_returns_not_found(): void
{
    $user = User::factory()->create();

    $response = $this->actingAs($user)
        ->getJson('/orders/999999');

    $response->assertNotFound();
}

public function test_user_cannot_update_another_users_order(): void
{
    $user = User::factory()->create();
    $otherUser = User::factory()->create();

    $order = Order::factory()->for($otherUser)->create();

    $response = $this->actingAs($user)
        ->putJson("/orders/{$order->id}", [
            'notes' => 'Unauthorized update',
        ]);

    $response->assertForbidden();

    $this->assertDatabaseHas('orders', [
        'id' => $order->id,
        'notes' => $order->notes,
    ]);
}
```

## Testing actions directly

Use a feature test for the complete HTTP workflow. Add a focused unit or integration test for an action when it has complex branching, transactions, or external integrations.

```php
public function test_place_order_creates_order_and_items(): void
{
    $user = User::factory()->create();
    $product = Product::factory()->create([
        'price_minor_units' => 1000,
    ]);

    $data = new PlaceOrderData(
        userId: $user->id,
        items: [
            [
                'product_id' => $product->id,
                'quantity' => 3,
            ],
        ],
        shippingAddressId: ShippingAddress::factory()->create([
            'user_id' => $user->id,
        ])->id,
    );

    $order = app(PlaceOrder::class)->handle($data);

    $this->assertSame(3000, $order->total_minor_units);
    $this->assertSame(1, $order->items()->count());
}
```

Do not replace HTTP feature tests with action-only tests. Feature tests verify the complete request path, including validation, authorization, routing, and
response behaviour.

## Faking external systems

Use Laravel's testing facilities for external boundaries where appropriate.

```php
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Queue;

Http::fake([
    '[https://payments.example.com/*](https://payments.example.com/*)' => Http::response([
        'status' => 'succeeded',
    ], 200),
]);

Queue::fake();

// Perform the request or action.

Queue::assertPushed(ProcessOrder::class);
```

Fake only the external boundary under test. Avoid excessive mocking of the code being tested.

## Test data and isolation

- Use model factories and factory states for repeatable test data.
- Use `RefreshDatabase` or the project's established database-testing strategy.
- Avoid dependence on current time, random values, network access, or external services unless they are controlled.
- Clean up or isolate test data so tests do not interfere with each other.
- Use synthetic names, emails, tokens, and personal data; never use real   credentials or production data.

## Anti-patterns

Avoid:

- Testing private methods or implementation details instead of behaviour.
- Writing tests that only assert a mock was called.
- Deleting, skipping, or weakening meaningful tests to make a change pass.
- Relying on test execution order.
- Using live third-party APIs, real payment gateways, or production databases.
- Hardcoding credentials, tokens, or real personal data in tests.
- Claiming that tests passed without running them.
- Adding assertion-free tests solely to increase coverage.

## Commands

Run only the commands available and relevant to the project.

```bash
./vendor/bin/pest --filter=PlaceOrderTest
```

For PHPUnit:

```bash
./vendor/bin/phpunit --filter=PlaceOrderTest
```

Run the full relevant test suite before declaring work complete:

```bash
./vendor/bin/pest
```

or:

```bash
./vendor/bin/phpunit
```

Report the exact command and its actual result. Do not claim success without evidence.

## Review checklist

- [ ] Success path is tested.
- [ ] Validation and boundary conditions are tested.
- [ ] Authorization and ownership isolation are tested.
- [ ] Expected domain failures are tested.
- [ ] Transaction rollback is tested where relevant.
- [ ] External systems are faked at appropriate boundaries.
- [ ] Tests are deterministic, isolated, and meaningful.
- [ ] No meaningful tests were weakened or removed.
- [ ] Exact test commands and results are reported.
