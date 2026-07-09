# Microservices

## Applicable

- Independent deployability is a real business or operational need.
- Teams own services end to end, including data, deployment, observability, and incidents.
- Different scaling, compliance, reliability, or release cadence requirements exist.

## Not Applicable

- Early-stage products with unstable domains.
- Teams without strong CI/CD, monitoring, tracing, and incident practice.
- Systems that would share one database or require lockstep releases.

## Recommended Directory Tree

```text
services/
  billing-service/
    src/
    tests/
    deploy/
  identity-service/
    src/
    tests/
    deploy/
packages/
  contracts/
  test-support/
infra/
docs/
```

Keep shared code small. Prefer shared contracts and generated clients over shared business logic.

## Dependency Direction

- Services own data and internal domain model.
- Inter-service communication goes through APIs, events, or queues.
- Shared packages must not contain service-specific business policy.
- Infrastructure config should make ownership and deployment explicit.

## Naming Conventions

- Name services by business capability, not database table: `billing-service`, `identity-service`.
- Name APIs/events with version and ownership: `billing.v1.InvoiceIssued`.
- Name shared contracts by protocol or domain event, not implementation.

## Test Layout

```text
services/billing-service/tests/
  unit/
  integration/
  contract/
  e2e/
```

Add consumer-driven contract tests and smoke tests for deployed environments.

## Small Feature Example

```text
services/billing-service/
  src/
    invoices/
      issue-invoice.*
      invoice.*
    adapters/
      http/
      persistence/
  tests/
    contract/
    integration/
```

## Common Antipatterns

- Distributed monolith with synchronous chains and shared database.
- Shared library containing core business logic for many services.
- Service split by technical layer instead of business capability.
- No local development or observability plan.

## Upgrade Guidance

- Upgrade from modular monolith when independent deployment and ownership are proven.
- Do not upgrade while boundaries are still changing weekly.
