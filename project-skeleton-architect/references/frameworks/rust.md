# Rust

## Idiomatic Structure

```text
src/
  lib.rs
  main.rs
  orders/
tests/
benches/
examples/
```

Rust modules and crates are strong boundaries. Prefer clear modules over architecture ceremony.

## Conventions

- Use `lib.rs` for reusable logic and `main.rs` for binary entrypoint.
- Use `mod.rs` or modern `module.rs`/`module/` style consistently.
- Integration tests live in `tests/`; unit tests often live beside modules.
- Use Cargo workspaces for multi-crate systems.

## Naming

- Modules and files use snake_case.
- Types use PascalCase.
- Traits name behavior: `PaymentGateway`, `OrderRepository`.

## Carrying Architecture Patterns

- Clean/Hexagonal maps through traits and adapters.
- DDD can use modules for aggregates/domain services.
- Modular Monolith can use workspace crates or `src/<module>`.
- Microservices should be separate crates/services only when operationally needed.

## Common Antipatterns

- OOP-style service hierarchies copied from Java.
- Too many crates before boundaries stabilize.
- Trait abstractions for every concrete type.
- `utils.rs` collecting unrelated functions.

## Minimal Feature

```text
src/orders/
  mod.rs
  order.rs
  place_order.rs
  repository.rs
tests/orders_flow.rs
```
