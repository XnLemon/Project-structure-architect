# Backend API Projects

## Common Goals

- Serve HTTP/gRPC/GraphQL APIs, enforce business rules, integrate persistence and external services, and expose stable contracts.

## Recommended Skeleton

```text
src/
  modules/ or features/
  platform/ or infrastructure/
  main.* or server.*
tests/
  unit/
  integration/
  contract/
```

Use the framework's routing, dependency injection, and configuration conventions first.

## Stack Differences

- Spring Boot favors package-by-feature or package-by-layer under one root package.
- NestJS favors modules with controllers/providers.
- FastAPI favors routers, dependencies, schemas, and service modules.
- Rails/Django/Laravel have strong app conventions that should not be overruled casually.

## Testing Strategy

- Unit test domain/use-case behavior.
- Integration test database, transactions, and adapters.
- Contract test public APIs.
- E2E/smoke test deployed API wiring.

## Configuration Organization

- Keep environment config and dependency wiring in framework-native locations.
- Keep module-local configuration only when it belongs to a module.
- Keep migrations in the framework/database convention.

## Common Antipatterns

- Controllers containing business rules.
- Global services with vague names.
- Repositories leaking ORM entities through all layers.
- Creating microservice folders before service boundaries exist.
