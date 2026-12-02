# AI Engineer Interview Prep

Notes for interviewing for AI Engineering roles. The target is a hands-on Software / AI Engineer who builds agentic software-engineering workflows ([role.md](role.md)). The notes are written for a software developer who is new to AI engineering, and they map each new idea to a familiar software one.

## Contents

- [role.md](role.md): the target posting, with each responsibility mapped to the note that covers it.
- [topics/01-ai-engineer-mindset.md](topics/01-ai-engineer-mindset.md): why not having held the "AI Engineer" title is fine, and how to talk about it.
- [topics/02-landscape.md](topics/02-landscape.md): cloud model APIs, local and on-prem models, and usage-based pricing.
- [topics/03-solution-principles.md](topics/03-solution-principles.md): vocabulary, best practices, and a reference architecture for agentic systems.
- [diagrams/](diagrams/): architectures to walk through in an interview.
- [quizzes/](quizzes/): multiple-choice quizzes with answers and a score log.

## Diagrams

### [Agentic SDLC workflow](diagrams/agent-workflow-architecture.md)

How one request runs through an agent, from the request to shipped code.

![Agentic SDLC workflow](diagrams/agent-workflow-architecture.svg)

### [CI/CD pipeline](diagrams/cicd-pipeline.md)

How one commit ships. It uses the same layout as the agent workflow so you can compare the two.

![CI/CD pipeline](diagrams/cicd-pipeline.svg)

### [React app pipeline](diagrams/react-app-pipeline.md)

What happens between one click and the updated screen. It uses the same layout as the agent workflow.

![React app pipeline](diagrams/react-app-pipeline.svg)

### [Agents on the cloud](diagrams/cloud-agent-landscape.md)

Each part of the agent workflow mapped to its managed service on Azure, AWS, and Google Cloud.

![Agents on the cloud](diagrams/cloud-agent-landscape.svg)

### [Open-weight models on-prem](diagrams/open-weight-onprem.md)

Which open-weight models to run on your own hardware, the serving stack, memory needs, and how a model gets approved.

![Open-weight models on-prem](diagrams/open-weight-onprem.svg)

### [Governed agentic image pipeline](diagrams/flux2-sdlc-pipeline.md)

How an image-generation agent fits inside a release process, with guardrails, a bounded check loop, and human approval. This one is a Mermaid diagram, so open the link to see it.

Vendor, model, and service names were checked on 2026-12-02 and go out of date quickly.
