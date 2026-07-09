# TDD Project Shape

## Applicable

- Workflows where tests drive interface design and implementation order.
- Libraries, domain logic, APIs, and services with clear behavior examples.
- Teams using red-green-refactor as a delivery habit.

## Not Applicable

- Throwaway prototypes where tests would slow learning.
- UI experiments where behavior is not yet understood.
- Projects without agreed test tooling.

## Recommended Directory Tree

```text
src/
  features/
tests/
  unit/
  integration/
  e2e/
  support/
```

Alternatively colocate tests beside source when that is idiomatic for the stack.

## Dependency Direction

- Tests depend on public behavior, not private implementation.
- Test support depends on stable factories/builders, not production internals.
- Production code does not import test helpers.

## Naming Conventions

- Name tests by behavior: `places_order_when_payment_is_authorized`.
- Name fixtures/builders by domain concept: `OrderBuilder`, `invoice_factory`.
- Keep one assertion theme per test even when multiple values are checked.

## Test Layout

```text
tests/
  unit/
  integration/
  contract/
  e2e/
  support/
    builders/
    fixtures/
```

Use the smallest test type that proves behavior.

## Small Feature Example

```text
src/orders/
  place-order.*
  order.*
tests/orders/
  place-order.test.*
  support/order-builder.*
```

## Common Antipatterns

- Tests named after methods instead of behavior.
- Global fixtures that couple unrelated features.
- Excessive mocks for pure domain behavior.
- E2E tests carrying all confidence because unit boundaries are unclear.

## Upgrade Guidance

- Add contract/integration structure when collaborators become meaningful.
- Do not create every test layer before the project has behavior needing it.
