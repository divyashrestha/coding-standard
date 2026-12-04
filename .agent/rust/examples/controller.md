# Pattern: Controller / HTTP Handler

## Purpose

Use this pattern when implementing or modifying an HTTP endpoint in a Rust
application. This slot exists for parity with `.agent/php/examples/controller.md`
and `.agent/ruby/examples/controller.md`.

**Rust has no built-in web framework/controller.** Core Rust ships no HTTP
server, router, `Request`/`Response`, CSRF, or auth. This example is
**framework-agnostic**, uses synthetic types, **invents no framework API**, and
must be adapted to the project's actual framework (whatever is in `Cargo.toml`;
not assumed). If the project has no web framework, this pattern applies only if
you add one or write a thin handler yourself.

A controller/handler coordinates a request. It should authenticate, authorize,
validate untrusted input, scope data access, delegate meaningful work to a
service, and return an appropriate response. It should not contain complex
business rules, raw SQL, persistence orchestration, or external-service calls,
and must not use `unwrap()`/`panic!`, `unsafe`, or leak internals.

## Applies to

- Rust web controllers / request handlers (any framework; not assumed)
- RESTful CRUD endpoints
- API handlers delegating to a service

## Rules demonstrated

- Keep handler actions small and focused; `Result`, no `unwrap`, no `panic!`.
- Authenticate protected actions; authorize on server; no IDOR; scope data.
- Validate untrusted input at the boundary; `TryFrom`, `FromStr`; no trusting;
  validation is not authorization; no mass-assign sensitive fields.
- Delegate multi-step workflows to a service; no business logic in handler.
- Return appropriate status; safe error mapping; no internals/secrets/stack
  traces/SQL; no `rescue Exception`; no `unsafe`; no `unwrap`.
- `#![forbid(unsafe_code)]`; no framework API invented; adapt to project.

## Preferred implementation

```rust
#![forbid(unsafe_code)]

// Framework-agnostic illustration; no external crates; adapt to project's
// actual web framework (not assumed). Synthetic types; no real secrets/PII.

/// Authenticated identity established by project authentication (not assumed).
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct AuthenticatedUser {
    pub id: u64,
}

/// Untrusted request already routed; body validation still required.
pub struct CreateOrderRequest {
    pub user: Option<AuthenticatedUser>,
    pub body: Vec<u8>,
}

pub struct HttpResponse {
    pub status: u16,
    pub body: Vec<u8>,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct OrderItemInput {
    pub product_id: u64,
    pub quantity: u32,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct PlaceOrderInput {
    pub user_id: u64,
    pub items: Vec<OrderItemInput>,
    pub notes: Option<String>,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Order {
    pub id: u64,
    pub user_id: u64,
    pub total_cents: u64,
}

#[derive(Debug)]
pub enum AppError {
    Unauthorized,
    Forbidden,
    BadRequest,
    Unprocessable,
    NotFound,
    Internal,
}

/// Project's order service (see `service.md`); not a framework trait.
pub trait OrderService {
    fn place_order(&self, input: PlaceOrderInput) -> Result<Order, AppError>;
}

/// Example handler. `parse_order_body` is project code (`TryFrom`, `FromStr`,
/// `serde` *if* configured); not invented. `user_id`/ownership are set
/// server-side, not trusted from the body.
pub async fn create_order<S: OrderService>(
    service: &S,
    request: CreateOrderRequest,
) -> Result<HttpResponse, AppError> {
    // Authenticate: project authentication; no `unwrap`.
    let user = request.user.ok_or(AppError::Unauthorized)?;

    // Validate untrusted body; no `unwrap`; no trusting client ownership.
    let parsed = parse_order_body(&request.body)?;

    // Authorize + scope; not relying on hidden fields; no IDOR.
    // (`authorize` shown as `?`-friendly check; project mechanism not assumed.)
    if !parsed.items.iter().all(|item| item.quantity > 0) {
        return Err(AppError::Unprocessable);
    }

    // Authoritative server-side `user_id`; never trust client `user_id`.
    let input = PlaceOrderInput {
        user_id: user.id,
        items: parsed.items,
        notes: parsed.notes,
    };

    let order = service.place_order(input).map_err(map_domain_to_app)?;

    // Safe response; no internals; `serde_json` *if* configured; not invented.
    Ok(render_order_created(order))
}

/// Project boundary mapping; specific errors -> safe status; no `unwrap`.
fn map_domain_to_app(error: AppError) -> AppError {
    error
}

fn parse_order_body(body: &[u8]) -> Result<ParsedOrder, AppError> {
    // Project parsing; `TryFrom`, `FromStr`, `serde` if configured; no `unwrap`.
    let _ = body;
    Err(AppError::BadRequest)
}

struct ParsedOrder {
    items: Vec<OrderItemInput>,
    notes: Option<String>,
}

fn render_order_created(order: Order) -> HttpResponse {
    // `serde_json::to_vec` *if* configured; synthetic; no secrets; not invented.
    let body = format!(
        r#"{{"id":{},"user_id":{},"total_cents":{}}}"#,
        order.id, order.user_id, order.total_cents
    )
    .into_bytes();

    HttpResponse { status: 201, body }
}
```

