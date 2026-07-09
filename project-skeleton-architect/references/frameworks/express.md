# Express

## Idiomatic Structure

```text
src/
  server.ts
  app.ts
  routes/
  features/
  middleware/
  config/
tests/
```

Express is unopinionated; impose just enough structure to avoid route files becoming the app.

## Conventions

- Keep `app` construction separate from server listen for testing.
- Keep route handlers thin.
- Use middleware for cross-cutting HTTP concerns only.
- Put business behavior in feature modules or services.

## Naming

- `orders.routes.ts`, `place-order.ts`, `order.repository.ts`.
- Prefer feature folders over global technical folders once features grow.

## Carrying Architecture Patterns

- MVC can use routes/controllers/services/models.
- Clean/Hexagonal works by keeping routes as inbound adapters and feature use cases as core.
- Modular Monolith requires explicit feature public APIs and import rules.

## Common Antipatterns

- All routes in one file.
- Middleware containing business workflows.
- `utils` holding database, auth, and feature helpers together.
- No composition boundary for external services.

## Minimal Feature

```text
src/features/orders/
  orders.routes.ts
  place-order.ts
  order.ts
  order.repository.ts
  orders.test.ts
```
