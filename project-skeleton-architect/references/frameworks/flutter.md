# Flutter

## Idiomatic Structure

```text
lib/
  main.dart
  app/
  features/
  shared/
test/
integration_test/
```

Flutter projects should be organized around screens/features, state, widgets, and platform integrations.

## Conventions

- Dart files use snake_case.
- Classes/widgets use PascalCase.
- Keep feature-specific widgets inside the feature.
- Use `test/` for unit/widget tests and `integration_test/` for device flows.

## Naming

- `order_list_page.dart`, `order_card.dart`, `orders_repository.dart`.
- State files follow the chosen state library convention.

## Carrying Architecture Patterns

- Feature-first is usually the best baseline.
- Clean Architecture can fit complex apps with `data`, `domain`, and `presentation` inside each feature.
- Hexagonal ideas help isolate APIs, storage, and platform channels.
- Avoid backend MVC vocabulary.

## Common Antipatterns

- Global `widgets` folder containing all feature UI.
- Clean Architecture layers for every trivial screen.
- Business logic inside widget build methods.
- Shared folder with unstable feature code.

## Minimal Feature

```text
lib/features/orders/
  presentation/order_list_page.dart
  presentation/widgets/order_card.dart
  application/orders_controller.dart
  domain/order.dart
  data/orders_repository.dart
test/features/orders/
  orders_controller_test.dart
```
