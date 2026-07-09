# Fullstack Projects

## Common Goals

- Combine UI, server behavior, data access, authentication, deployment, and tests in one cohesive product skeleton.

## Recommended Skeleton

```text
apps/
  web/
  api/
packages/
  contracts/
  ui/
  config/
tests/
```

For integrated frameworks such as Next.js, Rails, Django, or Laravel, prefer the framework's single-app shape unless separate apps are operationally useful.

## Stack Differences

- Next.js may keep server actions/API routes with route segments.
- Rails/Django/Laravel include frontend and backend conventions in one app.
- Monorepos can separate `apps` and `packages`, but shared packages need strict ownership.

## Testing Strategy

- Unit test domain and UI logic.
- Integration test API/data workflows.
- E2E test critical user paths across frontend and backend.
- Contract test shared API schemas when frontend/backend are separate.

## Configuration Organization

- Root config owns workspace tooling.
- App config stays in each app.
- Shared config packages contain only cross-app tooling or schemas.

## Common Antipatterns

- Premature monorepo packages for unstable code.
- Duplicated domain types without a contract strategy.
- UI importing backend internals.
- One `shared` package containing everything.