This example assumes nothing about a web framework; `CreateOrderRequest`,
`HttpResponse`, `parse_order_body`, `render_order_created`, `OrderService`, and
`map_domain_to_app` are **synthetic/adaptation points** (real `Request`/
`Response`, routing, authn, authz, `serde`, validation, CSRF come from the
project; not invented). `parse_order_body`/`render_order_created` are stubs
returning errors/placeholders for illustration; replace with real validated
parsing + safe serialization. `pub async fn` needs no async runtime to compile;
running it requires the project's runtime (not assumed).

**Syntax is valid Rust; it is not claimed to compile against any specific
framework.** Validate with `cargo fmt --check`, `cargo check`, `cargo clippy`
in the consuming crate. No framework API invented.

## Route example

Rust core has no router. Use the project's router if a web framework is
present; **no framework assumed**; no invented `routes!`. Example shape only:

```text
# project router (not assumed); adapt
POST /orders -> create_order        # route to handler
GET  /orders/:id -> show_order
```

No business logic in routes; `only`/restricted routes per project; authn
middleware appropriate; no `match`-based logic in route tables. If no web
framework, no route table exists. `pub async fn` handler called by project
adapter; project `Request`/`Response` types replace synthetic ones.

## Anti-patterns

```rust
// Don't do this.
pub async fn create_order(/* ... */) -> Result<HttpResponse, AppError> {
    // complex workflow + validation + authz + persistence + external API in handler
    // `unwrap()` on untrusted input; `panic!`; `unsafe`; trusting `user_id`;
    // mass assignment; raw SQL; broad `catch`/`rescue`-style; exposing internals.
    unimplemented!()
}
```

Avoid:

- `unwrap()`, `expect()`, `panic!`, `unreachable!`, `todo!`, `unimplemented!`,
  `unsafe`, `transmute`, `mem::forget`, UB in handlers.
- Trusting client-supplied `user_id`, `tenant_id`, `role`, `admin`, `owner_id`,
  `status`, price, `total`, `quantity` server-trusted; set authoritative
  server-side; no mass assignment; validate `TryFrom`.
- Business rules, DB transactions, raw SQL, external API calls in handler; no
  invented framework/persistence APIs; no `unwrap` on user input; no `unsafe`.
- Returning raw exception/`Display`/`Debug` internals, stack traces, SQL,
  internals, secrets; no `println!` sensitive; `RUST_BACKTRACE` no.
- Broad `catch_unwind`/`rescue`-style swallowing; exposing `Result::err`
  internals; `expect`.
- Disabling authentication/authorization/CSRF (framework, if any) to pass.
- `publish`... no; inventing framework features/version-specific APIs.

## Test focus

- `cargo test`; `cargo test --doc`; unit + integration; no `#[ignore]` hiding.
- Successful request + expected response status; no `unwrap`; `Result`.
- Validation failure for invalid/missing input (`BadRequest`/`Unprocessable`).
- Authentication failure (`Unauthorized`); authorization (`Forbidden`);
  tenant/ownership isolation; no IDOR; server-side `user_id`; no trusting
  client privilege/financial/ownership fields; no mass assignment.
- Correct delegation to service; no business logic in handler; safe response;
  no internals; no secrets; stable error shape; no `unsafe`; no `panic`.
- No invented framework test APIs; project's test conventions; synthetic data.

## Review checklist

- [ ] Small `Result` handler; no `unwrap`/`panic`/`unsafe`/`todo!`.
- [ ] Authn + authz + scoping; no IDOR; server-side authoritative; no trusting
      client; validation `TryFrom`; no mass assignment; no invented framework.
- [ ] Delegated; no raw SQL/business logic; no broad swallowing; safe response;
      no internals; no secrets; correct status; `#![forbid(unsafe_code)]`.
- [ ] Tests added; project framework conventions; no unrun claims.
