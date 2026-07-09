# .NET

## Idiomatic Structure

```text
src/
  App.Api/
  App.Application/
  App.Domain/
  App.Infrastructure/
tests/
  App.UnitTests/
  App.IntegrationTests/
```

.NET solutions often use projects as architectural boundaries. Keep project count proportional to complexity.

## Conventions

- Use solution files and project references to enforce dependency direction.
- ASP.NET Core APIs keep controllers/minimal APIs in the API project.
- Configuration uses `appsettings*.json` and options binding.
- Tests commonly use xUnit/NUnit/MSTest.

## Naming

- PascalCase projects, namespaces, and classes.
- Use `CreateOrderCommand`, `OrderService`, `IOrderRepository` according to local style.

## Carrying Architecture Patterns

- MVC is natural in ASP.NET Core.
- Clean Architecture maps well to separate Domain/Application/Infrastructure/API projects for medium+ apps.
- Hexagonal maps through interfaces in Application and implementations in Infrastructure.
- Modular Monolith can use modules as folders or projects with restricted references.

## Common Antipatterns

- Four projects for a tiny CRUD app.
- Infrastructure referenced by Domain/Application.
- Generic repositories over EF Core without need.
- Shared project with feature business logic.

## Minimal Feature

```text
src/App.Application/Orders/CreateOrder.cs
src/App.Domain/Orders/Order.cs
src/App.Infrastructure/Orders/EfOrderRepository.cs
src/App.Api/Orders/OrdersController.cs
tests/App.UnitTests/Orders/CreateOrderTests.cs
```
