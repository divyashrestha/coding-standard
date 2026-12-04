# Pattern: Rails Controller

## Purpose

Use this pattern when implementing or modifying an HTTP endpoint in a Ruby on Rails application.

A controller coordinates an HTTP request. It should authenticate, authorize, apply strong parameters, scope data access, delegate meaningful work to a service object, and return an appropriate response. It should not contain complex business rules, raw SQL, persistence orchestration, or external-service
calls.

## Applies to

- Rails web controllers
- Rails API controllers (`ActionController::API`)
- RESTful CRUD endpoints
- Endpoints that delegate work to service objects

## Rules demonstrated

- Keep controller actions small and focused.
- Authenticate protected actions.
- Authorize access to protected actions and resources on the server.
- Scope record access to the permitted user, tenant, or owner (no IDOR).
- Apply `strong_parameters`; permit only expected attributes; no mass assignment.
- Validate untrusted request input before using it; validation is not authorization.
- Delegate multi-step workflows to a service object.
- Return appropriate HTTP status codes; no rendering raw exception details.
- Avoid exposing internal errors, stack traces, SQL, credentials, or sensitive data; no trusting client-supplied ownership/role/privilege fields.

## Preferred implementation

```ruby
# frozen_string_literal: true

class OrdersController < ApplicationController
  # Project's authentication provides `current_user`; adapt to project mechanism.
  before_action :require_authentication!
  before_action :set_order, only: %i[show update destroy]

  # GET /orders
  def index
    orders = current_user.orders.includes(:items).order(created_at: :desc)
    # MUST paginate in real endpoints; use the project's paginator (not assumed here).
    render json: orders
  end

  # POST /orders
  def create
    result = PlaceOrder.call(
      user: current_user,
      shipping_address_id: order_params[:shipping_address_id],
      items: order_params[:items_attributes] || [],
      notes: order_params[:notes]
    )

    if result.success?
      # Reviewed serialization; prefer an explicit serializer/Jbuilder in projects.
      render json: result.order, status: :created
    else
      render json: { errors: result.errors }, status: :unprocessable_entity
    end
  end

  # GET /orders/:id
  def show
    render json: @order
  end

  private

  def set_order
    # Scope lookup to the authenticated user's records (prevents IDOR).
    # Authorization (project's policy mechanism) is still required separately.
    @order = current_user.orders.find(params[:id])
  end

  def order_params
    params
      .require(:order)
      .permit(:shipping_address_id, :notes, items_attributes: %i[product_id quantity])
  end

  def require_authentication!
    head :unauthorized unless current_user
  end
end
```

This example assumes:

- The project uses Rails `strong_parameters`.
- `current_user` is provided by the project's authentication; adapt naming.
- `Order` `has_many :items`; `current_user.orders` scopes records.
- `PlaceOrder` (see `service.md`) is a plain-Ruby service returning a `Result`.
- Authorization must also be enforced server-side (e.g. project policy objects if present); scoped lookup is not a substitute for authorization.
- `render json:` uses reviewed `as_json`/serialization; use an explicit serializer in real projects. Pagination uses the project's paginator.
- CSRF protection (`protect_from_forgery`) is retained for session-authenticated browser apps; not disabled.

Adapt response format, authorization mechanism, service interface, and pagination to the project's established conventions. Avoid endless-method shorthand and version-specific Ruby unless the project's minimum Ruby supports it.

## Route example

Use RESTful routes.

```ruby
# config/routes.rb
Rails.application.routes.draw do
  resources :orders, only: %i[index create show update destroy]
end
```

This registers conventional RESTful routes:

| Action | Method | URI | Route name |
|---|---|---|---|
| Index | GET | `/orders` | `orders_path` / `orders` |
| Create | POST | `/orders` | `orders_path` / `orders` |
| Show | GET | `/orders/:id` | `order_path` / `order` |
| Update | PATCH/PUT | `/orders/:id` | `order_path` / `order` |
| Destroy | DELETE | `/orders/:id` | `order_path` / `order` |

Use `only:` / `except:` to expose required actions; don't register unused routes. Apply authentication (`before_action`, middleware) appropriately. No business logic in routes. (Authentication filter name above is illustrative.)

## Anti-patterns

Do not do this:

```ruby
# frozen_string_literal: true

class OrdersController < ApplicationController
  def create
    # Complex workflow, validation, authorization, persistence, and external
    # API calls all placed in the controller.
    order = Order.create(params[:order]) # mass assignment; unscoped; no checks
    render json: order
  end
end
```

Avoid:

- `params.permit!`, passing `params` wholesale to `create`/`update`, or mass assignment of sensitive fields.
- Trusting client-supplied `user_id`, `tenant_id`, `role`, `admin`, `owner_id`, `status`, price, `total`, or ownership fields; set authoritative values server-side.
- Placing business rules, DB transactions, raw SQL, or external API calls in the controller.
- Querying unscoped records when ownership/tenancy applies; no IDOR.
- Returning whole models without reviewing serialized attributes/relationships.
- `render` raw exception messages, stack traces, SQL, internals; `rescue Exception` broadly; exposing secrets.
- Disabling CSRF, authentication, or authorization to make a task pass.
- Performing authorization only at routing while ignoring resource-level checks.

## Test focus

Add or update tests that cover:

- Successful request handling and expected response status.
- Validation failure for invalid or missing input.
- Authentication failure for unauthenticated requests.
- Authorization failure for unauthorized users.
- Tenant or ownership isolation, where applicable (no IDOR).
- No mass assignment of sensitive attributes; strong-parameter filtering.
- Correct delegation to the service object; no business logic in controller.
- Response shape and no exposure of sensitive attributes; stable error shape.
- CSRF retained for session-authenticated apps; no `rescue` swallowing.

## Review checklist

- [ ] Action is small; authn + authz; CSRF; strong params; no mass assignment.
- [ ] Records scoped to permitted user/tenant/owner; no client-set privilege.
- [ ] Workflow delegated; no raw SQL/business logic; no broad rescue.
- [ ] Correct status; safe response; no internals; no secrets.
- [ ] RESTful routes; `only`/`except`; named routes; no logic in routes.
- [ ] Tests added; validation + authz + tenant + response covered.
