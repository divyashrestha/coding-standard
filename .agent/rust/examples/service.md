# Pattern: Service Object

## Purpose

Use this pattern when implementing a plain-Rust service that coordinates a
meaningful application workflow.

A service encapsulates a business operation involving multiple steps, several
objects, external integration, or atomicity/retry safety. It receives
**validated, authorized** input and returns `Result`. It is **not** a type for
every trivial one-liner. **No framework, DB, ORM, async runtime, or external
crate is assumed**; `ProductCatalog` is a project-implemented boundary; no
invented API. `#![forbid(unsafe_code)]`; no `unwrap`, no `panic!`, no `unsafe`,
no UB.

## Applies to

- Multi-step business workflows.
- Operations that create or update multiple related records.
- Operations that integrate with external systems.
- Operations that must be atomic, idempotent, or safely retryable.
- Business rules shared across callers (handlers, jobs, CLI, FFI).

## Rules demonstrated

- One clear responsibility; small public interface; explicit input/output.
- Validated, authorized input; not raw untrusted request; no trusting client
  ownership/financial/privilege fields; authoritative server-side values.
- `Result`, `Option`, `?`, no `unwrap`/`expect` prod, no panic normal, no
  silently swallowing, no `unsafe`.
- Specific `enum` error + `Display` + `std::error::Error`; no exposing internals.
- No hidden side effects; external side effects explicit; no raw SQL; no
  invented DB; `ProductCatalog` trait boundary; no `unsafe`.
- Make retryable operations idempotent where possible (consuming app).
- Keep business rules out of controllers/views; no invented crates.
- `checked_mul`/`checked_add` for money; `u64`; no `unwrap`.

## Preferred implementation

