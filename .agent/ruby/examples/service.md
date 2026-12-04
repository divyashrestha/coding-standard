# Pattern: Service Object

## Purpose

Use this pattern when implementing a plain-Ruby service that coordinates a meaningful application workflow.

A service encapsulates a business operation involving multiple steps, several objects, external integration, or atomicity/retry safety. It receives validated, authorized input and returns a predictable result or raises a well-defined domain error. It is **not** a class for every trivial one-liner.

## Applies to

- Multi-step business workflows.
- Operations that create or update multiple related records.
- Operations that integrate with external APIs or payment providers.
- Operations that dispatch jobs, events, or notifications.
- Operations that must be atomic, idempotent, or safely retryable.
- Business rules shared by controllers, jobs, commands, and API endpoints.

## Rules demonstrated

- Give the service one clear responsibility; small public interface.
- Accept explicit, validated, authorized input; not raw `params`/request.
- Calculate authoritative values on the server.
- Use a transaction for related database writes that must be atomic.
- Handle expected domain failures explicitly; specific `StandardError` subclass or a defined `Result`; no `rescue Exception`; no silently swallowing.
- Make external side effects visible; dispatch jobs/notifications after commit.
- Make retryable operations idempotent where possible.
- Keep business rules out of controllers, views, and jobs.
- No invented gems (e.g. no requiring `interactor`/`dry-*`); plain Ruby.

## Preferred implementation

### Result value object

```ruby
# frozen_string_literal: true

Result = Struct.new(:success, :order, :errors, keyword_init: true) do
  def success?
    success
  end

  def failure?
    !success
  end
end
```

Use a small value object (`Struct` / `Data.define` on supported Ruby, or a simple class) for explicit results instead of ambiguous mixed shapes.

### Service

```ruby
# frozen_string_literal: true

# app/services/place_order.rb
class PlaceOrder
  class UnavailableProductError < StandardError; end

  Result = Struct.new(:success, :order, :errors, keyword_init: true) do
    def success?
      success
    end

    def failure?
      !success
    end
  end

  def self.call(user:, shipping_address_id:, items:, notes: nil)
    new(user: user, shipping_address_id: shipping_address_id, items: items, notes: notes).call
  end

  def initialize(user:, shipping_address_id:, items:, notes: nil)
    @user = user
    @shipping_address_id = shipping_address_id
    @items = items
    @notes = notes
  end

  def call
    return failure(["no items"]) if @items.empty?

    shipping_address = @user.shipping_addresses.find_by(id: @shipping_address_id)
    return failure(["shipping address not found"]) if shipping_address.nil?

    products = load_products
    order = nil

    ActiveRecord::Base.transaction do
      order = create_order_with_items!(shipping_address, products)
    end

    # Dispatch after commit when depending on committed DB state; job must be
    # idempotent. (Active Job; project-configured adapter; not assuming.)
    ProcessOrderJob.perform_later(order.id)

    success(order)
  rescue UnavailableProductError => e
    failure([e.message])
  end

  private

  def load_products
    ids = @items.map { |item| item[:product_id] }

    # Key by string id so `where` works for string or integer PKs and string
    # params; re-check size against requested unique ids. (`index_by` from
    # ActiveSupport would also work in Rails; `each_with_object` is core Ruby.)
    products = Product.where(id: ids).each_with_object({}) do |product, map|
      map[product.id.to_s] = product
    end

    raise UnavailableProductError, "unavailable product" if products.size != ids.map(&:to_s).uniq.size

    products
  end

  def create_order_with_items!(shipping_address, products)
    order = Order.create!(
      user: @user,
      shipping_address: shipping_address,
      status: "pending",
      notes: @notes
    )

    total_cents = 0

    @items.each do |item|
      product = products[item[:product_id].to_s]
      raise UnavailableProductError, "unavailable product" if product.nil?

      quantity = parse_quantity(item[:quantity])
      raise UnavailableProductError, "invalid quantity" if quantity <= 0

      line_total_cents = product.price_cents * quantity
      total_cents += line_total_cents

      order.items.create!(
        product: product,
        quantity: quantity,
        unit_price_cents: product.price_cents,
        total_cents: line_total_cents
      )
    end

    order.update!(total_cents: total_cents)
    order
  end

  def parse_quantity(value)
    Integer(value.to_s, 10)
  rescue ArgumentError, TypeError
    raise UnavailableProductError, "invalid quantity"
  end

  def success(order)
    Result.new(success: true, order: order, errors: [])
  end

  def failure(errors)
    Result.new(success: false, order: nil, errors: errors)
  end
end
```

This example assumes:

- `Order`, `OrderItem`, `Product`, `ShippingAddress`, `User` Active Record models with deliberate associations + mass-assignment protection.
- Product prices are stored as integer minor units (`price_cents`); the service computes authoritative `total_cents`, not trusting client totals.
- `items` are pre-validated, symbol-keyed (`{ product_id:, quantity: }`); controller uses `strong_parameters`; service re-checks.
- `ProcessOrderJob` is an Active Job safe to run after commit + idempotent.
- `protect_from_forgery`, authn/authz handled at boundary; service receives an authorized `user`; no raw `params`.
- `Struct.new(..., keyword_init: true)` (Ruby 2.5+); avoid `Data.define` unless minimum Ruby supports it; endless methods avoided for compatibility.

Adapt method name, result type, exception strategy, job dispatch, pagination, and serialization to project conventions.

## Controller usage

The controller authenticates + authorizes + applies strong parameters, then delegates; rescue only expected domain errors at the HTTP boundary.

