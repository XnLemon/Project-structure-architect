# Spring Boot

## Idiomatic Structure

```text
src/main/java/com/example/app/
  AppApplication.java
  feature/
    FeatureController.java
    FeatureService.java
    FeatureRepository.java
    Feature.java
src/main/resources/
src/test/java/com/example/app/
```

Package-by-feature is often easier to evolve than global controller/service/repository folders.

## Conventions

- Use Java package names that match organization and application.
- Keep `@SpringBootApplication` near the root package.
- Keep configuration in `src/main/resources/application*.yml` and typed `@ConfigurationProperties` classes.
- Use `src/test/java` and Spring test slices where useful.

## Naming

- `OrderController`, `OrderService`, `OrderRepository`, `OrderEntity`.
- Use `Command`, `Query`, or `UseCase` names only when use-case boundaries are meaningful.

## Carrying Architecture Patterns

- MVC maps naturally to controllers/services/repositories.
- DDD maps best as package-by-context with domain classes inside each context.
- Clean Architecture can be represented inside feature/context packages, not necessarily global layers.
- Hexagonal uses ports in application/domain packages and adapters in infrastructure packages.

## Common Antipatterns

- Designing Spring packages like Node folders.
- One global `service` package with every use case.
- Entity classes as domain model when invariants need richer behavior.
- Overriding Spring conventions with excessive generic architecture folders.

## Minimal Feature

```text
orders/
  OrderController.java
  PlaceOrderService.java
  OrderRepository.java
  OrderEntity.java
  OrderDto.java
```
