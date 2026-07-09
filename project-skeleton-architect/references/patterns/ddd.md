# Domain-Driven Design

## Applicable

- Business domains with language, rules, policies, workflows, and edge cases that matter.
- Products where bounded contexts differ in vocabulary or ownership.
- Teams that need explicit aggregates, domain services, events, and invariants.

## Not Applicable

- Simple CRUD around database tables.
- Projects without access to domain language or subject matter feedback.
- Small apps where DDD folders would stay empty.

## Recommended Directory Tree

```text
src/
  contexts/
    billing/
      domain/
      application/
      infrastructure/
      interfaces/
    identity/
      domain/
      application/
      infrastructure/
      interfaces/
tests/
  contexts/
```

Use framework-native module systems where available.

## Dependency Direction

- Bounded contexts communicate through published interfaces, events, or anti-corruption layers.
- Domain model owns invariants and business language.
- Application layer orchestrates transactions and calls repositories/ports.
- Infrastructure maps persistence and external services.

## Naming Conventions

- Contexts use domain names: `billing`, `fulfillment`, `identity`.
- Aggregates use business nouns: `Invoice`, `Subscription`, `Shipment`.
- Domain events use past tense: `InvoiceIssued`, `SubscriptionCancelled`.
- Commands/use cases use imperative names: `IssueInvoice`, `CancelSubscription`.

## Test Layout

```text
tests/
  contexts/billing/domain/
  contexts/billing/application/
  contexts/billing/integration/
```

Domain tests should read like business examples.

## Small Feature Example

```text
src/contexts/billing/
  domain/
    invoice.*
    invoice-line.*
    events/invoice-issued.*
  application/
    issue-invoice.*
    ports/invoice-repository.*
  infrastructure/
    persistence/invoice-mapper.*
  interfaces/
    http/invoice-routes.*
```

## Common Antipatterns

- Creating aggregates for every table.
- Using DDD labels without domain behavior.
- Cross-context imports into internal domain objects.
- One huge `domain` folder with no bounded contexts.

## Upgrade Guidance

- Upgrade when domain language and invariants are creating real implementation pressure.
- Do not upgrade when the app is mostly admin CRUD over records.
