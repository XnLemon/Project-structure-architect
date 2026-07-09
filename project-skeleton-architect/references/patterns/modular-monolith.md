# Modular Monolith

## Applicable

- Medium to large business systems that should remain one deployable.
- Teams needing strong boundaries, ownership, and internal contracts.
- Domains likely to become separately deployable later but not yet proven.

## Not Applicable

- Tiny apps with only a few resources.
- Systems that already require independent scaling/deployment per service.
- Codebases without enforcement for module imports and data ownership.

## Recommended Directory Tree

```text
src/
  modules/
    identity/
      public-api.*
      internal/
      tests/
    billing/
      public-api.*
      internal/
      tests/
  platform/
  shared-kernel/
tests/
  integration/
```

Adapt to framework modules: Nest modules, Spring packages, Django apps, Rails engines, Go internal packages, or .NET projects.

## Dependency Direction

- Modules expose public APIs or events.
- Other modules import only public API, never internals.
- Platform provides technical capabilities and depends on no business module.
- Shared kernel remains small, stable, and domain-neutral or explicitly cross-domain.

## Naming Conventions

- Module names are business capabilities: `identity`, `billing`, `catalog`, `fulfillment`.
- Public API names expose behavior: `BillingFacade`, `billing.events`, `CreateInvoiceCommand`.
- Internal folders use domain/application/infrastructure only if the module needs them.

## Test Layout

```text
src/modules/billing/tests/
tests/integration/module-contracts/
tests/e2e/
```

Use module contract tests to prevent boundary erosion.

## Small Feature Example

```text
src/modules/billing/
  public-api.*
  internal/
    invoices/
      issue-invoice.*
      invoice.*
      invoice-repository.*
  tests/
    issue-invoice.test.*
```

## Common Antipatterns

- Modules that import each other's internals.
- Shared database tables with no owner.
- A `shared` module larger than the business modules.
- Splitting into microservices before module contracts are stable.

## Upgrade Guidance

- Upgrade from feature folders when ownership and import rules need enforcement.
- Upgrade individual modules to services only when deployment, data ownership, and operations justify it.
