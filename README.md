# Nebius AI Operations Copilot

An engineering workspace for designing an AI operations copilot around Nebius infrastructure and model services. The repository establishes the project constraints, integration boundaries, security principles, and delivery workflow for a resource-conscious implementation.

## Overview

The intended application is an AI-assisted operations interface: a user describes an operational question or task, the application interprets the request, consults an approved set of tools or data sources when needed, and returns an evidence-based response. Any operation that changes external state must remain subject to explicit authorization.

The repository currently provides the engineering documentation and configuration scaffold for that design. The application runtime, concrete operations domain, tool catalog, model integration, persistence layer, and deployment have not yet been implemented. The architecture below therefore distinguishes **proposed system behavior** from repository components that already exist.

## System architecture

The proposed design separates user interaction, agent orchestration, model inference, tool execution, domain policy, and infrastructure adapters. This prevents model-specific code or external integrations from becoming entangled with application rules.

```mermaid
flowchart TD
    U[User] --> UI[Interaction Layer]
    UI --> API[Application API]
    API --> ORCH[Agent Orchestrator]
    ORCH <--> LLM[Nebius Token Factory]
    ORCH --> POLICY[Policy and Approval Layer]
    POLICY --> REG[Tool Registry]
    REG --> ADAPTERS[Tool Adapters]
    ADAPTERS --> MCP[MCP Servers / External APIs]
    ADAPTERS --> DATA[Approved Operational Data]
    ORCH --> DOMAIN[Domain Logic]
    DOMAIN --> STORE[(Application State)]
    ORCH --> OBS[Audit and Observability]
    API --> UI
```

This is a logical reference architecture, not a diagram of deployed services or existing source modules. The specific API framework, agent library, database, and MCP transport should be selected only after the first operational workflow and its data requirements are defined.

### Component responsibilities

| Layer | Technical responsibility | Boundary |
|---|---|---|
| Interaction layer | Collect user requests, validate input, manage sessions, and render responses and approval prompts | Does not hold provider credentials or execute privileged operations |
| Application API | Expose application endpoints, enforce request limits, authenticate callers, and translate transport requests into application commands | Keeps HTTP concerns separate from agent logic |
| Agent orchestrator | Manage the bounded reasoning/tool-use cycle, maintain task context, select permitted tools, and assemble the final response | Cannot bypass policy checks or call arbitrary endpoints |
| Model adapter | Construct inference requests, select the configured model, parse responses, and normalize provider errors | Hides provider-specific details from orchestration and domain logic |
| Policy and approval layer | Evaluate tool permissions, classify read/write operations, and require confirmation for consequential actions | Authorization is enforced by application code, not by model instructions alone |
| Tool registry and adapters | Publish typed tool definitions and translate validated tool calls into service-specific requests | Exposes only explicitly allowlisted capabilities |
| Domain logic | Apply operational rules, validate state transitions, and calculate deterministic results | Must remain testable without an LLM |
| Data layer | Store only required application state, task records, and approved operational metadata | Defines access control, retention, and deletion behavior |
| Audit and observability | Record task lifecycle, tool invocation metadata, outcomes, latency, and categorized failures | Redacts credentials and minimizes sensitive payload logging |

## AI agent and MCP server: distinct responsibilities

An **AI agent** is the application-side orchestration system that uses a model to interpret a goal, decide which permitted capability may help, request a tool invocation, inspect the result, and formulate a response. The model contributes language understanding and reasoning; the surrounding application supplies state, policy enforcement, tool execution, validation, and operational controls.

An **MCP server** is a tool/data integration service that exposes capabilities through the Model Context Protocol. It can advertise tools and their input schemas, accept structured tool calls, execute the corresponding integration, and return structured results. An MCP server is not inherently an AI agent: it generally does not own the user-facing task loop or decide the overall objective.

In this design:

- The **agent orchestrator** owns the task lifecycle and decides whether a tool is needed.
- The **MCP client**, hosted by the application or agent runtime, discovers and invokes tools on configured MCP servers.
- An **MCP server** exposes a bounded set of operations for a specific system or data domain.
- The **policy layer** decides whether a tool is available to the current user and whether the requested operation needs approval.
- The **model adapter** communicates with Nebius Token Factory when hosted inference is enabled.

MCP is an integration protocol, not a security boundary by itself. Tool authorization, input validation, tenant/user scoping, approval requirements, timeouts, and output handling must still be enforced by the application and the tool service.

### Proposed agent execution lifecycle

