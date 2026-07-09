# Go

## Idiomatic Structure

```text
cmd/
  app/
internal/
  orders/
  platform/
pkg/
```

Go favors small packages, explicit dependencies, and simple names. Do not force Java-style layered packages.

For real repository examples and query targets, load `references/examples/go-projects.md` after this file.

## Conventions

- Use `cmd/<binary>` for executables.
- Use `internal/` for private application packages.
- Use `pkg/` only for public reusable packages.
- Keep package names short, lowercase, and meaningful.
- Tests sit beside code as `*_test.go`.

## Naming

- Package names: `orders`, `billing`, `postgres`.
- Files can be `handler.go`, `service.go`, `repository.go` inside a package, but avoid generic package names.

## Carrying Architecture Patterns

- MVC is uncommon as a literal Go shape; handlers/services can stay package-local.
- Clean/Hexagonal maps well through interfaces owned by consumers.
- DDD should be lightweight and package-based.
- Modular Monolith maps to `internal/<capability>`.

## Common Antipatterns

- `controllers`, `services`, `repositories` as top-level Java-like packages.
- Huge `pkg` with private app code.
- Interfaces declared by implementers instead of consumers.
- Utility packages with vague names.
- Copying `golang-standards/project-layout` mechanically without checking whether the project is an application, service, library, or framework.

## Minimal Feature

```text
internal/orders/
  handler.go
  place_order.go
  order.go
  repository.go
  place_order_test.go
internal/platform/postgres/
  orders.go
```

## Real Example Routing

Use `references/examples/go-projects.md` when the user asks for Go examples, wants to compare real repositories, or needs evidence for `cmd`, `internal`, `pkg`, DDD, service skeletons, or Go microservice layouts.
