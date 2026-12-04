# Pattern: Action Request Handler

## Purpose

Use this pattern when an HTTP request triggers a meaningful application workflow, such as placing an order, registering a user, approving a request, or processing a payment.

A Form Request validates and authorizes input. An Action receives typed, validated data, performs the workflow, and returns a predictable result. The controller remains responsible only for HTTP coordination and response handling.

## Applies to

- Multi-step application workflows.
- Operations that create or update multiple related records.
- Operations that must be atomic or retry-safe.
- Operations that coordinate domain models, external services, events, or jobs.
- Endpoints that should keep business rules out of controllers.

## Rules demonstrated

- Keep the controller focused on HTTP coordination.
- Validate and authorize input in a Form Request.
- Pass typed, validated data to the action.
- Keep the action focused on one workflow.
- Use transactions for related database writes.
- Handle expected domain failures explicitly.
- Avoid trusting client-supplied financial, ownership, or privilege values.
- Test success, validation, authorization, and failure paths.

## Preferred implementation

### Form Request

```php
<?php

declare(strict_types=1);

namespace App\Http\Requests;

use App\Data\Orders\PlaceOrderData;
use App\Models\Order;
use App\Models\User;
use Illuminate\Foundation\Http\FormRequest;

final class PlaceOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user() instanceof User
            && $this->user()->can('create', Order::class);
    }

    public function rules(): array
    {
        return [
            'items' => ['required', 'array', 'min:1', 'max:50'],
            'items.*.product_id' => [
                'required',
                'integer',
                'exists:products,id',
            ],
            'items.*.quantity' => ['required', 'integer', 'min:1', 'max:100'],
            'shipping_address_id' => [
                'required',
                'integer',
                'exists:shipping_addresses,id',
            ],
            'notes' => ['nullable', 'string', 'max:1000'],
        ];
    }

    public function toData(): PlaceOrderData
    {
        return new PlaceOrderData(
            userId: $this->user()->id,
            items: $this->validated('items'),
            shippingAddressId: (int) $this->validated('shipping_address_id'),
            notes: $this->validated('notes'),
        );
    }
}
```

The Form Request must not calculate authoritative prices, totals, ownership,
or permissions from client input. It validates the shape and permitted range
of input; the action resolves authoritative values on the server.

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

Use a DTO or data object when the action accepts several related values. This
makes the action’s contract explicit and prevents controllers from passing raw
request data into domain logic.

### Action

```php
<?php

declare(strict_types=1);

namespace App\Actions\Orders;

use App\Data\Orders\PlaceOrderData;
use App\Exceptions\Orders\InvalidOrderException;
use App\Models\Order;
use App\Models\Product;
use App\Models\ShippingAddress;
use App\Models\User;
use Illuminate\Support\Facades\DB;

final readonly class PlaceOrder
{
    public function handle(PlaceOrderData $data): Order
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

        return DB::transaction(function () use (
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
    }
}
```

This example assumes:

- Product prices are stored as integer minor units.
- `Order` and `OrderItem` use deliberate mass-assignment protection.
- The action is responsible for calculating the authoritative order total.
- Related writes must commit or roll back together.

### Controller

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use App\Actions\Orders\PlaceOrder;
use App\Exceptions\Orders\InvalidOrderException;
use App\Http\Requests\PlaceOrderRequest;
use App\Http\Resources\OrderResource;
use Illuminate\Http\JsonResponse;
use Throwable;

final class OrderController extends Controller
{
    public function store(
        PlaceOrderRequest $request,
        PlaceOrder $placeOrder
    ): JsonResponse {
        try {
            $order = $placeOrder->handle(
                data: $request->toData(),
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

Catch only expected domain exceptions at the HTTP boundary. Do not catch
`Throwable` broadly or expose internal exception details, stack traces, SQL,
or credentials.

## Route example

```php
<?php

use App\Http\Controllers\OrderController;
use Illuminate\Support\Facades\Route;

Route::middleware(['auth:sanctum'])
    ->group(function (): void {
        Route::resource('orders', OrderController::class)
            ->only(['store']);
    });
```

For conventional CRUD resources, use `Route::apiResource()` and expose only
the actions the application needs:

```php
Route::apiResource('orders', OrderController::class)
    ->only(['store']);
```

## Failure handling

Distinguish these failure types:

| Failure type | Example | Expected handling |
|---|---|---|
| Validation failure | Missing quantity or invalid email | Return `422` with field-level errors |
| Authorization failure | User cannot create an order | Return `403` |
| Expected domain failure | Product unavailable or shipping address invalid | Return a controlled `422` or appropriate domain status |
| Unexpected system failure | Database or external-service failure | Report the error and return a safe generic response |

Do not use exceptions for ordinary conditional control flow. Use exceptions
for exceptional domain or system failures; use validation for expected input
failures.

## External side effects

If the action sends email, dispatches a job, calls an external API, or emits an event:

- Make the side effect visible in the action.
- Consider whether it must occur only after the database transaction commits.
- Make retryable operations idempotent where possible.
- Use small, serializable job arguments, commonly model IDs or scalar values.
- Do not place sensitive data in job payloads or logs.

```php
ProcessOrder::dispatch($order->id)->afterCommit();
```

Use after-commit dispatch only when the job depends on committed database state.

## Anti-patterns

Do not do this:

```php
public function store(Request $request): JsonResponse
{
    $order = Order::create([
        'user_id' => $request->input('user_id'),
        'status' => $request->input('status'),
        'total_minor_units' => $request->input('total'),
    ]);

    return response()->json($order, 201);
}
```

Avoid:

- Placing validation, authorization, business rules, persistence, and response formatting in the controller.
- Passing `$request->all()` into an action or model.
- Trusting client-supplied `user_id`, `tenant_id`, `status`, price, total, or ownership fields.
- Creating an action for a trivial one-line operation without a clear benefit.
- Catching `Throwable` broadly without a deliberate boundary strategy.
- Performing external side effects inside a transaction without considering partial failure.
- Creating actions that have unclear responsibilities or hidden side effects.

## Test focus

Add or update tests that cover:

- Successful workflow execution and returned result.
- Validation failure for invalid or missing input.
- Authorization failure for unauthenticated or unauthorized users.
- Expected domain failure, such as an unavailable product.
- Database transaction rollback on failure.
- Correct calculation of authoritative values.
- Ownership and tenant isolation.
- External side effects, job dispatch, and retry behaviour where applicable.

## Review checklist

- [ ] The controller only coordinates the HTTP request and response.
- [ ] The Form Request validates and authorizes all untrusted input.
- [ ] The action receives typed, validated data.
- [ ] The action has one clear workflow responsibility.
- [ ] Client-supplied financial values, ownership fields, and privileges are not trusted.
- [ ] Related database writes use a transaction where atomicity is required.
- [ ] Expected domain failures are handled explicitly.
- [ ] External side effects are visible and appropriately deferred.
- [ ] Relevant tests cover success, validation, authorization, and failure paths.
