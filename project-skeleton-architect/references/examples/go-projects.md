# Go Real-World Project Examples

Use these repositories as query targets and comparative examples. Do not copy any one structure wholesale. First identify the project type, framework, team size, deployment model, and business complexity, then borrow only the parts that fit.

## How to Use These Examples

1. Load `references/frameworks/go.md` first to anchor Go ecosystem conventions.
2. Pick one or two repositories from the table that match the user's project type.
3. Inspect their current tree, package names, tests, and dependency direction before citing them.
4. Explain what is reusable and what should not be copied.
5. Prefer Go idioms over Java-style architecture layering.

## Example Catalog

| Category | Project | What to Study | Link |
| --- | --- | --- | --- |
| Go directory convention | `golang-standards/project-layout` | Common Go application folders such as `cmd`, `internal`, `pkg`, `api`, `configs`, and `deployments`; useful as vocabulary, not an official standard. | <https://github.com/golang-standards/project-layout> |
| Go official examples | Go official `example` repo | Official code style, package organization, small runnable examples, and how Go examples stay minimal. | <https://github.com/golang/example> |
| Go best practices | `uber-go/guide` | Naming, code style, package design, interface placement, concurrency, errors, and maintainable Go conventions. | <https://github.com/uber-go/guide> |
| Go DDD | `ThreeDotsLabs/wild-workouts-go-ddd-example` | DDD, CQRS, domain/application/infrastructure separation, module boundaries, and avoiding over-abstracted Go. | <https://github.com/ThreeDotsLabs/wild-workouts-go-ddd-example> |
| Go service skeleton | `ardanlabs/service` | Production-oriented Go service layout, app startup, handlers, storage, business packages, observability, and deployment concerns. | <https://github.com/ardanlabs/service> |
| Go web/microservice framework | `zeromicro/go-zero` | Microservice-oriented framework organization, generated structure, API/RPC conventions, and engineering tooling. | <https://github.com/zeromicro/go-zero> |
| Go web/microservice framework | `go-kratos/kratos` | Bilibili-origin microservice framework layout, transport separation, service structure, config, and examples. | <https://github.com/go-kratos/kratos> |
| Go web framework | `cloudwego/hertz` | ByteDance Go HTTP framework organization, routing/middleware examples, framework packages, and service examples. | <https://github.com/cloudwego/hertz> |

## Selection Guidance

- For a plain Go application, compare `golang-standards/project-layout`, Go official examples, and `uber-go/guide`.
- For a production backend service, compare `ardanlabs/service` with the project's actual deployment and observability needs.
- For domain-heavy Go services, inspect `wild-workouts-go-ddd-example` and keep DDD lightweight.
- For microservice frameworks, inspect `go-zero`, `kratos`, or `hertz` only when the user has chosen that ecosystem or needs its conventions.
- For libraries, prefer Go official examples and `uber-go/guide`; avoid application-heavy `cmd/internal/deploy` structures unless the library also ships tools.

## What Not to Copy Blindly

- Do not call `golang-standards/project-layout` an official Go standard.
- Do not create every listed directory before the project needs it.
- Do not put private app code in `pkg` just because examples include `pkg`.
- Do not introduce DDD/CQRS from `wild-workouts` for simple CRUD.
- Do not adopt microservice framework structure unless the project actually uses that framework.
- Do not split packages by `controllers`, `services`, and `repositories` as a Java-style default.

## Query Checklist

When inspecting a real repo, look for:

- Top-level layout: `cmd`, `internal`, `pkg`, `api`, `configs`, `deploy`, `examples`.
- Package names and whether they are business-oriented or technical.
- Where interfaces are declared and implemented.
- How tests are placed and named.
- Where HTTP handlers, use cases, persistence, and configuration live.
- Whether the repository is an app, framework, template, example, or library.
- Which choices are framework-specific and should not be generalized.
