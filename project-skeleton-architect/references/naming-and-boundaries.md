# Naming and Boundaries

Use names to reveal ownership. A good project skeleton makes it clear where a change belongs before opening files.

## Naming Principles

- Name modules by business capability or domain concept when the code expresses product behavior.
- Name technical folders by framework role only when the framework expects it or the code is genuinely technical.
- Use one noun vocabulary for the same concept across routes, modules, tests, database tables, events, and jobs.
- Prefer concrete names such as `billing`, `checkout`, `identity`, `catalog`, `workflow-runs`, or `invoice-reconciliation`.
- Avoid vague names such as `misc`, `helpers`, `manager`, `processor`, `handler` without a domain qualifier.

## Boundary Rules

- A module owns its public API, internal implementation, tests, and local fixtures.
- Cross-module access goes through exported interfaces, application services, events, or framework-supported module boundaries.
- Internal files are not imported directly from other modules.
- Database ownership follows the module boundary when possible; shared tables require explicit ownership notes.
- Configuration belongs near the system concern it configures unless the framework requires central registration.

## Dependency Direction

- UI or transport code depends inward on application behavior.
- Application/use-case code depends on domain policies and ports.
- Domain code avoids framework, database, network, and queue dependencies.
- Infrastructure/adapters depend on ports or contracts defined inward.
- Shared kernel code has no dependency on feature modules.

## Strict Rules for Shared, Common, and Utils

Admit code into `shared`, `common`, or `utils` only when all are true:

- At least two real modules use it today.
- The abstraction is stable enough to name without implementation details.
- It has clear ownership.
- It has tests or is trivial.
- It does not depend on a feature module.

Prefer these alternatives:

- `shared-kernel` for stable domain primitives used across modules.
- `platform` or `infrastructure` for logging, config, telemetry, and process-level code.
- `test-support` for fixtures, builders, and test utilities.
- Feature-local helpers when reuse is speculative.

## File Naming

- Follow the dominant ecosystem convention first: kebab-case in many Node file names, snake_case in Python modules, PascalCase components in React/Vue/Angular where expected, lowercase packages in Go and Java.
- Use suffixes for roles only when they help scanning: `UserController`, `create-order.use-case`, `order.repository`, `InvoicePolicy`.
- Do not encode architecture layers into every file name if the folder already provides that context.

## Boundary Smells

- A module imports from another module's `internal`, `private`, or deep implementation folder.
- Most new code lands in `common`, `utils`, or `shared`.
- A feature requires editing many unrelated technical folders for one business change.
- Domain code imports HTTP, ORM, queue, UI, environment, or framework objects directly.
- Tests cannot be placed without debating ownership.
