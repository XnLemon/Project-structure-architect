# FastAPI

## Idiomatic Structure

```text
app/
  main.py
  api/
  core/
  features/
  db/
tests/
```

FastAPI favors routers, Pydantic schemas, dependency functions, and explicit app composition.

## Conventions

- Keep `main.py` small.
- Group routers by feature or API area.
- Keep Pydantic request/response schemas near the owning feature.
- Use `pytest` and `TestClient` or async clients.

## Naming

- Python modules use snake_case.
- Use `router.py`, `schemas.py`, `service.py` only inside a feature when small; split by use case when larger.

## Carrying Architecture Patterns

- MVC maps to routers/services/models but should stay lightweight.
- Clean/Hexagonal maps to feature packages with `domain`, `use_cases`, `ports`, and `adapters` when justified.
- DDD should use bounded-context packages rather than global entity folders.

## Common Antipatterns

- All routes in `main.py`.
- One global `schemas.py` for the whole app.
- SQLAlchemy models leaking into every response and use case.
- Java-style package layering.

## Minimal Feature

```text
app/features/orders/
  router.py
  schemas.py
  place_order.py
  repository.py
tests/features/orders/
  test_place_order.py
```