```ruby
# frozen_string_literal: true

class OrdersController < ApplicationController
  before_action :require_authentication!

  def create
    result =
      PlaceOrder.call(
        user: current_user,
        shipping_address_id: order_params[:shipping_address_id],
        items: order_params[:items_attributes] || [],
        notes: order_params[:notes]
      )

    if result.success?
      render json: result.order, status: :created
    else
      render json: { errors: result.errors }, status: :unprocessable_entity
    end
  end

  private

  def order_params
    params.require(:order).permit(:shipping_address_id, :notes, items_attributes: %i[product_id quantity])
  end

  def require_authentication!
    head :unauthorized unless current_user
  end
end
```

Catch only expected domain errors at the HTTP boundary if you rescue at all; never `rescue Exception`; never expose internal exception details, stack traces, SQL, or credentials. (This snippet relies on `result`, not raising, for expected failures.)

## Service contract

Keep the public interface small and explicit.

```ruby
PlaceOrder.call(user:, shipping_address_id:, items:, notes: nil) # => Result
```

Prefer:

- A descriptive `call` / `self.call`; explicit keyword args or a value object.
- Validated, authorized input; not raw `params`.
- A typed result (`Result`) or documented `nil` + specific domain error.
- Explicit dependencies injected in `initialize`.
- One clear responsibility.

Avoid:

- Passing `params`, `ActionDispatch::Request`, or untrusted data into the service.
- Trusting client-supplied `user_id`, `tenant_id`, `status`, price, `total`, `role`, `admin`, or ownership fields.
- Ambiguous mixed return shapes; silently swallowing; `rescue Exception`.
- Hiding side effects (emails, jobs, events, API calls).
- Creating a service for every trivial one-line operation; combining unrelated workflows.
- Requiring an unlisted gem; prefer plain Ruby.

## Transactions and side effects

Use `ActiveRecord::Base.transaction` when multiple DB writes must commit/roll back together; rollback on raise; `requires_new`, `isolation` reviewed.

```ruby
ActiveRecord::Base.transaction do
  # Related database writes.
end
```

Careful with external side effects:

- Don't assume external API success because DB transaction succeeded, or vice versa; no external API inside a transaction without partial-failure handling.
- Dispatch jobs/notifications/events **after commit** when depending on committed state; `after_commit`; `enqueue_after_transaction_commit` where supported; not inside transaction.
- Make retryable operations idempotent; outbox if delivery guarantees critical.
- `ProcessOrderJob.perform_later(order.id)` — small serializable args; no sensitive payload.

```ruby
ProcessOrderJob.perform_later(order.id)
```

## Failure handling

| Failure type | Example | Expected handling |
|---|---|---|
| Validation failure | Invalid input shape/range | Reject before service; `422` at HTTP boundary; `errors` result |
| Authorization failure | User cannot create order | Authorization; `403`; not a domain error |
| Expected domain failure | Product unavailable / address invalid | Specific `StandardError` or `Result.failure`; controlled response |
| Unexpected system failure | DB/external failure | Report; safe generic response; `500`; no internals |

No exceptions for ordinary control flow; specific `StandardError` subclasses; `rescue` specific at boundary; preserve `cause`; `ensure`; bounded `retry` with backoff.

## Idempotency and retries

Make retryable operations idempotent where possible; no duplicate records or repeated irreversible side effects.

Useful techniques:

- DB unique constraints for natural business keys.
- Idempotency keys supplied by client where appropriate.
- Status checks before irreversible operations.
- Controlled retries with backoff for transient failures.
- Explicit already-completed handling; `ActiveJob::DiscardOn` / `retry_on`.
- Handle deleted/changed records safely.

Do not retry permanent failures indefinitely.

## Anti-patterns

```ruby
# frozen_string_literal: true

class OrderService
  def create(params)
    Order.create(params) # raw params; no validation; no authz; no transaction
  end
end
```

Avoid:

- Passing `params` or raw request data; mass assignment; trusting client ownership/role/financial/status fields.
- Combining unrelated workflows; service for every trivial op.
- Hiding side effects; external API inside transaction w/o partial-failure.
- `rescue Exception`, bare `rescue`, empty rescue, swallowing; exposing internals; exceptions for normal control flow.
- Inventing gems; no `Marshal.load`/`YAML.load` on untrusted input.

## Test focus

Add or update tests that cover:

- Successful workflow + returned result; no claiming unrun tests.
- Correct authoritative calculation (e.g. totals, prices server-side).
- Persistence of all related records.
- Transaction rollback when a related write fails.
- Expected domain failure + `Result.failure` / raised domain error.
- Authorization assumptions + ownership/tenant boundaries.
- External side effects incl. job dispatch + after-commit behaviour.
- Idempotency + retry behaviour where relevant; no permanent infinite retry.
- Failure paths for external integrations.
- No mass assignment; no raw `params`; no secrets.

## Review checklist

- [ ] One clear responsibility; small public interface; `self.call`.
- [ ] Validated + authorized input; no raw `params`; no trusting client fields.
- [ ] Authoritative server-side values; no trusting totals/prices/roles.
- [ ] `ActiveRecord::Base.transaction` for atomic writes; partial failure.
- [ ] Specific `StandardError` / `Result`; no `rescue Exception`; no swallowing.
- [ ] Side effects visible; after-commit; idempotent; serializable payloads.
- [ ] No invented gems; no unsafe deserialization/SQL/shell.
- [ ] Relevant tests (success/failure/transaction/side-effect/idempotency).
