# Target role: Software / AI Engineer, FLUX 2.0

This is "this role". When anyone in this folder says "this role", they mean the posting below.

## Posting (verbatim)

We are looking for a hands-on Software / AI Engineer to help build and evolve FLUX 2.0, with a focus on AI-assisted and agentic software engineering workflows.

The ideal candidate is a strong software engineer with practical experience building applications with LLMs and AI agents. This role requires someone comfortable experimenting with emerging technologies while applying solid software engineering, integration, security, and testing practices.

### Key Responsibilities

- Design and build Python applications and services supporting FLUX 2.0.
- Build agentic workflows that can gather engineering context, plan work, execute tasks, validate results, and interact with engineering tools.
- Develop integrations between AI agents and internal/external systems using APIs, MCP, and tool-based integrations.
- Integrate with engineering platforms such as source control, Jira, CI/CD systems, and internal developer tooling.
- Design appropriate human-in-the-loop interactions for approvals, clarification, and validation.
- Experiment with and evaluate LLMs, coding agents, orchestration frameworks, and agent tooling.
- Build testing, evaluation, logging, and observability into agentic workflows to understand their reliability and behaviour.
- Work with engineering and DevOps teams to integrate new capabilities into existing development and delivery workflows.
- Turn successful experiments into reusable, maintainable engineering capabilities.

## What the posting is really asking for

| Responsibility | Skill being tested | Where to prep |
|---|---|---|
| Python apps and services | Plain software engineering: APIs, packaging, async, typing, tests | [Solution principles](topics/03-solution-principles.md) |
| Agentic workflows (gather, plan, execute, validate) | The agent loop, tool calling, state, stopping conditions | [Solution principles](topics/03-solution-principles.md) |
| APIs, MCP, tool integrations | Tool schemas, auth, least privilege, MCP client/server model | [Landscape](topics/02-landscape.md), [Solution principles](topics/03-solution-principles.md) |
| Source control, Jira, CI/CD | Event triggers, webhooks, PR bots, pipeline gates | [Solution principles](topics/03-solution-principles.md) |
| Human-in-the-loop | Approval gates, clarification turns, confidence thresholds | [Solution principles](topics/03-solution-principles.md), [FLUX.2 diagram](diagrams/flux2-sdlc-pipeline.md) |
| Evaluate LLMs and frameworks | Model selection, cost/latency trade-offs, build vs buy | [Landscape](topics/02-landscape.md) |
| Testing, evals, logging, observability | Eval sets, LLM-as-judge, tracing, regression on prompts | [Solution principles](topics/03-solution-principles.md) |
| Work with DevOps | Deployment, secrets, rollout, cost control | [Landscape](topics/02-landscape.md) |
| Experiments to reusable capabilities | Productionising: versioning, interfaces, docs, ownership | [AI engineer mindset](topics/01-ai-engineer-mindset.md) |

## Note on the name

The posting says "FLUX 2.0". FLUX.2 is also the name of a public image-generation model family from Black Forest Labs. The example diagram in [diagrams/](diagrams/flux2-sdlc-pipeline.md) treats FLUX.2 as that image model inside a governed SDLC pipeline. Confirm in the interview which one the team means; it could be an internal platform name.
