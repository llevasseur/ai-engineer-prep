# The Landscape

How models are delivered, where they run, and how you pay for them. Specific model names and prices change monthly; this file sticks to the shapes that stay stable. Check current pricing before quoting numbers (last reviewed 2026-12-02).

## Three ways to get a model

### 1. Frontier model APIs (first-party)

The model lab hosts the model; you send HTTPS requests. Examples: Anthropic (Claude), OpenAI (GPT), Google (Gemini).

- **How it works:** POST a list of messages (plus tool definitions, system prompt, settings) to an endpoint. Get back text, tool calls, or a stream of tokens. The API is stateless: you resend the conversation each call. Your app owns memory.
- **Strengths:** best models, no infrastructure, new features first (tool use, prompt caching, batch, computer use, MCP connectors).
- **Weaknesses:** data leaves your network, rate limits, vendor lock-in, per-token cost scales with usage.

### 2. Cloud platform model services

A hyperscaler resells or hosts models inside your existing cloud account. Examples: AWS Bedrock, Google Vertex AI, Azure AI Foundry / Azure OpenAI.

- **How it works:** same idea as the first-party API, but billed through your cloud account, behind your IAM, in a region you pick, often reachable over private networking.
- **Why enterprises pick it:** procurement is already done, data residency, existing compliance (SOC 2, HIPAA, etc.), one bill, IAM roles instead of API keys, VPC endpoints.
- **Trade-off:** new model features sometimes arrive later than on the first-party API.

Interview point: in an enterprise, "which model" is often decided by "which cloud are we already on and what has legal approved".

Two names changed in 2026: Azure AI Foundry is now Microsoft Foundry, and Vertex AI is now Gemini Enterprise Agent Platform. The [cloud agent landscape](../diagrams/cloud-agent-landscape.md) diagram maps each step of the agent workflow to its service on each cloud.

### 3. Self-hosted / on-prem / local models

You run open-weight models yourself. Examples of model families: Llama, Mistral, Qwen, DeepSeek, Gemma. Examples of runtimes: Ollama and LM Studio (laptop), llama.cpp, vLLM and TGI (servers), NVIDIA NIM.

- **How it works:** download weights, load them on a GPU (or Apple Silicon), expose an OpenAI-compatible HTTP endpoint. Your code barely changes.
- **Why:** data never leaves your network, no per-token bill, works offline/air-gapped, full control over version (no silent model updates), can fine-tune.
- **Costs you pay instead:** GPUs (buy or rent), ops time, scaling, patching, and usually a quality gap versus frontier models on hard reasoning and agentic tasks.
- **Quantisation:** shrinking weights (e.g. 16-bit to 4-bit) so bigger models fit on smaller hardware, at some quality cost.
- **Current models and the on-prem stack:** see the [open-weight models on-prem](../diagrams/open-weight-onprem.md) diagram (checked 2026-12-02).

### Choosing

| Question | Points to |
|---|---|
| Need the strongest reasoning / coding agent? | Frontier API |
| Already all-in on one cloud, strict compliance? | Cloud platform service |
| Data cannot leave the building, or air-gapped? | Self-hosted |
| Very high volume, simple task (classification, extraction)? | Small hosted model or self-hosted |
| Prototyping? | Frontier API, then optimise later |

A common real answer is hybrid: a gateway routes easy, high-volume work to a small or local model and hard work to a frontier model.

## Usage-based pricing vs the subscriptions devs know

Developers are used to flat subscriptions: GitHub Copilot, ChatGPT Plus, Claude Pro/Max, Cursor. One monthly fee, use it as much as the fair-use limits allow. The vendor eats the variance.

Building on an API flips that. You pay per token, and the variance is yours.

### How token billing works

- **Token:** a chunk of text, roughly 3 to 4 characters of English. Code and non-English text use more tokens per word.
- **Input tokens:** everything you send: system prompt, tool definitions, conversation history, retrieved documents, images.
- **Output tokens:** what the model generates. Usually 3 to 5 times the price of input.
- **Context window:** maximum tokens per request (input plus output). Bigger windows let you send more, which also costs more.

### Why agents get expensive

An agent loop resends the whole conversation each turn. Turn 10 pays for turns 1 to 9 again. Tool results (file contents, logs, API responses) pile up. A single coding-agent task can be hundreds of thousands of input tokens.

### Levers to control cost

- **Prompt caching:** reuse a stable prefix (system prompt, tool defs, big documents) at a large discount on repeat calls. The single biggest lever for agents.
- **Batch APIs:** submit non-urgent jobs for async processing at roughly half price.
- **Model routing:** small, cheap model for easy steps; big model only where needed.
- **Context hygiene:** trim or summarise old turns, return compact tool results, don't dump whole files.
- **Budgets and limits:** max turns, max tokens per run, per-user quotas, alerts.

### Subscription vs API, side by side

| | Subscription (Copilot, Pro plans) | API / usage-based |
|---|---|---|
| Who it's for | Individual humans using a product | Software calling a model |
| Cost shape | Flat, predictable | Variable, scales with traffic and design |
| Limits | Fair-use caps, rate windows | Rate limits by tier; spend caps you set |
| Control | Vendor's UI, vendor's prompts | Your prompts, tools, models, data flow |
| Data terms | Consumer or business terms | API/enterprise terms, usually no training on your data |

Interview point: for an internal agent platform like this role's, you need a cost model. Estimate tokens per task times tasks per day, then show which levers bring it down.

## Other moving parts worth naming

- **AI gateway / proxy:** one internal endpoint in front of all providers. Handles keys, routing, fallback, logging, spend tracking. Examples: LiteLLM, Portkey, cloud-native gateways.
- **Embedding models and vector stores:** turn text into vectors for semantic search (RAG). Vector stores: pgvector, OpenSearch, Pinecone, and others.
- **Agent SDKs and frameworks:** Claude Agent SDK, OpenAI Agents SDK, LangGraph, CrewAI, AutoGen, Pydantic AI. They supply the loop, tool plumbing, and state. Know what one gives you before reaching for it.
- **Coding agents:** Claude Code, Codex, Cursor agent mode, GitHub Copilot agent, Devin. Directly relevant to this role's "agentic software engineering workflows".
- **MCP (Model Context Protocol):** an open standard for exposing tools and data to any compatible agent. Write the Jira integration once as an MCP server; every MCP-capable agent can use it. See [Solution principles](03-solution-principles.md#mcp).
- **Observability for LLMs:** Langfuse, LangSmith, Arize Phoenix, Braintrust, OpenTelemetry GenAI conventions. Trace every model call and tool call.

## Practice questions

- When would you self-host a model instead of calling an API?
- An agent costs $4 per run and runs 2,000 times a day. How do you bring that down?
- What changes when you move from a Copilot subscription to building on the API?
- Why might an enterprise use Bedrock or Vertex instead of the vendor's own API?
- What does an AI gateway buy you?
