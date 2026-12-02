# Agentic SDLC Workflow: How One Request Runs

This diagram shows one agent workflow for internal SDLC tooling, from the request to shipped code. It is drawn for a software developer who is new to AI engineering. Each part has a "≈" line that names the normal software idea it is closest to.

![Agentic SDLC workflow](agent-workflow-architecture.svg)

The diagram is a plain SVG file. To change it, edit [agent-workflow-architecture.svg](agent-workflow-architecture.svg) directly.

## How to read it

- **Entry points:** a CLI, an IDE, the admin app, the agent monitor, webhooks, and other agents all call one API. A request has the same shape whether a person or an agent sends it. MCP, the CLI, and webhooks are thin adapters over that API.
- **Colors** show who does the work: gray is deterministic code, violet is an LLM call, amber is a human, red is a guardrail, and teal is the platform.
- **The top row** is one run, in order. Read it left to right.
- **The loops under the row** are the ways a run goes back a step. Each loop has a maximum count. After that, a person takes over.
- **The teal band** runs under every step. It is not a stage.
- **The bottom row** is how the system improves between runs.

## The eight steps

1. **Input guardrails.** Remove PII and secrets, check that the request is safe and in scope, and mark text from tickets or users as untrusted data, not instructions.
2. **Gather context.** Load the repo files, ticket, docs, and CI logs the task needs, and nothing more. This step affects output quality more than the choice of model does.
3. **Plan.** The model writes its steps as structured JSON. If the request is unclear, it asks a question instead of guessing.
4. **Approve plan.** A person approves, edits, or rejects the plan with notes. The run pauses and waits, which is why durable state matters.
5. **Execute.** The agent loop calls tools through MCP servers that have narrow permissions, inside a sandbox. Tool results are also untrusted, because a ticket or a code comment can contain injected instructions.
6. **Validate.** Tests, lint, and type checks run first. An LLM judge is optional and runs after them. A failure goes back to Execute, up to N times.
7. **Review result.** The output is a normal artifact: a draft PR, a Jira comment, or a CI annotation. A person merges it.
8. **Ship.** The existing CI/CD pipeline deploys it. The agent never deploys. The run ID is on the ticket, so anyone can trace a change back to its run.

## Talking points

- **Workflow where you can, agent where you must.** Only Plan and Execute let the model choose the path. Every other step is fixed code or a person.
- **Untrusted text is handled at every boundary, not only at the input.** Most prompt injection arrives in the middle of a run, through tool results.
- **Humans approve and agents propose.** The approval points use tools engineers already know: a plan review and a PR review.
- **Every loop has a limit.** Retries, turns, tokens, time, and spend all have caps. When a run reaches a cap, it goes to a person.
- **Durable state allows human approval.** A run that waits hours for an approval must survive restarts, so every step is saved as an event.
- **Production traces become evals.** Failures become test cases, and the eval suite blocks any change to a prompt, tool, or model that makes results worse. A/B tests compare two versions on real traffic.

See also: [React app pipeline](react-app-pipeline.md) and [CI/CD pipeline](cicd-pipeline.md), which use the same layout for familiar pipelines. [Solution principles](../topics/03-solution-principles.md), [this role](../role.md)
