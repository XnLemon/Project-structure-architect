# Angular

## Idiomatic Structure

```text
src/app/
  core/
  shared/
  features/
    orders/
      pages/
      components/
      services/
      orders.routes.ts
```

Angular's modules, standalone components, dependency injection, and routing conventions should guide structure.

## Conventions

- Use feature areas for routes and business capability.
- Keep singleton application services in `core` only when truly app-wide.
- Keep reusable presentational components in `shared`.
- Use Angular CLI naming where applicable.

## Naming

- `order-list.component.ts`, `orders.service.ts`, `orders.routes.ts`.
- Tests use `*.spec.ts`.

## Carrying Architecture Patterns

- Feature modules/standalone route features support modular monolith-like boundaries.
- Clean/Hexagonal ideas can isolate domain/state/API services inside a feature.
- DDD is useful only when frontend domain rules are substantial.

## Common Antipatterns

- `core` and `shared` containing feature business logic.
- Components directly calling many unrelated APIs.
- Splitting every feature by global technical layers.
- Ignoring Angular DI and routing conventions.

## Minimal Feature

```text
src/app/features/orders/
  orders.routes.ts
  pages/orders-page.component.ts
  components/order-list.component.ts
  services/orders-api.service.ts
  state/orders.store.ts
```
