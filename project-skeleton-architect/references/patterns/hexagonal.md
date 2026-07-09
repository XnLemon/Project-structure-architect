# Hexagonal Architecture

## Applicable

- Systems where external dependencies are volatile or expensive to test.
- Services with multiple inbound adapters: HTTP, CLI, queue consumers, schedulers.
- Codebases that need clear ports for databases, APIs, file systems, model providers, or devices.

## Not Applicable

- Simple apps with one database and one HTTP interface.
- Frameworks where port/adaptor ceremony overwhelms the business logic.
- Teams not ready to maintain contracts and adapter tests.

## Recommended Directory Tree

```text
src/
  core/
    domain/
    ports/
    use-cases/
  adapters/
    inbound/
    outbound/
  composition/
tests/
  core/
  adapters/
  contract/
```

Feature-local hexagons are often better than one global hexagon in large systems.

## Dependency Direction

- Core defines ports and policies.
- Inbound adapters call use cases.
- Outbound adapters implement ports.
- Composition root injects concrete adapters.
- Core never imports adapter code.

## Naming Conventions

- Ports describe need: `PaymentPort`, `DocumentStore`, `EmbeddingProvider`.
- Adapters describe implementation: `StripePaymentAdapter`, `S3DocumentStore`, `OpenAIEmbeddingProvider`.
- Inbound adapters name transport: `HttpOrderController`, `QueueOrderConsumer`, `CliImportCommand`.

## Test Layout

```text
tests/
  core/use-cases/
  adapters/outbound/
  adapters/inbound/
  contract/
```

Core tests use fake ports. Adapter tests verify protocol mapping and external contracts.

## Small Feature Example

```text
src/billing/
  core/
    use-cases/charge-invoice.*
    ports/payment-gateway.*
    domain/invoice.*
  adapters/
    inbound/http/billing-routes.*
    outbound/stripe/stripe-payment-gateway.*
```

## Common Antipatterns

- Ports that mirror CRUD repositories without use-case need.
- Adapter types leaking into the core.
- One port per SDK method.
- Mock-heavy tests that only test implementation details.

## Upgrade Guidance

- Upgrade when side-effect isolation is the main source of complexity.
- Do not upgrade when a direct framework service remains clearer and testable.
