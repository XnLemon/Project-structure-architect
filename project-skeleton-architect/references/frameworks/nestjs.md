# NestJS

## Idiomatic Structure

```text
src/
  app.module.ts
  main.ts
  orders/
    orders.module.ts
    orders.controller.ts
    orders.service.ts
    dto/
    entities/
test/
```

Nest's module system is the primary boundary tool.

## Conventions

- Use modules to group controllers, providers, DTOs, and persistence.
- Keep `main.ts` as bootstrap and composition entry.
- Use `*.module.ts`, `*.controller.ts`, `*.service.ts`, `*.spec.ts`.
- Keep e2e tests under `test/` when using Nest defaults.

## Naming

- `orders.module.ts`, `orders.controller.ts`, `place-order.service.ts`.
- Use plural resource module names for API resources.

## Carrying Architecture Patterns

- MVC fits controller/service/provider structure.
- DDD fits bounded-context modules with internal domain/application folders.
- Clean/Hexagonal can live inside a module when complexity justifies it.
- Modular Monolith maps naturally to Nest modules with exported providers as public APIs.

## Common Antipatterns

- One giant `app.service.ts`.
- Exporting every provider from every module.
- Global `common` folder filled with business code.
- Creating Clean Architecture folders in every module before behavior exists.

## Minimal Feature

```text
src/orders/
  orders.module.ts
  orders.controller.ts
  place-order.service.ts
  dto/create-order.dto.ts
  order.entity.ts
  orders.repository.ts
  orders.service.spec.ts
```
