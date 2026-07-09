# Laravel

## Idiomatic Structure

```text
app/
  Http/Controllers/
  Models/
  Services/
  Actions/
  Policies/
routes/
database/
tests/
```

Laravel conventions cover routing, controllers, models, jobs, events, policies, and tests. Extend them with actions/services when workflows grow.

## Conventions

- Keep routes in `routes/web.php` and `routes/api.php`.
- Keep Eloquent models in `app/Models`.
- Keep migrations/factories/seeders in `database`.
- Use `tests/Feature` and `tests/Unit`.

## Naming

- `OrderController`, `Order`, `PlaceOrder`, `PlaceOrderTest`.
- Use Actions for explicit use cases when helpful.

## Carrying Architecture Patterns

- MVC is native.
- DDD can be introduced with domain modules or bounded context folders for complex domains.
- Clean Architecture should not hide Laravel's productive conventions for simple CRUD.
- Hexagonal is useful for external services and payment/email/search adapters.

## Common Antipatterns

- Replacing Eloquent with repository layers everywhere by default.
- Fat controllers.
- `Helpers.php` becoming a junk drawer.
- Overly generic service classes.

## Minimal Feature

```text
app/
  Http/Controllers/OrderController.php
  Models/Order.php
  Actions/PlaceOrder.php
  Services/OrderPricing.php
tests/
  Feature/PlaceOrderTest.php
```