```rust
#![forbid(unsafe_code)]

// Plain-Rust service object. No external crates; no framework; no DB assumed.
// `ProductCatalog` is a project-implemented boundary trait (not invented).

/// Order line request. Validated + authorized before reaching the service.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct OrderItemInput {
    pub product_id: u64,
    pub quantity: u32,
}

/// Service input. `user_id` is server-set (authenticated); not client-trusted.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct PlaceOrderInput {
    pub user_id: u64,
    pub items: Vec<OrderItemInput>,
    pub notes: Option<String>,
}

/// Product read from authoritative store.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Product {
    pub id: u64,
    pub price_cents: u64,
}

/// Order line. `unit_price_cents` authoritative; `total_cents` computed.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct OrderItem {
    pub product_id: u64,
    pub quantity: u32,
    pub unit_price_cents: u64,
    pub total_cents: u64,
}

/// Order. `total_cents` authoritative server-side.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Order {
    pub id: u64,
    pub user_id: u64,
    pub items: Vec<OrderItem>,
    pub total_cents: u64,
    pub notes: Option<String>,
}

/// Specific domain errors; `Display` safe; `std::error::Error`; no internals.
#[derive(Debug, Clone, PartialEq, Eq)]
pub enum PlaceOrderError {
    NoItems,
    UnknownProduct(u64),
    InvalidQuantity(u64),
    /// Total arithmetic overflow; rejected, no `unwrap`, no UB.
    TotalOverflow,
}

impl core::fmt::Display for PlaceOrderError {
    fn fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result {
        match self {
            Self::NoItems => write!(f, "order has no items"),
            Self::UnknownProduct(id) => write!(f, "unknown product {id}"),
            Self::InvalidQuantity(id) => write!(f, "invalid quantity for product {id}"),
            Self::TotalOverflow => write!(f, "order total overflow"),
        }
    }
}

impl std::error::Error for PlaceOrderError {}

/// Authoritative product catalog boundary; project implements; not invented.
pub trait ProductCatalog {
    fn find(&self, product_id: u64) -> Option<Product>;
}

/// Service. `R: ProductCatalog`; no external framework; `Result`, no `unwrap`.
pub fn place_order<R: ProductCatalog>(
    catalog: &R,
    input: &PlaceOrderInput,
) -> Result<Order, PlaceOrderError> {
    if input.items.is_empty() {
        return Err(PlaceOrderError::NoItems);
    }

    let mut items = Vec::with_capacity(input.items.len());
    let mut total_cents: u64 = 0;

    for item in &input.items {
        // Validate quantity; no `unwrap`; `quantity == 0` rejected.
        if item.quantity == 0 {
            return Err(PlaceOrderError::InvalidQuantity(item.product_id));
        }

        // Authoritative product + price; `Option` -> error; no `unwrap`.
        let product = catalog
            .find(item.product_id)
            .ok_or(PlaceOrderError::UnknownProduct(item.product_id))?;

        // `checked_mul` + `checked_add`; no `unwrap`; no UB; no overflow wrap.
        let line_total_cents = product
            .price_cents
            .checked_mul(u64::from(item.quantity))
            .ok_or(PlaceOrderError::TotalOverflow)?;

        total_cents = total_cents
            .checked_add(line_total_cents)
            .ok_or(PlaceOrderError::TotalOverflow)?;

        items.push(OrderItem {
            product_id: product.id,
            quantity: item.quantity,
            unit_price_cents: product.price_cents,
            total_cents: line_total_cents,
        });
    }

    Ok(Order {
        // In real apps allocate `id` via persistence; synthetic here; no `unwrap`.
        id: 0,
        user_id: input.user_id, // server-set; not trusting client `user_id`.
        items,
        total_cents, // authoritative; not trusting client totals/prices.
        notes: input.notes.clone(),
    })
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::collections::BTreeMap;

    struct StubCatalog {
        products: BTreeMap<u64, u64>,
    }

    impl ProductCatalog for StubCatalog {
        fn find(&self, product_id: u64) -> Option<Product> {
            self.products
                .get(&product_id)
                .copied()
                .map(|price_cents| Product {
                    id: product_id,
                    price_cents,
                })
        }
    }

    fn catalog() -> StubCatalog {
        let mut products = BTreeMap::new();
        products.insert(1, 100);
        products.insert(2, 200);
        StubCatalog { products }
    }

    fn input(items: Vec<OrderItemInput>) -> PlaceOrderInput {
        PlaceOrderInput {
            user_id: 7,
            items,
            notes: None,
        }
    }

    #[test]
    fn computes_authoritative_total() {
        let result = place_order(
            &catalog(),
            &input(vec![
                OrderItemInput {
                    product_id: 1,
                    quantity: 2,
                },
                OrderItemInput {
                    product_id: 2,
                    quantity: 1,
                },
            ]),
        );

        let order = result.expect("order should succeed");
        assert_eq!(order.total_cents, 400);
        assert_eq!(order.items.len(), 2);
        assert_eq!(order.items[0].unit_price_cents, 100);
        assert_eq!(order.user_id, 7);
    }

    #[test]
    fn empty_items_is_error() {
        assert_eq!(
            place_order(&catalog(), &input(vec![])),
            Err(PlaceOrderError::NoItems)
        );
    }

    #[test]
    fn unknown_product_is_error() {
        assert_eq!(
            place_order(
                &catalog(),
                &input(vec![OrderItemInput {
                    product_id: 999,
                    quantity: 1
                }])
            ),
            Err(PlaceOrderError::UnknownProduct(999))
        );
    }

    #[test]
    fn zero_quantity_is_error() {
        assert_eq!(
            place_order(
                &catalog(),
                &input(vec![OrderItemInput {
                    product_id: 1,
                    quantity: 0
                }])
            ),
            Err(PlaceOrderError::InvalidQuantity(1))
        );
    }

    #[test]
    fn overflow_is_error_not_panic() {
        let mut products = BTreeMap::new();
        products.insert(1, u64::MAX);
        let cat = StubCatalog { products };
        assert_eq!(
            place_order(
                &cat,
                &input(vec![OrderItemInput {
                    product_id: 1,
                    quantity: 2
                }])
            ),
            Err(PlaceOrderError::TotalOverflow)
        );
    }
}
```

This example assumes `ProductCatalog` is implemented by the project (DB,
cache, external service, test stub); no DB/ORM/framework/async crate assumed.
Persistence/transactions/idempotency are consuming-app concerns; **no invented
DB API**; no `unsafe`; no UB. `Product`, `Order`, prices are synthetic;
`id`/`total_cents` not trusted from client. `#[cfg(test)]` tests are examples;
`cargo test`. No claiming unrun tests.

Adapt naming, error strategy, `Order` fields, `ProductCatalog`, `From`/
`TryFrom`, `thiserror`/`anyhow` **if**, `serde` **if**, and persistence to
project conventions.

## Caller usage

```rust
// Validated + authorized input; `user_id` server-set; no `unwrap`; no `unsafe`.
let input = PlaceOrderInput {
    user_id: authenticated_user_id, // not from untrusted body
    items: validated_items,          // `TryFrom`, boundary-validated
    notes,
};

let order = place_order(&catalog, &input)?; // `?`, `Result`, no `unwrap`.
```

