# Clean Architecture

## Applicable

- Systems where business policy must outlive frameworks, databases, or transports.
- Products with many use cases and meaningful application orchestration.
- Teams that need strong test isolation around core rules.

## Not Applicable

- Prototypes or small CRUD apps.
- Strong-convention frameworks where extra layers fight the framework.
- Projects where the team has not named domain/use-case concepts yet.

## Recommended Directory Tree

```text
src/
  domain/
  application/
  interface-adapters/
  infrastructure/
  main/
tests/
  domain/
  application/
  integration/
```

In feature-first ecosystems, place these layers inside each feature instead of creating giant global layers.

## Dependency Direction

- `domain` depends on nothing application-specific.
- `application` depends on domain and defines ports.
- `interface-adapters` translate HTTP/UI/CLI/database formats.
- `infrastructure` implements ports for databases, queues, APIs, and file systems.
- Composition root wires implementations to ports.

## Naming Conventions

- Use cases: `CreateInvoice`, `create-invoice.use-case`, `create_invoice`.
- Ports: `InvoiceRepository`, `PaymentGateway`, `Clock`.
- Adapters: `PostgresInvoiceRepository`, `StripePaymentGateway`.
- Keep names tied to behavior, not pattern jargon.

## Test Layout

```text
tests/
  domain/
  application/
  adapters/
  e2e/
```

Application tests should use in-memory or fake ports. Adapter tests should verify real integration contracts.

## Small Feature Example

```text
src/
  domain/invoices/
    invoice.*
    invoice-status.*
  application/invoices/
    issue-invoice.*
    invoice-repository.port.*
  infrastructure/persistence/
    postgres-invoice-repository.*
  interface-adapters/http/
    invoice-controller.*
```

## Common Antipatterns

- Empty `entities`, `usecases`, and `adapters` folders for every trivial resource.
- Framework code leaking into entities and use cases.
- Global layers so broad that business capability ownership disappears.
- Repositories for every table when the use case only needs one ORM call.

## Upgrade Guidance

- Upgrade when use cases require stable tests independent of framework or database.
- Do not upgrade just to make CRUD look enterprise-grade.
