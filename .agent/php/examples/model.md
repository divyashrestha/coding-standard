# Pattern: Eloquent Model

## Purpose

Use this pattern when creating or modifying an Eloquent model in a Laravel application.

A model represents a cohesive domain concept and owns persistence-related behaviour: attributes, casts, relationships, scopes, and narrowly scoped domain methods. It should not become a container for unrelated application workflows.

## Applies to

- Creating a new Eloquent model.
- Adding attributes, relationships, casts, or scopes.
- Preparing a model for route model binding.
- Protecting mass assignment and sensitive attributes.
- Enforcing database-level integrity alongside application validation.

## Rules demonstrated

- Use a cohesive model responsibility.
- Protect mass assignment deliberately.
- Use explicit attribute casts.
- Define relationships accurately.
- Use reusable query scopes.
- Avoid hidden side effects in accessors, mutators, events, and observers.
- Use route model binding safely with authorization.
- Use database constraints for critical integrity rules.

## Preferred implementation

```php
<?php

declare(strict_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;

final class Order extends Model
{
    use HasFactory;

    protected $fillable = [
        'user_id',
        'status',
        'total_minor_units',
        'currency',
    ];

    protected function casts(): array
    {
        return [
            'status' => OrderStatus::class,
            'total_minor_units' => 'integer',
            'currency' => 'string',
            'placed_at' => 'datetime',
        ];
    }

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    public function items(): HasMany
    {
        return $this->hasMany(OrderItem::class);
    }

    public function scopePlaced(Builder $query): Builder
    {
        return $query->whereNotNull('placed_at');
    }

    public function scopeForUser(Builder $query, int $userId): Builder
    {
        return $query->where('user_id', $userId);
    }

    public function isPending(): bool
    {
        return $this->status === OrderStatus::Pending;
    }
}
```

This example assumes:

- `OrderStatus` is a PHP enum.
- Money is stored as an integer number of minor units, such as pence or cents.
- `placed_at` is a database timestamp.
- The project uses model factories for tests.

Adapt casts, relationships, and column names to the project's actual schema and supported PHP and Laravel versions.

## Route model binding

Laravel can bind an `Order` model to a route parameter automatically:

```php
Route::apiResource('orders', OrderController::class);
```

For the `show`, `update`, and `destroy` actions, Laravel resolves`{order}` into an `Order` model instance:

```text
GET     /orders/{order}
PUT     /orders/{order}
PATCH   /orders/{order}
DELETE  /orders/{order}
```

Route model binding improves readability, but it does **not** authorize access.
Always authorize the resolved model in the controller or Form Request.

```php
public function show(Order $order): OrderResource
{
    $this->authorize('view', $order);

    return OrderResource::make($order->load('items'));
}
```

For ownership or multi-tenant data, scope the lookup explicitly rather than relying only on the route parameter:

```php
public function show(Request $request, Order $order): OrderResource
{
    $this->authorize('view', $order);

    abort_unless($order->user_id === $request->user()->id, 403);

    return OrderResource::make($order->load('items'));
}
```

Prefer a policy when authorization rules are reusable:

```php
public function view(User $user, Order $order): bool
{
    return $user->id === $order->user_id;
}
```

## Database migration example

Use application validation for user experience, but enforce important invariants in the database as well.

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('orders', function (Blueprint $table): void {
            $table->id();
            $table->foreignId('user_id')->constrained()->cascadeOnDelete();
            $table->string('status');
            $table->unsignedInteger('total_minor_units');
            $table->string('currency', 3);
            $table->timestamp('placed_at')->nullable();
            $table->timestamps();

            $table->index(['user_id', 'status']);
            $table->index('placed_at');
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('orders');
    }
};
```

Add indexes based on actual query patterns. Do not add speculative indexes without a clear lookup, join, ordering, or uniqueness requirement.

## Anti-patterns

Do not do this:

```php
final class Order extends Model
{
    protected $guarded = [];

    public function save(array $options = []): bool
    {
        // Hidden external API call or unrelated workflow.

        return parent::save($options);
    }
}
```

Avoid:

- Using `$guarded = []` without a deliberate, reviewed reason.
- Trusting client-supplied `user_id`, `tenant_id`, `status`, price, or total.
- Placing complex workflows in model events, observers, accessors, or mutators.
- Creating unexpected side effects when saving or reading a model.
- Returning sensitive attributes through serialization.
- Using broad or surprising default scopes.
- Assuming route model binding provides authorization.
- Assuming application validation alone guarantees database integrity.
- Adding indexes without a measured or clearly understood query need.

## Test focus

Add or update tests that cover:

- Attribute casting and serialisation.
- Relationships and eager loading behaviour.
- Reusable scopes.
- Mass-assignment protection.
- Authorization for route-bound models.
- Tenant or ownership isolation.
- Database constraints, uniqueness, and concurrency where relevant.
- Model factory creation and required test states.

## Review checklist

- [ ] The model has one cohesive domain responsibility.
- [ ] Mass assignment is deliberately protected.
- [ ] Casts and relationships are accurate.
- [ ] Scopes are reusable and clearly named.
- [ ] Route model binding is paired with authorization.
- [ ] Ownership and tenant isolation are enforced where applicable.
- [ ] Sensitive attributes are not exposed through serialization.
- [ ] Critical integrity rules are enforced by database constraints.
- [ ] Relevant tests cover behaviour, authorization, and data integrity.
