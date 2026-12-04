# Pattern: Laravel Service

## Purpose

Use this pattern when implementing a service that coordinates a meaningful application workflow.

A service encapsulates a business operation that involves multiple steps, coordinates several objects, integrates with an external system, or must remain atomic and retry-safe. It receives typed, validated input and returns a predictable result or throws a well-defined domain exception.

## Applies to

- Multi-step business workflows.
- Operations that create or update multiple related records.
- Operations that integrate with external APIs or payment providers.
- Operations that dispatch jobs, events, or notifications.
- Operations that must be atomic, idempotent, or safely retryable.
- Business rules shared by controllers, jobs, commands, and API endpoints.

## Rules demonstrated

- Give the service one clear responsibility.
- Accept typed, validated input.
- Calculate authoritative values on the server.
- Use transactions for related database writes.
- Handle expected domain failures explicitly.
- Make external side effects visible and appropriately deferred.
- Make retryable operations idempotent where possible.
- Keep business rules out of controllers, views, and jobs.

## Preferred implementation

### Data object

```php
<?php

declare(strict_types=1);

namespace App\Data\Orders;

final readonly class PlaceOrderData
{
    /**
     * @param array<int, array{
     *     product_id: int,
     *     quantity: int
     * }> $items
     */
    public function __construct(
        public int $userId,
        public array $items,
        public int $shippingAddressId,
        public ?string $notes = null,
    ) {}
}
```

Use a DTO or data object when a service accepts several related values. This makes the service contract explicit and prevents raw request data from entering domain logic.

### Service

```php
<?php

declare(strict_types=1);

namespace App\Services\Orders;

use App\Data\Orders\PlaceOrderData;
use App\Exceptions\Orders\InvalidOrderException;
use App\Models\Order;
use App\Models\Product;
use App\Models\ShippingAddress;
use App\Models\User;
use App\Jobs\ProcessOrder;
use Illuminate\Support\Facades\DB;

final readonly class PlaceOrderService
{
    public function placeOrder(PlaceOrderData $data): Order
    {
        $user = User::query()->findOrFail($data->userId);

        $shippingAddress = ShippingAddress::query()
            ->where('user_id', $user->id)
            ->findOrFail($data->shippingAddressId);

        $products = Product::query()
            ->whereIn('id', array_column($data->items, 'product_id'))
            ->get()
            ->keyBy('id');

        if ($products->count() !== count($data->items)) {
            throw InvalidOrderException::unavailableProduct();
        }

        $order = DB::transaction(function () use (
            $user,
            $shippingAddress,
            $products,
            $data
        ): Order {
            $order = Order::create([
                'user_id' => $user->id,
                'shipping_address_id' => $shippingAddress->id,
                'status' => 'pending',
                'notes' => $data->notes,
            ]);

            $totalMinorUnits = 0;

            foreach ($data->items as $item) {
                $product = $products->get($item['product_id']);

                if ($product === null) {
                    throw InvalidOrderException::unavailableProduct();
                }

                $lineTotalMinorUnits = $product->price_minor_units
                    * $item['quantity'];

                $order->items()->create([
                    'product_id' => $product->id,
                    'quantity' => $item['quantity'],
                    'unit_price_minor_units' => $product->price_minor_units,
                    'total_minor_units' => $lineTotalMinorUnits,
                ]);

                $totalMinorUnits += $lineTotalMinorUnits;
            }

            $order->update([
                'total_minor_units' => $totalMinorUnits,
            ]);

            return $order;
        });

        ProcessOrder::dispatch($order->id)->afterCommit();

        return $order;
    }
}
```

This example assumes:

- Product prices are stored as integer minor units.
- `Order` and `OrderItem` use deliberate mass-assignment protection.
- The service calculates the authoritative order total.
- Related database writes must commit or roll back together.
- `ProcessOrder` is safe to dispatch after the transaction commits.

Adapt the method name, return type, exception strategy, and job dispatch to the project's established conventions.

## Controller usage

The controller validates and authorizes input through a Form Request, then delegates the workflow to the service.

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use App\Exceptions\Orders\InvalidOrderException;
use App\Http\Requests\PlaceOrderRequest;
use App\Http\Resources\OrderResource;
use App\Services\Orders\PlaceOrderService;
use Illuminate\Http\JsonResponse;

