# Agents on the Cloud: Azure, AWS and Google Cloud

This diagram maps each part of the [agent workflow](agent-workflow-architecture.md) to the managed service that provides it on Microsoft Azure, AWS and Google Cloud. Use it to answer "how would you build, deploy and monitor this on our cloud?"

![Agents on the cloud](cloud-agent-landscape.svg)

The service names were checked on 2026-12-02. Vendors rename these products often, so check again before you quote one. The provider marks and icons are simplified drawings, not official artwork.

## How to read it

- **Columns** are the parts of the workflow. The step numbers (01 to 08) match the steps in the workflow diagram. BUILD and DEPLOY are not steps; they are what you do before a run.
- **Rows** are the three clouds. Read down a column to compare vendors for one job.
- **Tile symbols** show the column's job. **Tile colors** show the vendor.
- **The foundation strip** lists the platform services every backend needs: identity, memory and state, secrets, and compute.
- **The bottom strip** lists cloud-agnostic tools to use when you want to move between vendors.

## The umbrella products

- **Azure: Microsoft Foundry.** This was Azure AI Foundry. Foundry Agent Service hosts agents, and Microsoft Agent Framework is the SDK. Azure AI Gateway became a standalone service in November 2026. Before that, it was the AI Gateway tier of API Management.
- **AWS: Amazon Bedrock and AgentCore.** Bedrock serves the models. AgentCore is a set of separate parts: Runtime, Gateway, Identity, Memory, Code Interpreter, Browser, Policy, Evaluations and Observability. You can use one part without the others, with any agent framework.
- **Google Cloud: Gemini Enterprise Agent Platform.** In April 2026 Vertex AI was renamed and several parts were renamed with it:
  - Agent Engine is now Agent Runtime.
  - Vertex AI Search is now Agent Search.
  - The Gen AI evaluation service is now Gen AI evals.

  The Python SDK package also changed, from `google-cloud-aiplatform` to `google-cloud-agentplatform`.

## Things that changed in 2026

- Claude is available on all three clouds: Foundry Models, Bedrock and Model Garden.
- Amazon Q Developer stopped taking new signups in May 2026 and reaches end of support on 2027-04-30. Kiro replaces it.
- Gemini CLI is being replaced by Antigravity CLI.
- On GitHub, "Copilot coding agent" is now "Copilot cloud agent".
- Google's Agent Gateway is still in preview. On Azure, Entra Agent ID GA status is unconfirmed; the diagram labels it as preview.

## Human approval on each cloud

The workflow pauses at steps 04 and 07 and waits for a person. On each cloud, use the durable workflow service and its built-in way to wait for an outside signal:

- Azure: Durable Functions external events.
- AWS: Step Functions task tokens.
- Google Cloud: Workflows callbacks.

The agent runtime alone is not the right place for a wait that can last for hours.

## Talking points

- **Every cloud now sells the same parts.** They all have a model catalog, an agent runtime, a tool and MCP gateway, agent identity, memory, a sandbox, guardrails, evals and tracing. Design the workflow first, then map each part to the cloud the company already uses.
- **Pick the cloud by where the company already is.** IAM, networking, procurement, compliance and data residency are already set up there. That usually matters more than small feature differences.
- **Keep the parts that lock you in thin.** Write tools once as MCP servers, call models through a gateway such as LiteLLM, and send traces through OpenTelemetry. Then you can move the agent loop and the model without rewriting the integrations.
- **Use managed guardrails as one layer only.** Bedrock Guardrails, Prompt Shields and Model Armor catch common attacks. Scoped tool permissions and human approval still do most of the work.
- **The CI/CD column is where this role plugs in.** The agent proposes a PR, and the existing pipeline (GitHub Actions, CodePipeline or Cloud Build) tests and deploys it.

## Practice questions

- Walk through deploying the SDLC agent on AWS. Which AgentCore parts do you use, and which do you skip?
- Where does the run state live while the agent waits two days for a plan approval?
- How would you design this so the company could move from Azure to Google Cloud in a year?
- What does a managed guardrail service miss that your own design must cover?

See also: [Agent workflow](agent-workflow-architecture.md), [Open-weight models on-prem](open-weight-onprem.md), [Landscape](../topics/02-landscape.md), [this role](../role.md)
