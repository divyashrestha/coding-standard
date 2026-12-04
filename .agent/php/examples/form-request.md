# Pattern: Form Request Validation

## Purpose

Use this pattern when validating, authorizing, or transforming incoming HTTP request data in a Laravel application.

A Form Request centralizes validation and authorization for an endpoint. It prevents controllers from becoming filled with validation rules and ensures that only reviewed, validated data reaches application actions, services, or Eloquent models.

## Applies to

- Creating or updating resources through HTTP endpoints.
- Validating JSON API request payloads.
- Validating query parameters, headers, and uploaded files.
- Authorizing access to a resource or action.
- Passing typed, validated data to an action or service.
- Handling route model binding safely.

## Rules demonstrated

- Validate all untrusted input.
- Authorize access explicitly.
- Use validated data rather than the raw request payload.
- Prevent mass assignment vulnerabilities.
- Use typed data objects for complex input.
- Handle route model binding safely.
- Return useful validation errors without exposing internal details.

## Preferred implementation

```php
<?php

declare(strict_types=1);

namespace App\Http\Requests;

use App\Data\Orders\PlaceOrderData;
use App\Models\Order;
use App\Models\User;
use Illuminate\Foundation\Http\FormRequest;

final class StoreOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user() instanceof User && $this->user()->can('create', Order::class);
    }

    public function rules(): array
    {
        return [
            'items' => ['required', 'array', 'min:1'],
            'items.*.product_id' => ['required', 'integer', 'exists:products,id'],
            'items.*.quantity' => ['required', 'integer', 'min:1', 'max:100'],
            'shipping_address_id' => ['required','integer','exists:shipping_addresses,id',
            ],
            'notes' => ['nullable', 'string', 'max:1000'],
        ];
    }

    public function messages(): array
    {
        return [
            'items.required' => 'At least one order item is required.',
            'items.*.product_id.exists' => 'The selected product is unavailable.',
            'items.*.quantity.min' => 'Quantity must be at least 1.',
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

This example assumes:

- `PlaceOrderData` is a project-defined DTO or data object.
- The action requires a user ID, validated items, a shipping address, and
  optional notes.
- Product and shipping-address existence are enforced through validation.
- The controller delegates order creation to an action.

Do not trust client-supplied prices, totals, currency, user IDs, tenant IDs,
roles, or ownership fields. Recalculate financial values and resolve ownership
on the server.

## Controller usage

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use App\Actions\Orders\PlaceOrder;
use App\Http\Requests\StoreOrderRequest;
use App\Http\Resources\OrderResource;
use Illuminate\Http\JsonResponse;

final class OrderController extends Controller
{
    public function store(StoreOrderRequest $request,PlaceOrder $placeOrder): JsonResponse {
        $order = $placeOrder->handle(data: $request->toData(),);

        return OrderResource::make($order)
            ->response()
            ->setStatusCode(201);
    }
}
```

The Form Request is resolved and validated before the controller method runs.
The controller receives only validated, authorized input.

## Route model binding

When updating or deleting an existing resource, use route model binding and authorize the resolved model.

```php
final class UpdateOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        $order = $this->route('order');

        return $order instanceof Order && $this->user()?->can('update', $order) === true;
    }

    public function rules(): array
    {
        return [
            'notes' => ['nullable', 'string', 'max:1000'],
            'shipping_address_id' => ['nullable','integer','exists:shipping_addresses,id',],
        ];
    }
}
```

Route model binding resolves the `Order` instance, but it does **not**
authorize access. Always authorize the bound model.

For ownership or multi-tenant data, scope the lookup explicitly:

```php
public function authorize(): bool
{
    $order = $this->route('order');
    $user = $this->user();

    return $order instanceof Order
        && $user instanceof User
        && $order->user_id === $user->id;
}
```

Prefer a policy when the authorization rule is reusable across endpoints:

```php
public function authorize(): bool
{
    $order = $this->route('order');

    return $order instanceof Order && $this->user()?->can('update', $order) === true;
}
```

## Validation rules

Use validation rules that express the actual domain contract.

| Input | Recommended approach |
|---|---|
| Required text | `required`, `string`, and an appropriate `max` limit |
| Optional text | `nullable`, `string`, and an appropriate `max` limit |
| Email | `email` and `max:255` |
| Identifier | `integer` plus `exists` where a database relationship applies |
| Enum value | `in:` with allowed values, or custom enum validation where supported |
| Boolean | `boolean` |
| Date | `date` and appropriate range constraints |
| File upload | `file`, permitted MIME types, and maximum size |
| Array | `array`, `min`, `max`, and per-item validation rules |
| Monetary amount | Validate format and range, but recalculate authoritative values server-side |

Do not rely on frontend validation. The server must validate every request.

## Error response

Laravel automatically returns validation errors with a `422 Unprocessable
Entity` response for JSON requests.

```json
{
  "message": "The given data was invalid.",
  "errors": {
    "items.0.product_id": [
      "The selected product is unavailable."
    ],
    "items.0.quantity": [
      "Quantity must be at least 1."
    ]
  }
}
```

Keep validation messages user-friendly. Do not expose SQL, stack traces,
internal paths, credentials, or implementation details.

## Anti-patterns

Do not do this:

```php
public function store(Request $request): JsonResponse
{
    $order = Order::create($request->all());

    return response()->json($order, 201);
}
```

Avoid:

- Using `$request->all()` for persistence or mass assignment.
- Validating only in JavaScript or on the frontend.
- Trusting client-supplied identifiers, ownership fields, roles, prices, or
  totals.
- Placing complex business rules in validation rules.
- Using validation as a substitute for authorization.
- Silently ignoring validation failures.
- Returning internal exception details in validation responses.
- Creating a Form Request for a trivial endpoint when project conventions
  favour simpler inline validation.

## Test focus

Add or update tests that cover:

- Successful validation with valid input.
- Missing required fields.
- Invalid field types, formats, lengths, and ranges.
- Invalid related-record identifiers.
- Array and nested-item validation.
- Authorization failure for unauthenticated or unauthorized users.
- Route model binding with an unauthorized or inaccessible resource.
- Correct data passed to the action or service.
- Validation error response structure and HTTP status.

## Review checklist

- [ ] All untrusted input is validated.
- [ ] Authorization is explicit and enforced on the server.
- [ ] Route-bound models are authorized.
- [ ] Ownership and tenant isolation are enforced where applicable.
- [ ] Validated data is used instead of the raw request payload.
- [ ] Client-supplied financial values, ownership fields, and privileges are not trusted.
- [ ] Validation messages are user-friendly and do not expose internals.
- [ ] Relevant tests cover valid, invalid, unauthorized, and boundary cases.