final class OrderController extends Controller
{
    public function store(
        PlaceOrderRequest $request,
        PlaceOrderService $placeOrderService
    ): JsonResponse {
        try {
            $order = $placeOrderService->placeOrder(
                $request->toData(),
            );
        } catch (InvalidOrderException $exception) {
            return response()->json([
                'message' => $exception->getMessage(),
            ], 422);
        }

        return OrderResource::make($order)
            ->response()
            ->setStatusCode(201);
    }
}
```

Catch only expected domain exceptions at the HTTP boundary. Do not catch `Throwable` broadly or expose internal exception details, stack traces, SQL,
or credentials.

## Service contract

Keep the public interface small and explicit.

```php
public function placeOrder(PlaceOrderData $data): Order;
```

Prefer:

- A descriptive method name that states the operation.
- Typed input, commonly a DTO or data object.
- A typed return value, such as a model, DTO, or domain result.
- Specific domain exceptions for expected failure modes.
- Explicit dependencies through constructor injection.

Avoid:

- Passing a raw HTTP request into a service.
- Returning ambiguous arrays or untyped `mixed` values.
- Creating a service for every trivial one-line operation.
- Combining unrelated workflows in one service.
- Hiding external side effects behind unclear method names.

## Transactions and side effects

Use a transaction when multiple database writes must commit or roll back
together.

```php
DB::transaction(function (): void {
    // Related database writes.
});
```

Be careful with external side effects:

- Do not assume an external API call will succeed because the database
  transaction succeeds.
- Do not assume the database transaction will commit because an external API
  call succeeds.
- Dispatch jobs, send notifications, and emit integration events after commit when they depend on committed database state.
- Make retryable operations idempotent where possible.
- Use an outbox pattern when delivery guarantees are critical.

```php
ProcessOrder::dispatch($order->id)
    ->afterCommit();
```

Use small, serializable job arguments, commonly model IDs or scalar values.
Do not place sensitive data in job payloads or logs.

## Failure handling

Distinguish these failure types:

| Failure type | Example | Expected handling |
|---|---|---|
| Validation failure | Invalid input shape or range | Handled by the Form Request; return `422` |
| Authorization failure | User cannot create an order | Handled by authorization; return `403` |
| Expected domain failure | Product unavailable or address invalid | Throw a specific domain exception; return a controlled response |
| Unexpected system failure | Database or external-service failure | Report the error and return a safe generic response |

Do not use exceptions for ordinary conditional control flow. Use exceptions for exceptional domain or system failures.

## Idempotency and retries

Make retryable operations idempotent where possible. A repeated request or job execution should not create duplicate records or repeat irreversible side
effects.

Useful techniques include:

- Database unique constraints for natural business keys.
- Idempotency keys supplied by the client where appropriate.
- Status checks before performing an irreversible operation.
- Controlled retries with backoff for transient failures.
- Explicit handling of already-completed operations.

Do not retry permanent failures indefinitely.

## Anti-patterns

Do not do this:

```php
final class OrderService
{
    public function handle(Request $request): Order
    {
        return Order::create($request->all());
    }
}
```

Avoid:

- Passing `$request->all()` or raw HTTP input into a service.
- Trusting client-supplied `user_id`, `tenant_id`, `status`, price, total, or
  ownership fields.
- Placing unrelated workflows in one service.
- Creating a service for every trivial operation.
- Hiding side effects such as emails, jobs, events, or API calls.
- Performing external API calls inside a database transaction without
  considering partial failure.
- Catching `Throwable` broadly without a deliberate boundary strategy.
- Silently swallowing exceptions.
- Exposing internal exception details to users.

## Test focus

Add or update tests that cover:

- Successful workflow execution and returned result.
- Correct calculation of authoritative values.
- Persistence of all related records.
- Transaction rollback when a related write fails.
- Expected domain failure and its exception or result.
- Authorization assumptions and ownership boundaries.
- External side effects, including job dispatch and after-commit behaviour.
- Idempotency and retry behaviour where relevant.
- Failure paths for external integrations.

## Review checklist

- [ ] The service has one clear responsibility.
- [ ] It accepts typed, validated input.
- [ ] It does not accept raw HTTP request data.
- [ ] Client-supplied financial values, ownership fields, and privileges are not trusted.
- [ ] Related database writes use a transaction where atomicity is required.
- [ ] Expected domain failures use specific exceptions or a defined result type.
- [ ] External side effects are visible and appropriately deferred.
- [ ] Retryable operations are idempotent where possible.
- [ ] Relevant tests cover success, failure, transaction, and side-effect behaviour.