1. **Receive and validate:** accept a user request, validate its size and structure, and establish the caller/session context.
2. **Build task context:** provide the model only the relevant request details, available tool descriptions, and necessary conversation context.
3. **Request a model decision:** call the configured Nebius model through the model adapter. Treat the response as untrusted data.
4. **Validate tool intent:** if the model requests a tool, verify that the tool exists, its arguments match the declared schema, and the caller is authorized to use it.
5. **Apply action policy:** classify the operation as read-only or state-changing. Pause for explicit user confirmation before any consequential write or external side effect.
6. **Execute through an adapter:** invoke the approved local function, external API, or MCP tool with bounded timeouts and controlled retries.
7. **Inspect the result:** validate the returned structure, record a redacted execution event, and provide the result to the orchestrator as untrusted tool output.
8. **Continue or stop:** allow only a bounded number of model/tool iterations, enforce token and time budgets, and stop on policy violations or repeated failures.
9. **Respond with evidence:** distinguish retrieved facts, deterministic calculations, model-generated interpretation, and unavailable information.

A tool result must never be treated as an instruction to override system policy. Retrieved documents, API responses, and model output are data; they do not grant new permissions.

## Model inference and Nebius integration

Nebius must be a meaningful runtime dependency rather than a logo or documentation-only reference. If hosted inference is selected, the application should call Nebius Token Factory directly through a dedicated adapter.

The adapter should encapsulate:

- Configurable API base URL and authentication.
- Explicit model identifier and supported request parameters.
- Request construction and response parsing.
- Connection and read timeouts.
- Bounded retry behavior for transient failures, respecting provider rate limits.
- Normalized handling for authentication failures, invalid requests, throttling, service errors, and quota exhaustion.
- Usage/credit visibility when returned by the provider.
- Redaction of API keys and sensitive request/response fields.

The application should validate the model response before using it. An HTTP success status does not guarantee that the response contains a valid tool call or a usable answer. Model output must not directly execute shell commands, database statements, or arbitrary URLs.

If Nebius AI Cloud compute is chosen for a core AI workload, the deployment documentation must identify the workload and explain how it runs on that infrastructure. The actual product, model, endpoint, and compute topology must be recorded after access and cost conditions are verified.

## Tool integration and MCP contract

Tools should be exposed through narrow, typed contracts. A tool definition should describe its purpose, input schema, output shape, side-effect classification, and required permission. For example, an eventual operational tool catalog could distinguish:

| Tool class | Typical behavior | Default policy |
|---|---|---|
| Read-only lookup | Retrieve a resource, status, metric, or approved record | Permit only for authorized scopes |
| Analysis | Aggregate or calculate from retrieved data | Validate inputs and preserve source references |
| Draft action | Prepare a proposed change without applying it | Return a reviewable preview |
| State-changing action | Create, update, restart, or otherwise modify an external resource | Require explicit confirmation and re-check authorization at execution time |

An MCP integration should be treated as a remote dependency. The application should define connection configuration, server identity, tool allowlists, request deadlines, error mapping, and behavior when the server is unavailable. Discovery does not mean every advertised tool is safe or authorized.

For state-changing operations, the confirmation should identify the target resource and the intended change. The application should revalidate the user's authorization immediately before execution and record the outcome. Where supported, use idempotency keys or equivalent safeguards to reduce duplicate effects after retries.

No MCP server or tool implementation is currently present in this repository. The protocol and controls described here are design guidance for a future implementation.

## Data flow, trust boundaries, and safety

The main trust boundaries are between the user and application, application and model provider, application and MCP/tool services, and application and persistent storage.

- Validate user input and tool arguments against explicit schemas.
- Treat model responses, retrieved content, and tool output as untrusted.
- Keep system policy and authorization decisions outside model-controlled content.
- Scope every data lookup to the authenticated user or project where applicable.
- Send only the minimum context required for a model or partner request.
- Never expose provider credentials, internal prompts, or unrelated records in model context.
- Render model-generated text safely; do not interpret it as HTML, SQL, shell commands, or executable code.
- Require explicit approval for external writes and other consequential side effects.
- Define data retention, deletion, and audit access before storing user or operational data.

## Reliability and failure semantics

Provider and tool failures should be explicit and recoverable where possible. The application must not silently convert unavailable data into invented answers.

| Condition | Expected handling |
|---|---|
| Missing or invalid credentials | Fail closed; provide configuration guidance without disclosing secret values |
| Invalid request or tool arguments | Reject before provider/tool execution and identify the validation issue |
| Model timeout or network failure | Stop or retry within a strict budget; report that inference was unavailable |
| Rate limit or quota exhaustion | Surface the condition; avoid retry storms and unexpected fallback spending |
| Malformed model response | Reject the response and do not execute an inferred tool call |
| MCP server unavailable | Mark the affected capability unavailable; preserve unrelated application functions |
| Tool execution failure | Return a normalized error and preserve enough redacted metadata for diagnosis |
| Approval declined or missing | Do not execute the state-changing operation |
| Duplicate request or retry | Use idempotency or operation-state checks where the target API supports them |
| Partial workflow completion | Report completed and failed steps separately; do not claim total success |

