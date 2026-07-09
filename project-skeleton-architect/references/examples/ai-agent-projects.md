# AI and Agent Real-World Project Examples

Use these repositories as query targets and comparative examples for agent services, AI application platforms, multi-agent runtimes, RAG systems, IDE agents, workflow engines, and sandboxed execution. Do not copy any one structure wholesale. First identify whether the user's project is an agent runtime, product application, RAG platform, workflow service, SDK/framework, IDE extension, or operations platform.

## How to Use These Examples

1. Load `references/project-types/ai-agent-service.md` first to anchor the project type.
2. Load the relevant framework reference when the stack is known, such as FastAPI, Next.js, React, Go, or NestJS.
3. Pick one or two repositories from the table that match the user's target shape.
4. Inspect their current tree, package boundaries, runtime abstractions, evaluation layout, and integration adapters before citing them.
5. Explain what is reusable and what should not be copied.
6. Keep provider-specific code isolated from workflow, state, tool, memory, retrieval, and policy logic.

## Example Catalog

| Project | What to Study | Link |
| --- | --- | --- |
| OpenHands | Agent runtime, sandboxed execution, workspace isolation, tool execution boundaries, event loop, and how product UI connects to autonomous coding agents. | <https://github.com/All-Hands-AI/OpenHands> |
| LangGraph | Graph-based agent workflows, state management, checkpointing, persistence, human-in-the-loop control, and durable execution concepts. | <https://github.com/langchain-ai/langgraph> |
| Mastra | Agent, workflow, memory, tool, and integration organization in a TypeScript agent framework. | <https://github.com/mastra-ai/mastra> |
| CrewAI | Multi-agent role/task orchestration, crews, flows, tools, memory, and Python package organization for collaborative agents. | <https://github.com/crewAIInc/crewAI> |
| AutoGen | Multi-agent runtime, conversation orchestration, agent abstractions, extensions, and cross-language ecosystem structure. | <https://github.com/microsoft/autogen> |
| Continue | IDE agent architecture, context providers, editor integration, model routing, tools, configuration, and extension packaging. | <https://github.com/continuedev/continue> |
| Dify | AI application platform layout, app/workflow/runtime separation, model provider integrations, dataset/RAG components, API/UI split, and deployment structure. | <https://github.com/langgenius/dify> |
| FastGPT | RAG platform organization, knowledge base workflows, application orchestration, API/UI split, and plugin/tool concepts. | <https://github.com/labring/FastGPT> |
| Ragflow | Document parsing plus RAG architecture, ingestion pipelines, retrieval services, model integrations, and platform/service boundaries. | <https://github.com/infiniflow/ragflow> |
| Open WebUI | AI platform directory design, provider integrations, web UI/backend separation, model/tool/plugin concepts, and self-hosted deployment layout. | <https://github.com/open-webui/open-webui> |

## Selection Guidance

- For agent runtime and sandbox design, compare OpenHands with the project's security, filesystem, and process isolation needs.
- For graph/state/checkpoint workflows, inspect LangGraph before inventing custom workflow persistence.
- For TypeScript agent/workflow services, compare Mastra with the chosen framework and package manager conventions.
- For Python multi-agent orchestration, compare CrewAI and AutoGen, then keep the user's own domain boundaries explicit.
- For IDE agents, inspect Continue for context gathering, editor integration, configuration, and model/tool routing.
- For AI application platforms, compare Dify and Open WebUI to understand app/runtime/provider/UI separation.
- For RAG-heavy products, inspect FastGPT and Ragflow for ingestion, parsing, retrieval, indexing, and evaluation boundaries.

## Skeleton Concepts to Look For

- Agent runtime: execution loop, event stream, scheduler, tool calls, cancellation, retries, and sandbox/process management.
- Workflow graph: nodes, edges, state schema, checkpoint store, resumability, and human approval points.
- Tools: schema definitions, runtime implementation, permissions, error handling, and test fixtures.
- Memory and retrieval: short-term state, long-term memory, vector stores, document ingestion, chunking, reranking, and citations.
- Provider adapters: model provider routing, credentials, rate limits, fallback policy, and cost/latency tracking.
- Evaluation: scenario datasets, golden traces, regression checks, safety checks, and offline/online eval split.
- UI/API split: admin console, chat/runtime UI, workflow builder, backend API, websocket/event transport, and deployment ownership.

## What Not to Copy Blindly

- Do not copy a platform-scale layout for a small single-agent MVP.
- Do not scatter provider SDK calls through workflows just because an example does.
- Do not introduce graph/checkpoint infrastructure when a linear workflow is enough.
- Do not add multi-agent abstractions before roles, handoffs, and failure modes are clear.
- Do not store prompts globally without ownership, versioning, and tests/evals.
- Do not treat RAG ingestion, retrieval, generation, and evaluation as one undifferentiated service.
- Do not copy monorepo package splits unless the project has matching deployment or ownership needs.

## Query Checklist

When inspecting a real repo, look for:

- Whether it is a framework, platform, product app, IDE extension, RAG service, or runtime.
- Where agent definitions, workflow graphs, tool schemas, and tool implementations live.
- How state, checkpoints, memory, and retrieval are persisted.
- How model providers are isolated and configured.
- How sandboxing, permissions, and external side effects are controlled.
- Where evaluations, fixtures, traces, and regression scenarios are stored.
- How frontend, backend, workers, queues, and deployment config are separated.
- Which structure is essential to the domain and which exists because the repository is a broad platform.
