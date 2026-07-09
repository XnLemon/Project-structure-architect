# Architecture Selection

Use architecture selection to reduce future confusion, not to decorate the project with pattern names.

## Inputs to Collect

- Project type: frontend, backend API, fullstack, CLI, library, data service, AI agent service, enterprise app.
- Stack: language, framework, package manager, runtime, database, queue, UI layer, test framework.
- Complexity: toy, small, medium, large, enterprise.
- Business complexity: CRUD, rich domain rules, integration-heavy, data-heavy, real-time, collaboration, AI workflow, compliance.
- Delivery target: prototype, MVP, long-lived product, team collaboration, platform extension.
- Operational target: single deployable, multi-app monorepo, distributed services, serverless, mobile app store, packaged library.

## Selection Heuristics

| Situation | Prefer | Avoid |
| --- | --- | --- |
| Toy/prototype CRUD | Framework default, simple MVC, feature folders | DDD, Clean Architecture, Microservices |
| Small product with a few flows | Feature-based structure plus framework conventions | Empty domain/application/infrastructure trees |
| Complex domain policy | DDD or Clean Architecture adapted to the framework | Anemic service folders with unclear boundaries |
| Many external systems | Hexagonal/Ports and Adapters | Letting SDKs leak through core code |
| Medium/large business app, one deployable | Modular Monolith | Splitting services before boundaries stabilize |
| Independent teams and deployments | Microservices | Distributed monolith with shared database |
| Test-first delivery | TDD-first project shape | Tests as an afterthought in one global folder |
| Complex frontend state and workflows | Feature-sliced or domain-oriented frontend | Backend-style controllers/services/repositories everywhere |

## Decision Sequence

1. Identify the framework default shape.
2. Identify the natural unit of business capability.
3. Decide whether feature/domain organization or technical layering should dominate.
4. Select one primary architecture style and at most one supporting style.
5. Define dependency direction in one paragraph.
6. Place tests beside or parallel to owned code according to ecosystem convention.
7. Name explicit upgrade triggers.

## Tradeoff Rules

- Prefer framework convention when it affects routing, migrations, dependency injection, bundling, code generation, or deployment.
- Prefer business boundaries when the framework allows multiple organization styles.
- Prefer fewer directories until there are at least two real examples of a concept.
- Prefer explicit names over generic buckets.
- Prefer local duplication over premature shared abstraction when use cases are still moving.

## Upgrade Triggers

- Upgrade from simple feature/MVC to DDD when business rules become hard to locate or test.
- Upgrade to Clean Architecture when use cases need stable policies independent of UI/database/framework.
- Upgrade to Hexagonal when external integrations or side effects dominate test cost.
- Upgrade to Modular Monolith when feature folders need explicit ownership, contracts, and dependency rules.
- Upgrade to Microservices only after module boundaries, data ownership, deployment needs, and observability maturity are proven.

## Non-Upgrade Triggers

- Do not upgrade because a pattern sounds professional.
- Do not upgrade because one folder is getting large; first split by capability.
- Do not upgrade because a framework tutorial uses a pattern from another ecosystem.
- Do not upgrade before naming domain concepts clearly.
- Do not upgrade before the team can test and deploy the current shape reliably.
