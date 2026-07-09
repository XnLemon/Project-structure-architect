# Next.js

## Idiomatic Structure

```text
app/
  (routes)/
src/
  features/
  entities/
  shared/
  server/
tests/
```

Next.js routing, rendering, and data-fetching conventions are the top-level constraint.

## Conventions

- Use `app/` route segments, layouts, loading states, and server/client component boundaries.
- Keep route-local UI near the route.
- Move reusable feature behavior into `src/features`.
- Keep server-only code clearly marked and isolated.

## Naming

- Route files use framework names: `page.tsx`, `layout.tsx`, `route.ts`.
- Components use PascalCase.
- Feature utilities can use kebab-case or camelCase consistently.

## Carrying Architecture Patterns

- Do not force backend MVC onto route segments.
- Feature-sliced frontend organization works well for complex UI.
- Clean/Hexagonal ideas apply to server-side workflows and external adapters, not every component.
- Modular Monolith can map to route groups and feature packages in larger apps.

## Common Antipatterns

- Treating API routes as full controllers with backend-style layers everywhere.
- Mixing server-only modules into client components.
- Global `components` containing all feature UI.
- `shared` growing without ownership rules.

## Minimal Feature

```text
app/orders/page.tsx
src/features/orders/
  components/OrderList.tsx
  actions/placeOrder.ts
  api/getOrders.ts
  model/order.ts
  __tests__/placeOrder.test.ts
```