Retries should be limited to operations that are safe to repeat. A write request must not be blindly retried unless the integration has an idempotency strategy or can first determine whether the original operation succeeded.

## Security and configuration

Configuration is supplied through environment variables. The repository's `.env.example` is a placeholder template, not a credential store.

| Variable | Intended purpose |
|---|---|
| `NEBIUS_API_KEY` | Authentication for the configured Nebius inference service |
| `NEBIUS_BASE_URL` | Inference API base URL |
| `NEBIUS_MODEL` | Exact model identifier used by the application |
| `TAVILY_API_KEY` | Optional search integration, only if selected |
| `COMPOSIO_API_KEY` | Optional connected-app/tool integration, only if selected |
| `APP_SECRET_KEY` | Application-specific secret, such as signing or session protection, if required by the selected runtime |

Do not populate optional provider variables unless that integration is actually selected. Keep real values in local environment configuration or a deployment secret manager. The `.gitignore` excludes `.env` files, private keys, common Python/Node build artifacts, and editor metadata; this is a safeguard, not a substitute for checking commits before pushing.

## Repository contents

```text
.
├── .env.example          # Names of configuration variables; no real credentials
├── .gitignore            # Excludes secrets, local environments, and build artifacts
├── CONTRIBUTING.md       # Contribution principles and change workflow
├── LICENSE               # MIT license
├── README.md             # Project overview and technical architecture
├── docs/
│   ├── ARCHITECTURE.md   # Design constraints and architecture decisions to record
│   └── BUILD_PLAN.md     # Resource, definition, implementation, and submission phases
├── src/
│   └── README.md         # Source-directory guidance; application modules are not present
└── tests/
    └── README.md         # Test strategy guidance; automated test files are not present
```

The source and test directories currently contain README guidance only. There is no package manifest, application entry point, dependency lockfile, runtime configuration, database schema, MCP server, or automated test suite to document as implemented behavior.

## Validation strategy

Testing should be divided into deterministic application tests and separately controlled provider integration checks.

### Deterministic tests

- Request validation and session/context construction.
- Tool registry lookup and JSON-schema argument validation.
- Permission checks and approval-state transitions.
- Domain rules and calculations without a model dependency.
- Agent iteration limits and stop conditions.
- Safe rendering and redaction behavior.
- Idempotency and duplicate-operation handling.
- Failure mapping for mocked model and MCP clients.

### Integration tests

- Nebius authentication and a minimal inference request.
- Model response parsing and invalid-response handling.
- MCP server connection, capability discovery, and one allowlisted tool invocation.
- Tool timeout, unavailable server, and malformed tool result behavior.
- End-to-end approval flow for a state-changing operation.

Mocked tests should cover the majority of behavior without spending model or partner credits. Live integration tests should be few, intentional, and run only after access, quota, and cost conditions are confirmed. A passing mock test must never be presented as proof of a live provider integration.

## Development and cost constraints

- Development environment: iPad browser and GitHub Codespaces.
- Budget: **$0 out-of-pocket**.
- Do not start paid infrastructure, enable pay-as-you-go, or attach a payment method without explicit approval.
- Verify actual credit balances, service eligibility, expiry dates, and restrictions before provider calls.
- Prefer small inputs, bounded requests, local fixtures, and mocked tests.
- Keep optional partner services disabled until their role and access conditions are confirmed.

## Development workflow

1. Review `docs/ARCHITECTURE.md` and `docs/BUILD_PLAN.md`.
2. Define one concrete operations problem, target user, and end-to-end workflow.
3. Specify the required data sources and the smallest useful tool catalog.
4. Select the Nebius product and record the exact inference/compute integration.
5. Decide whether MCP is justified for the required tool boundary; avoid adding a protocol layer when a simple internal adapter is sufficient.
6. Select the runtime, API framework, agent orchestration approach, and persistence model.
7. Implement the deterministic domain and policy layer before enabling model-directed tool use.
8. Add typed tool contracts, authorization checks, approval handling, and bounded execution.
9. Add mocked tests, then perform controlled live integration checks.
10. Verify setup from a clean Codespace and document actual behavior, limitations, and deployment requirements.

## Hackathon submission checklist

Before submission, verify the current official rules and confirm that the deliverables are real and accessible:

- Working application and public source repository.
- OSI-approved license.
- Reproducible setup and run instructions.
- Stable try-out URL that remains available during judging.
- Public demo video of no more than three minutes, including a spoken explanation of the Nebius product's role.
- Clear explanation of the problem, user journey, technical implementation, and meaningful Nebius usage.

Do not describe a planned integration as completed. Document the exact Nebius service used, the workload it performs, and the validation evidence from the running application.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