Catch/handle only specific `PlaceOrderError` at boundary; never `panic!`; no
`unwrap`; no exposing internals. (No framework shown; project adapts.)

## Service contract

```rust
pub fn place_order<R: ProductCatalog>(
    catalog: &R,
    input: &PlaceOrderInput,
) -> Result<Order, PlaceOrderError>;
```

Prefer:

- Descriptive fn name; explicit keyword-ish args / input struct; `&`/`&mut`
  borrowing; no hidden globals; `#![forbid(unsafe_code)]`.
- Validated, authorized input; `TryFrom`/`FromStr`; no raw untrusted; no
  trusting `user_id`/`role`/`admin`/ownership/financial/status.
- `Result<T, E>`; `Option`; `?`; specific `enum` error; `Display` + `Error`;
  `#[non_exhaustive]`; `#[must_use]`; no `unwrap`; no panic normal; no
  `unsafe`; no UB.
- `checked_*`/`saturating_*`/`wrapping_*` deliberate; money `u64` minor units
  / `i64`... project; no `f64` money; no `unwrap`.
- No invented crates; no `unsafe`; no `mem::transmute`; no `unwrap`.

Avoid:

- `unwrap`, `expect`, `panic!`, `unreachable!`, `todo!`, `unimplemented!`,
  `unsafe`, `transmute`, `mem::forget`, UB.
- Raw untrusted input; trusting client `user_id`/`tenant_id`/`role`/`admin`/
  ownership/price/`total`/`status`.
- Combining unrelated workflows; service for trivial op; hiding side effects;
  raw SQL; invented DB/framework; `unsafe`; no exposing internals.

## Error handling & safety

`Result`; `Option`; `?`; no silent; no `unwrap` prod; no panic normal;
`Display` safe; no internals; no secrets; `#[non_exhaustive]`; `From`;
`std::error::Error`; no `unsafe`; **no UB**. No invented `thiserror`/`anyhow`.
No `catch_unwind` for normal. `panic=abort`/`unwind` project. `Mutex`
poisoning `Result`. (No `rescue`; Rust `match`/`?`.)

## Idempotency & retries

Where retryable: no duplicate/irreversible; unique keys; idempotency keys;
status checks; already-done; bounded retry backoff; project queue/job; no
infinite permanent retry; no invented. (No DB assumed.)

## Anti-patterns

```rust
pub fn create(params: Vec<(String, String)>) -> Order {
    // raw untrusted; no validation; no authz; no `Result`; `unwrap`/`panic!`;
    // `unsafe`; no `#![forbid(unsafe_code)]`; mass-assign sensitive.
    unimplemented!()
}
```

Avoid `unwrap`, `expect`, `panic!`, `unsafe`, `unimplemented!`, `todo!`,
`unreachable!`, raw input, trusting client ownership/financial/privilege,
combining workflows, hiding side effects, inventing crates, `unwrap` on
external, `mem::transmute`, swallowing, `println!` secrets.

## Test focus

`cargo test`, `cargo test --doc`, `cargo nextest` **if**; `#[cfg(test)]`;
`assert!`, `assert_eq!`, `assert_ne!`, `matches!`, `#[should_panic]`; no
`#[ignore]` hiding; no weakened; no `unwrap` hiding real bug; `Result`
`Ok`/`Err`, `None`/`Some`, boundary, invalid, `UnknownProduct`, `NoItems`,
`InvalidQuantity`, `TotalOverflow`, overflow not panic; authoritative totals;
no `unsafe`; no UB; `Miri` **if**; synthetic; no secrets; no unrun claims.

## Review checklist

- [ ] One responsibility; small `pub`; `#![forbid(unsafe_code)]`.
- [ ] Validated + authorized input; no raw untrusted; no trusting client;
      authoritative server-side; no invented crates/DB.
- [ ] `Result`/`Option`/`?`; no `unwrap`/`expect`/`panic!`/`unsafe`; no
      swallowing; specific `enum` error + `Display` + `Error`; no internals.
- [ ] `checked_*`; no UB; `matches!`; no `unreachable!`; no `unimplemented!`.
- [ ] No raw SQL; `ProductCatalog` boundary; persistence/transaction project;
      no invented; idempotent where relevant.
- [ ] `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`, `cargo
      test --doc` run **if configured**; no unrun claims; `Miri` **if**.
