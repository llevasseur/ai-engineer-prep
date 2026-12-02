# Governed Agentic Image Pipeline in the SDLC (FLUX.2 Example)

This diagram shows how an image-generation agent can sit inside a normal release process without becoming a free-running black box. Design inputs pass through a guardrail, agents generate and check brand visuals in a bounded loop, and a human approves every asset before it reaches video or frontend teams. Every step is logged so any shipped image can be traced back to the prompt, model, and references that produced it.

```mermaid
flowchart LR
    subgraph LANE1["1. Upstream Inputs and Design Context"]
        UI["UI and Design Systems<br/>Figma layouts, app screenshots,<br/>brand hex codes"]
        TRIG["Campaign / Release Trigger<br/>CI/CD release event<br/>or creative brief"]
        GUARD{{"Input Guardrail<br/>and PII Scrubbing"}}
    end

    subgraph LANE2["2. Governed Agentic Generation Pipeline"]
        CD["Orchestrator and<br/>Creative Director Agent<br/>Prompts, brand colors, UI refs"]
        FLUX["FLUX.2 Image Generation<br/>Keyframes, mockups, brand visuals<br/>Raster images only: no code, no video"]
        CRITIC{{"Vision-Language Critic Agent<br/>Automated Gate<br/>Color, distortion, safety, IP"}}
        LOG[("Provenance and Audit Logger<br/>Prompt, seed, model, ref hashes<br/>Embeds C2PA credentials")]
    end

    subgraph LANE3["3. Human Governance and Downstream Production"]
        HITL{{"Human-in-the-Loop<br/>Approval Gate<br/>Generated vs source UI"}}
        REG["Asset Registry and<br/>Downstream Consumers"]
        VIDEO["Video and Sizzle Reel Assembly<br/>Remotion or image-to-video<br/>FLUX keyframes + crisp UI overlays"]
        FE["Frontend and Content Delivery<br/>Staging and production apps<br/>alongside structured UI code"]
    end

    UI --> GUARD
    TRIG --> GUARD
    GUARD -->|"Clean context"| CD
    CD -->|"Prompt + refs"| FLUX
    FLUX -->|"Candidates"| CRITIC
    CRITIC -->|"Fail (Max N Retries)<br/>structured feedback"| CD
    CRITIC -->|"Pass"| HITL
    HITL -->|"Reject with Notes<br/>targeted edits"| CD
    HITL -->|"Approve"| REG
    REG --> VIDEO
    REG --> FE
    CD -.- LOG
    LOG -.- CRITIC
    FLUX -.- LOG
    LOG -.- HITL

    subgraph LEGEND["Legend"]
        direction LR
        L1["AI Agent"]
        L2{{"Automated Gate"}}
        L3{{"Human Gate"}}
        L4["Production Output"]
        NOTE["Figma = Structured UI/Code<br/>FLUX.2 = Static Raster Visuals<br/>Video/Motion Engine = Final Animation"]
        L1 ~~~ L2 ~~~ L3 ~~~ L4 ~~~ NOTE
    end

    GUARD ~~~ L1

    classDef agent fill:#dbeafe,stroke:#1d4ed8,stroke-width:2px,color:#0b1f4d
    classDef autogate fill:#fef3c7,stroke:#b45309,stroke-width:2px,color:#3b2203
    classDef humangate fill:#ede9fe,stroke:#6d28d9,stroke-width:2px,color:#2a0f5c
    classDef output fill:#dcfce7,stroke:#15803d,stroke-width:2px,color:#0c3a1d
    classDef neutral fill:#f1f5f9,stroke:#475569,stroke-width:1px,color:#0f172a
    classDef note fill:#fffbeb,stroke:#475569,stroke-width:1px,stroke-dasharray:4 3,color:#0f172a

    class CD,L1 agent
    class GUARD,CRITIC,L2 autogate
    class HITL,L3 humangate
    class VIDEO,FE,L4 output
    class UI,TRIG,FLUX,LOG,REG neutral
    class NOTE note
```

## How to read it

- **Inputs:** design files and a release trigger are the only things that start a run.
- **Input guardrail:** strips PII and secrets and rejects malformed requests before any model sees them.
- **Creative Director Agent:** turns inputs into a structured prompt, locks brand colors, and attaches the UI reference images.
- **FLUX.2:** produces still raster images only; it never writes code or renders video.
- **Critic Agent:** scores each image for brand color, UI distortion, safety, and IP, and sends structured feedback on failure, up to N retries.
- **Provenance logger:** records prompt, seed, model version, and reference hashes for every step and embeds C2PA credentials in the files.
- **Human gate:** a reviewer compares each asset to the source UI, then approves it or returns notes for a targeted edit.
- **Asset registry:** approved images feed video assembly and frontend delivery; neither consumer takes unapproved output.

## Talking points

- **Guardrails come before the model.** Scrubbing inputs at the edge is cheaper and safer than trying to filter bad output later.
- **The critic loop is bounded.** A second model checks the first against explicit criteria, and a retry cap stops runaway cost and escalates to a person instead of looping forever.
- **Humans approve, agents propose.** The human gate is the only path to production, and reviewer notes return as structured input so the agent makes a targeted fix, not a full regeneration.
- **Provenance is built in, not bolted on.** Logging seed, model version, and reference hashes makes any asset reproducible and auditable, and C2PA credentials travel with the file.
- **Tool boundaries are explicit.** Each component does one job: Figma holds structured UI, FLUX.2 makes still images, and a motion engine makes video. That keeps failures contained and lets you swap any piece without touching the others.
- **It plugs into the existing SDLC.** The trigger is a normal release event and the output lands in the normal registry and deploy path, so the agent is one governed stage in the pipeline, not a parallel process.

See also: [Solution principles](../topics/03-solution-principles.md)
