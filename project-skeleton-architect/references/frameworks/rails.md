# Rails

## Idiomatic Structure

```text
app/
  controllers/
  models/
  views/
  jobs/
  mailers/
  services/
config/
db/
test/ or spec/
```

Rails conventions are a feature. Extend them carefully instead of hiding them under generic architecture layers.

## Conventions

- Keep routes in `config/routes.rb`.
- Keep migrations in `db/migrate`.
- Use Active Record models for persistence and simple domain rules.
- Use service objects only for workflows that do not belong in models/controllers.

## Naming

- `OrdersController`, `Order`, `PlaceOrder`.
- Follow Rails pluralization and autoloading conventions.

## Carrying Architecture Patterns

- MVC is native.
- DDD can be introduced through bounded context modules or engines when domains mature.
- Clean Architecture should be selective; avoid fighting Active Record for ordinary CRUD.
- Hexagonal fits external adapters such as payment gateways and notification providers.

## Common Antipatterns

- Java-style repositories for every Active Record model.
- Service object dumping ground.
- Moving Rails conventions into `src/` without need.
- Over-abstracting before domain behavior exists.

## Minimal Feature

```text
app/
  controllers/orders_controller.rb
  models/order.rb
  services/place_order.rb
spec/
  requests/orders_spec.rb
  models/order_spec.rb
  services/place_order_spec.rb
```
