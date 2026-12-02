# Solution Principles

Buzzwords and what they mean, the practices that make agents work in production, and a reference architecture you can draw on a whiteboard.

## Buzzwords, decoded

### Core concepts

- **LLM:** a model that predicts the next token. Everything else is built on that.
- **Prompt / system prompt:** the instructions. The system prompt sets role, rules, and format for the whole session.
- **Context window:** everything the model can see in one call. It has no memory beyond this.
- **Context engineering:** deciding what goes into the context window: which files, which tickets, which history, in what order. Now considered more important than clever prompt wording.
- **Tokens:** the unit of input, output, and billing. See [Landscape](02-landscape.md#how-token-billing-works).
- **Temperature:** randomness. Lower is more repeatable. Even at 0, outputs are not guaranteed identical.
- **Hallucination:** confident output not grounded in fact. Mitigate with grounding, validation, and citations.
- **Structured output:** forcing the model to return JSON matching a schema. Makes outputs parseable and testable.

### Agents and tools

- **Tool use / function calling:** you describe functions (name, description, JSON schema). The model replies with "call this tool with these args". Your code runs it and sends back the result.
- **Agent:** an LLM in a loop that chooses tools until the task is done. In code: `while not done: response = model(context); if tool_call: run it, append result; else: done`.
- **Workflow vs agent:** a workflow is a fixed sequence of LLM calls you defined in code. An agent picks its own path. Use workflows when the steps are known; agents when they aren't. Many "agents" in production are mostly workflows with one agentic step.
- **Agentic workflow (this role's phrase):** gather context, plan, execute, validate, report. Each step can be a model call, a tool call, or a human.
- **Orchestrator / sub-agents:** one agent breaks a task down and delegates pieces to specialised agents with their own narrower context and tools.
- **Planner / executor:** separate the "decide what to do" call from the "do it" calls. Easier to review and approve a plan than a pile of actions.
- **Critic / evaluator / reflection:** a second model call checks the first one's output against criteria and sends feedback. Bound the retries.
- **ReAct:** Reason + Act. The model alternates thinking and tool calls. Most agent loops are a variant.
- **Memory:** short-term is the context window. Long-term is anything you store and retrieve later (notes files, vector store, DB).
- **Computer use / browser use:** the agent controls a screen or browser through screenshots and clicks.

### MCP

**Model Context Protocol** is an open standard for connecting agents to tools and data.

- **MCP server:** wraps a system (Jira, GitHub, a database, internal API) and exposes **tools** (actions), **resources** (readable data), and **prompts** (templates).
- **MCP client:** lives inside the agent host (Claude Code, an IDE, your own app) and connects to servers.
- **Transport:** stdio for local servers, streamable HTTP for remote ones. Remote servers typically use OAuth.
- **Why it matters:** write an integration once, use it from any MCP-capable agent. Before MCP, every framework had its own tool format.
- **Security angle:** an MCP server runs with whatever credentials you give it. Scope them. Treat tool output as untrusted text that could contain injected instructions.

For this role: "Develop integrations ... using APIs, MCP, and tool-based integrations" means building MCP servers for internal systems and wiring them into agents.

### Retrieval

- **RAG (Retrieval-Augmented Generation):** search for relevant documents, put them in the prompt, ask the model to answer from them.
- **Embeddings:** vectors representing meaning. Similar text gives nearby vectors.
- **Vector store:** database for nearest-neighbour search over embeddings.
- **Chunking:** splitting documents into pieces small enough to retrieve and fit.
- **Hybrid search:** keyword (BM25) plus vector search, then often a **reranker**. Usually beats either alone.
- **Agentic search:** instead of one retrieval step, give the agent grep/search tools and let it look around. Coding agents mostly work this way.

### Quality and safety

- **Evals:** test suites for LLM behaviour. A set of inputs with expected outcomes or grading criteria, run on every prompt or model change.
- **LLM-as-judge:** use a model to grade outputs against a rubric. Calibrate it against human labels first.
- **Golden dataset:** curated real examples with known-good answers.
- **Guardrails:** checks before and after the model: input filtering, PII scrubbing, output validation, policy checks.
- **Prompt injection:** untrusted content (a webpage, a ticket, a code comment) that tries to give the agent new instructions. The top security risk for agents with tools.
- **Human-in-the-loop (HITL):** a person approves, clarifies, or corrects at defined points.
- **Grounding:** tying outputs to sources the system can check.
- **Provenance:** recording what produced an output (model, version, prompt, inputs, seed). Needed for audit and debugging.

### Adaptation

- **Fine-tuning:** further training a model on your examples. Rarely the first answer; try prompting, examples, and retrieval first.
- **Few-shot:** putting examples in the prompt.
- **Distillation:** training a small model on a big model's outputs to cut cost.

## Best practices

### Design

1. **Start simple.** One model call with good context and a few tools. Add orchestration only when evals show you need it.
2. **Workflows where you can, agents where you must.** Deterministic code for known steps; let the model decide only where the path truly varies.
3. **Design tools for the model.** Clear names, clear descriptions, few parameters, helpful error messages, compact results. A tool's description is a prompt.
4. **Least privilege.** Read-only by default. Write access scoped to one repo or project. Separate credentials per agent.
5. **Bound everything.** Max turns, max tokens, max retries, timeouts, spend caps.
6. **Make actions reversible or gated.** Draft PRs, not merges. Comments, not transitions. Anything irreversible goes through a human.
7. **Structured outputs at boundaries.** Whenever code consumes model output, use a schema and validate it.

### Human-in-the-loop

Put humans where the cost of a mistake is high or the agent's confidence is low.

- **Approval:** before merging, deploying, sending, deleting, spending.
- **Clarification:** when the ticket is ambiguous, ask instead of guessing.
- **Validation:** human reviews output side by side with source.
- **Escalation:** automatic hand-off after N failed attempts.

Make approvals cheap: show the plan or diff, the reasoning, and one-click approve/reject with notes that feed back to the agent.

### Testing and evals

- Unit-test tools and parsing like any code.
- Build an eval set from real tasks early, even 20 examples. Grow it from production failures.
- Grade on outcomes (tests pass, ticket resolved) over string match.
- Run evals in CI on every prompt, tool, or model change. Track pass rate, cost, latency.
- Expect variance. Run each case several times and look at pass rate, not one result.

### Observability

- Trace every run: each model call (input, output, tokens, latency, model version) and each tool call (args, result, errors).
- Give every run an ID and link it to the triggering ticket, PR, or pipeline.
- Dashboards: success rate, human-override rate, cost per task, turns per task, top tool errors.
- Keep traces; they become your next eval cases.

### Security

- Treat all tool results and retrieved content as untrusted input.
- Never let model output reach a shell, SQL, or eval without validation or sandboxing.
- Run code-executing agents in sandboxes (containers, ephemeral VMs) with no production credentials.
- Scrub secrets and PII before sending to a model; log what was sent.
- Audit log of every action an agent took and who approved it.

### From experiment to capability

This role's last bullet. What turns a demo into something teams rely on:

- Versioned prompts and tool definitions in source control.
- An eval suite that gates changes.
- A clear interface (CLI, API, MCP server, CI step) other teams can call.
- Owners, docs, runbooks, and a cost budget.
- Feature flags and gradual rollout.

## Reference architecture: an agent in the SDLC

```mermaid
flowchart LR
    T["Trigger<br/>Jira ticket, PR, CI failure"] --> G["Input guardrail<br/>PII and secret scrub"]
    G --> C["Context gathering<br/>repo, ticket, docs, logs"]
    C --> P["Planner<br/>LLM produces plan"]
    P --> H1{"Human approves plan?"}
    H1 -- "Reject with notes" --> P
    H1 -- "Approve" --> E["Executor agent<br/>tools via MCP"]
    E --> V{"Validate<br/>tests, lint, critic"}
    V -- "Fail, retry up to N" --> E
    V -- "Pass" --> H2{"Human reviews PR?"}
    H2 -- "Changes requested" --> E
    H2 -- "Approve" --> O["Merge and deploy<br/>through normal CI/CD"]
    E -.-> L[("Traces, audit log,<br/>cost, evals")]
    V -.-> L
```

Walk it through as:

1. **Trigger:** an event from Jira, GitHub, or CI starts a run.
2. **Guardrail:** clean the input before any model sees it.
3. **Context:** pull exactly what's needed. This step decides quality more than the model does.
4. **Plan:** model writes a plan. Cheap for a human to review.
5. **Execute:** agent edits code, runs tests, calls tools through scoped MCP servers in a sandbox.
6. **Validate:** deterministic checks first (tests, lint, types), then an LLM critic. Bounded retries.
7. **Human review:** the PR is the approval surface. Engineers already know how to review PRs.
8. **Ship:** merge goes through the existing pipeline. The agent never deploys directly.
9. **Observe:** every step is traced; failures become eval cases.

A domain-specific version for image generation is in [diagrams/flux2-sdlc-pipeline.md](../diagrams/flux2-sdlc-pipeline.md).

A fuller version for internal SDLC tooling, with entry points, the layer under every step, and the eval loop, is in [diagrams/agent-workflow-architecture.md](../diagrams/agent-workflow-architecture.md).

## Practice questions

- Design an agent that picks up a Jira bug and opens a PR. Where are the humans?
- What's the difference between a workflow and an agent? When do you pick each?
- How do you test something non-deterministic?
- An agent with GitHub write access reads a malicious issue comment. What happens and how do you prevent it?
- What would you build first for observability on a new agent?
- What is MCP and why would we build MCP servers instead of direct API calls?
- How do you decide when an experiment is ready to become a shared capability?
