# Pattern: Laravel Controller

## Purpose

Use this pattern when implementing or modifying an HTTP endpoint in a Laravel application.

A controller coordinates an HTTP request. It should validate and authorize input, delegate meaningful work to an action or service, and return an appropriate response. It should not contain complex business rules, persistence logic, or external-service orchestration.

## Applies to

- Laravel web controllers
- Laravel API controllers
- Resource-oriented CRUD endpoints
- Endpoints that delegate work to actions or services

## Rules demonstrated

- Keep controller actions small and focused.
- Validate untrusted request input before using it.
- Authorize access to protected actions and resources.
- Scope record access to the permitted user, tenant, or owner.
- Delegate multi-step workflows to an action or service.
- Return appropriate HTTP status codes.
- Avoid exposing internal errors, stack traces, SQL, credentials, or sensitive data.

## Preferred implementation

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use App\Actions\Orders\PlaceOrder;
use App\Http\Requests\StoreOrderRequest;
use App\Http\Resources\OrderResource;
use App\Models\Order;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Resources\Json\AnonymousResourceCollection;

final class OrderController extends Controller
{
    public function index(): AnonymousResourceCollection
    {
        $this->authorize('viewAny', Order::class);

        $orders = Order::query()
            ->where('user_id', auth()->id())
            ->with('items')
            ->latest()
            ->paginate(25);

        return OrderResource::collection($orders);
    }

    public function store(
        StoreOrderRequest $request,
        PlaceOrder $placeOrder
    ): JsonResponse {
        $order = $placeOrder->handle(
            user: $request->user(),
            data: $request->toData(),
        );

        return OrderResource::make($order)
            ->response()
            ->setStatusCode(201);
    }

    public function show(Order $order): OrderResource
    {
        $this->authorize('view', $order);

        return OrderResource::make($order->load('items'));
    }
}
```

This example assumes:

- `Order` has an `items` relationship.
- `StoreOrderRequest` performs validation and authorization.
- `PlaceOrder` is an application action responsible for the order workflow.
- `OrderResource` defines the public API response shape.
- The project uses Laravel policies for authorization.

Adapt the response format, authorization mechanism, and action interface to the project's established conventions.

## Route example

Use Laravel resource routes for conventional CRUD endpoints.

```php
<?php

use App\Http\Controllers\OrderController;
use Illuminate\Support\Facades\Route;

Route::middleware(['auth:sanctum'])
    ->group(function (): void {
        Route::resource('orders', OrderController::class);
    });
```

This registers the conventional resource routes:

| Action | Method | URI | Route name |
|---|---|---|---|
| Index | GET | `/orders` | `orders.index` |
| Store | POST | `/orders` | `orders.store` |
| Show | GET | `/orders/{order}` | `orders.show` |
| Update | PUT/PATCH | `/orders/{order}` | `orders.update` |
| Destroy | DELETE | `/orders/{order}` | `orders.destroy` |

Use `only()` or `except()` to expose the actions the application requires. Do not register unused resource actions.

For an API-only resource, use:

```php
Route::middleware(['auth:sanctum'])
    ->group(function (): void {
        Route::apiResource('orders', OrderController::class);
    });
```

`apiResource()` excludes the `create` and `edit` HTML form routes, which are normally unnecessary for JSON APIs.

Use route model binding only when the bound model is appropriately scoped or authorized. Route model binding does not replace authorization.

## Anti-patterns

Do not do this:

```php
public function store(Request $request): JsonResponse
{
    // Complex workflow, validation, authorization, persistence, and external
    // API calls all placed in the controller.

    $order = Order::create($request->all());

    return response()->json($order);
}
```

Avoid:

- Using `$request->all()` for persistence or mass assignment.
- Trusting client-supplied `user_id`, `tenant_id`, `role`, price, total, or ownership fields.
- Placing business rules, database transactions, or external API calls in the controller.
- Querying unscoped records when ownership or tenancy applies.
- Returning Eloquent models directly without reviewing exposed attributes.
- Returning raw exception messages, stack traces, SQL, or internal paths.
- Performing authorization only in middleware while ignoring resource-level authorization.

## Test focus

Add or update tests that cover:

- Successful request handling and expected response status.
- Validation failure for invalid or missing input.
- Authorization failure for an unauthenticated or unauthorized user.
- Tenant or ownership isolation, where applicable.
- Correct delegation