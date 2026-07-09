# MVC

## Applicable

- CRUD-heavy web apps and APIs with straightforward request/response flows.
- Frameworks with first-class controller, model, view, route, or template conventions.
- Small teams that benefit from familiar framework structure.

## Not Applicable

- Complex domain rules that need rich domain models and use-case orchestration.
- Integration-heavy systems where adapters must be isolated from core policy.
- Large apps where one technical layer folder becomes a dumping ground.

## Recommended Directory Tree

```text
app/
  controllers/
  models/
  views/
  services/
  policies/
  jobs/
config/
tests/
```

Adapt names to the framework. Rails, Django, Laravel, ASP.NET MVC, and Spring MVC each have stronger local conventions than this generic tree.

## Dependency Direction

- Controllers coordinate HTTP input and call services or models.
- Views/templates depend on presentation data, not persistence details.
- Models own persistence and simple business invariants.
- Services hold use-case logic that is too large for controllers/models.

## Naming Conventions

- Name controllers by resource or workflow: `OrdersController`, `CheckoutController`.
- Name services by use case: `PlaceOrderService`, `RefundPaymentService`.
- Avoid `BaseController` and `ApplicationService` growth without specific responsibility.

## Test Layout

```text
tests/
  controllers/
  models/
  services/
  system/
```

Use framework-native names such as `spec/requests`, `tests/Feature`, or `src/test/java` when appropriate.

## Small Feature Example

```text
app/
  controllers/orders_controller.*
  models/order.*
  services/place_order.*
  views/orders/
tests/
  controllers/orders_controller_test.*
  models/order_test.*
  services/place_order_test.*
```

## Common Antipatterns

- Fat controllers with business rules and persistence details.
- Models that become all-purpose god objects.
- One `services` folder with unclear naming and no use-case boundaries.
- Forcing MVC into frontend frameworks where routing/component conventions already define structure.

## Upgrade Guidance

- Upgrade toward feature modules when changes cut across many MVC folders.
- Upgrade toward DDD/Clean Architecture when domain policy becomes hard to test without HTTP/database.
- Do not upgrade when CRUD remains simple and framework conventions keep the code easy to navigate.
