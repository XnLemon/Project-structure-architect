# Django

## Idiomatic Structure

```text
project/
  settings.py
  urls.py
apps/
  orders/
    models.py
    views.py
    urls.py
    services.py
    tests.py
```

Django apps are the natural module boundary. Keep close to Django conventions unless complexity is proven.

## Conventions

- Use apps for business capabilities.
- Keep settings in project settings modules.
- Keep migrations inside each app.
- Use Django's test framework or pytest-django.

## Naming

- Apps use short domain names: `orders`, `billing`.
- Use snake_case modules and PascalCase model/forms/classes.

## Carrying Architecture Patterns

- MVC-like MTV is Django's default.
- DDD can use apps as bounded contexts.
- Clean Architecture should be adapted lightly through services/selectors/repositories only where needed.
- Hexagonal is useful for external services, not every model.

## Common Antipatterns

- Replacing Django apps with generic Clean Architecture layers.
- Fat views with business rules.
- One app named `core` containing most business logic.
- Cross-app imports into implementation details.

## Minimal Feature

```text
apps/orders/
  models.py
  views.py
  urls.py
  services.py
  selectors.py
  tests/test_place_order.py
```
