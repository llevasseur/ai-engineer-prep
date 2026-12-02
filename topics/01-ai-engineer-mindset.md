# The AI Engineer: why lacking the title is fine

## The short version

"AI Engineer" as a job title is only a few years old. Almost nobody interviewing for it has five years of it. The people hiring know this. What they screen for is how you relate to the technology: do you build with it, reason about where it fails, and ship it like software?

An AI Engineer is a software engineer whose main building block is a model they did not train. The job is integration, reliability, and product judgment, not research.

| ML Engineer / Researcher | AI Engineer |
|---|---|
| Trains and fine-tunes models | Calls models through APIs or runs open-weight ones |
| Owns datasets, loss curves, GPUs | Owns prompts, tools, context, evals |
| Measures accuracy on benchmarks | Measures task success in the product |
| Math-heavy | Software-engineering-heavy |

This role says it outright: "a strong software engineer with practical experience building applications with LLMs". Software engineer comes first.

## Why your existing experience counts

Most of what makes an agent work is ordinary engineering:

- **APIs and integrations.** Tools are just functions with a schema. If you have wired up Jira, GitHub, or a payment API, you have done the hard part of tool building.
- **Testing.** Evals are tests for non-deterministic code. If you have written flaky-test triage or property tests, you already think this way.
- **Distributed systems.** Agents retry, time out, run in parallel, and need idempotency. Same problems as queues and microservices.
- **Security.** Prompt injection is untrusted input. Least privilege for tools is least privilege for service accounts.
- **Observability.** Tracing an agent run is tracing a request across services.
- **Product sense.** Knowing when a human must approve something is a UX and risk decision, not an ML one.

## How to talk about it

Frame it as relationship, not résumé.

1. **Show you use it daily.** Name the tools (coding agents, chat assistants, MCP servers) and what you use them for. Have an opinion on where they help and where they waste time.
2. **Show you have built with it.** Even a weekend project counts: an agent that reads a Jira ticket and drafts a PR, a script that summarises CI failures. Explain one design decision and one failure you hit.
3. **Show you understand the failure modes.** Hallucination, context limits, cost blowups, prompt injection, non-determinism. Saying "here is how it breaks and here is what I did about it" beats claiming it works.
4. **Show you learn fast.** The field changes monthly. Describe how you keep up and how you evaluate something new instead of chasing hype.
5. **Bridge explicitly.** "I haven't held the title, but here is the same problem in a system I did build."

### Phrases that work

- "I treat the model as an unreliable dependency, so I design around it the way I would a flaky third-party API."
- "The model is maybe 20% of the work. The rest is context gathering, tool design, validation, and making it observable."
- "I'd start with the simplest thing, a single prompt with tools, and only add agents or orchestration when evals show I need it."

### Phrases to avoid

- "I've been doing AI for years" when you mean you used autocomplete.
- Framework name-dropping without being able to say what the framework does for you.
- "The model will figure it out."

## Practice questions

- Tell me about something you built with an LLM. What broke?
- How would you know if an agent you shipped was getting worse?
- You have no AI Engineer title. Why should we hire you for this?
- What's an AI tool you tried and stopped using? Why?
- How do you decide whether a task needs an agent at all?

## Your stories

Fill these in before the interview. One or two sentences each.

- A project where I integrated an external system:
- A time I debugged something non-deterministic:
- A time I added a human approval step or safety gate:
- Something I built or automated with an LLM:
- An AI tool I use daily and why:
