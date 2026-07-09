# Vue

## Idiomatic Structure

```text
src/
  main.ts
  App.vue
  router/
  views/
  components/
  features/
  composables/
  stores/
tests/
```

Use Vue conventions for views, components, composables, and stores; add feature folders when workflows grow.

## Conventions

- Components use PascalCase.
- Composables use `useSomething`.
- Pinia stores often live in `stores/`, but feature-local stores are fine for large features.
- Vue Router views can stay in `views/` or route-owned feature folders.

## Naming

- `OrderList.vue`, `useOrders.ts`, `orders.store.ts`.
- Test files: `*.spec.ts`.

## Carrying Architecture Patterns

- Feature-oriented frontend architecture fits complex apps.
- Clean boundaries can separate view, composable, model, and API adapter.
- Avoid backend MVC vocabulary unless the framework/community uses it.

## Common Antipatterns

- All reusable and feature-specific components mixed together.
- Global composables with hidden feature behavior.
- Store modules as the only domain boundary.
- Shared folder without admission rules.

## Minimal Feature

```text
src/features/orders/
  components/OrderList.vue
  composables/useOrders.ts
  api/ordersApi.ts
  model/order.ts
  __tests__/OrderList.spec.ts
```
