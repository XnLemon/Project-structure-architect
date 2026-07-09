# React

## Idiomatic Structure

```text
src/
  app/
  routes/ or pages/
  features/
  components/
  shared/
  test/
```

React has no single official skeleton; choose a structure that keeps user workflows and reusable UI clear.

## Conventions

- Components use PascalCase.
- Hooks use `useSomething`.
- Colocate feature-specific components, hooks, state, and tests.
- Keep truly reusable design-system components separate from feature components.

## Naming

- `OrderList.tsx`, `useOrderSearch.ts`, `placeOrder.ts`.
- Test files: `*.test.tsx` or `*.spec.tsx`.

## Carrying Architecture Patterns

- Feature-sliced/domain-oriented structure usually fits better than backend MVC.
- Clean boundaries can separate UI, state, API client, and domain helpers.
- Hexagonal can isolate API/storage adapters for complex client apps.

## Common Antipatterns

- Giant global `components` and `hooks` folders.
- Backend-style controllers/services/repositories everywhere.
- State split by library instead of feature ownership.
- Importing feature internals from unrelated features.

## Minimal Feature

```text
src/features/orders/
  components/OrderList.tsx
  hooks/useOrders.ts
  api/ordersApi.ts
  model/order.ts
  __tests__/OrderList.test.tsx
```
