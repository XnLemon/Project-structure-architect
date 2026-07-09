# Frontend Projects

## Common Goals

- Deliver user workflows, stateful interaction, routing, forms, data loading, and visual systems.
- Keep feature ownership clear across components, hooks/composables, state, API clients, and tests.

## Recommended Skeleton

```text
src/
  app/
  pages/ or routes/
  features/
  entities/ or domain/
  shared/
  test/
```

For small apps, prefer framework default plus `features/`. For complex apps, use feature-sliced or domain-oriented organization.

## Stack Differences

- React/Vite often uses `src/features`, `src/components`, and colocated tests.
- Next.js uses `app/` or `pages/` routing as the top-level constraint.
- Vue uses `components`, `composables`, `views`, and optionally feature folders.
- Angular uses modules/standalone components/services with strict framework conventions.

## Testing Strategy

- Unit test pure state and domain helpers.
- Component test feature components.
- Integration test route-level behavior.
- E2E test critical user journeys.

## Configuration Organization

- Keep build/tooling config at repository root.
- Keep route and rendering conventions where the framework expects them.
- Keep API client configuration centralized but feature usage local.

## Common Antipatterns

- Backend MVC naming such as controllers/services/repositories for every UI feature.
- One global `components` folder for all feature-specific UI.
- `shared` becoming a dumping ground.
- Splitting state by library technology rather than user workflow.
