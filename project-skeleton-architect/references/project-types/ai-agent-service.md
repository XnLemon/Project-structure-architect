# AI Agent Service Projects

## Common Goals

- Orchestrate model calls, tools, memory/state, retrieval, evaluation, safety checks, and observability.
- Keep provider-specific code isolated from domain workflow decisions.

## Recommended Skeleton

```text
src/
  agents/
  workflows/
  tools/
  memory/
  retrieval/
  evals/
  platform/
tests/
  unit/
  integration/
  evals/
```

Use Hexagonal boundaries when model providers, vector stores, tools, and external APIs are volatile.

For real repository examples and query targets, load `references/examples/ai-agent-projects.md` after this file.

## Stack Differences

- Python services commonly use FastAPI, Celery/RQ, LangGraph/LangChain, pytest, and `src/`.
- Node services commonly use Express/NestJS, queues, TypeScript, and feature modules.
- Fullstack AI products may use Next.js routes for thin orchestration but should isolate workflow logic.

## Testing Strategy

- Unit test deterministic planners, parsers, policies, and tool schemas.
- Integration test provider adapters with controlled fixtures.
- Eval test agent behavior with scenario datasets.
- E2E test complete workflows sparingly.

## Configuration Organization

- Keep provider credentials and model routing in platform/config.
- Keep prompt templates close to the workflow or agent that owns them.
- Version eval datasets and expected behavior.

## Common Antipatterns

- Provider SDK calls scattered through business workflows.
- Prompts stored globally with no owner.
- No eval structure.
- Tool schemas and tool implementations drifting apart.

## Real Example Routing

Use `references/examples/ai-agent-projects.md` when the user asks for AI agent examples, agent runtime layout, graph/state/checkpoint design, multi-agent systems, IDE agents, RAG platforms, sandboxed execution, memory/workflow organization, or AI application platform skeletons.
