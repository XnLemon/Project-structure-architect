---
name: project-skeleton-architect
description: This skill should be used to create projects from scratch, design project skeletons, choose MVC, DDD, Clean Architecture, Hexagonal, Modular Monolith, Microservices, or TDD project shapes, unify package/domain naming and module boundaries, and keep project structure aligned with language and framework ecosystem conventions. Trigger scenarios include new project setup, directory planning, project skeleton refactoring, module boundary design, layering rules, and giving coding agents a project skeleton reference.
---

# Project Skeleton Architect

Design project skeletons as architecture decisions, not template copying. Prefer clear module boundaries, idiomatic language/framework layout, and the smallest structure that can support the project goal.

## Use When

- Create a new project or repository structure from zero.
- Refactor an existing project skeleton, package layout, or module boundary.
- Select between MVC, feature-based layout, DDD, Clean Architecture, Hexagonal, Modular Monolith, Microservices, or TDD-first structure.
- Define package/domain naming rules, dependency direction, test layout, and configuration ownership.
- Give a coding agent enough structural guidance to implement the first feature without inventing directories.

## Workflow

1. Identify context.
   - For existing projects, inspect the current directory tree, config files, package manager, framework traces, source layout, and test structure before proposing changes.
   - For new projects, identify or ask for the missing essentials: project type, language, framework, package manager, test framework, complexity, business complexity, delivery target, and expected team size.
   - Default to conservative assumptions only when the request is low risk; state the assumptions in the output.

2. Recognize language and framework conventions first.
   - Treat architecture patterns as organizing ideas and framework conventions as ecosystem contracts.
   - Map the selected architecture into the natural directory structure of the detected stack.
   - When a generic architecture pattern conflicts with framework convention, prefer the framework convention and explain the tradeoff.

3. Select the lightest viable architecture style.
   - Use MVC, feature-based layout, or framework defaults for simple CRUD and small projects.
   - Use DDD or Clean Architecture only when domain rules, use cases, and policy boundaries justify the extra structure.
   - Use Hexagonal when external dependencies, adapters, integrations, or test isolation dominate the risk.
   - Use Modular Monolith for medium/large business systems that need strong boundaries without independent deployment.
   - Use Microservices only when independent deployment, team autonomy, and operational maturity are real constraints; warn against premature distribution.
   - Use TDD-first project shape when tests drive the design and the skeleton must make red-green-refactor cheap.
   - Use feature-sliced or domain-oriented frontend structure for complex frontend interaction rather than backend-style MVC.

4. Produce an architecture decision.
   - State the chosen architecture and why it fits.
   - State why the obvious alternatives were not chosen.
   - Define module boundaries, dependency direction, allowed imports, test layers, naming rules, and areas not to abstract yet.
   - Name upgrade triggers and non-upgrade triggers.

5. Produce a project skeleton.
   - Include a directory tree, directory responsibilities, key file naming conventions, module/feature splitting rules, test structure, configuration ownership, and one minimal feature/module example.
   - Define strict admission rules for `shared`, `common`, and `utils`; avoid turning them into junk drawers.
   - Keep empty directories to a minimum. Create placeholders only when they clarify immediate implementation.

6. Run the quality gate before final output.
   - Check for over-architecture in small projects.
   - Check dependency direction and circular dependency risk.
   - Check for vague `common`, `utils`, or `shared` buckets.
   - Check whether technical layers overpower business/domain boundaries.
   - Check whether framework conventions were overridden by generic architecture.
   - Check whether tests mirror code ownership.
   - Check naming consistency.
   - Check whether the next coding agent can implement the first feature directly.

## Reference Routing

Load only the references needed for the detected context.

- Always load `references/architecture-selection.md` and `references/naming-and-boundaries.md`.
- For architecture style details, load one or more files from `references/patterns/`.
- For product shape, load the matching file from `references/project-types/`.
- For stack-specific skeletons, load the matching file from `references/frameworks/`.
- For real-world repository examples, load matching files from `references/examples/` only after the framework/project-type references are loaded.
- If the project uses a framework not covered here, use the nearest ecosystem reference and explicitly mark the adaptation.
- Treat real-world examples as comparative evidence and query targets, not as templates to copy wholesale.
- Do not load every reference file by default.

## Output Format

Use this structure unless the user requests a different format:

1. Context Assumptions
2. Architecture Decision
3. Directory Skeleton
4. Directory Responsibilities
5. Module and Naming Rules
6. Dependency Rules
7. Test Layout
8. Minimal Feature Example
9. Do Not Abstract Yet
10. Upgrade Triggers
11. Quality Gate

## Quality Bar

- Prefer business capability or domain concept organization over purely technical slicing.
- Keep small projects simple; add DDD, Clean Architecture, Hexagonal, or Microservices only when they buy clarity.
- Avoid making Spring Boot look like Node, Next.js look like backend MVC, Go look like Java layers, or Rails/Django/Laravel look like over-abstracted Clean Architecture.
- Avoid DDD directory theater: no large empty domain trees just to display vocabulary.
- Preserve framework defaults where they help onboarding, tooling, routing, migrations, tests, or deployment.
- Make the skeleton readable, testable, and evolvable before making it impressive.
