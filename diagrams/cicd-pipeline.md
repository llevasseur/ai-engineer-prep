# CI/CD Pipeline: How One Commit Ships

This diagram shows a typical CI/CD pipeline, from a push to a production deploy. It uses the same layout as the [agent workflow diagram](agent-workflow-architecture.md), so you can put the two side by side. Each part has a "≈ agent" line that names the matching part of the agent workflow.

![CI/CD pipeline](cicd-pipeline.svg)

The diagram is a plain SVG file. To change it, edit [cicd-pipeline.svg](cicd-pipeline.svg) directly.

## How to read it

- **Triggers:** a push, a pull request, a merge, a release tag, a schedule, or a manual run all start the same pipeline with the same event shape.
- **Colors** show who does the work: gray is a scripted job, violet is a deploy that changes a live system, amber is a human gate, red is a security check, and teal is the platform.
- **The top row** is one run, in order.
- **The loops under the row** are the ways a run goes back to the start: a failed check or a review that requests changes means a new commit.
- **The teal band** runs under every step. It is not a stage.
- **The bottom row** is how the pipeline improves over time.

## The eight steps

1. **Security checks.** Scan for secrets, audit dependencies, and apply branch protection rules.
2. **Set up.** Clone the repo at the commit SHA, restore the cache, and install from the lockfile.
3. **Build.** Compile and bundle, then build a Docker image tagged with the commit SHA.
4. **Test.** Run unit, integration, and end-to-end tests, plus lint, type checks, and a coverage threshold.
5. **Code review.** A person approves or requests changes. The merge needs green CI.
6. **Deploy to staging.** Deploy the same artifact that will go to production, run database migrations, and run smoke tests.
7. **Approve release.** A release manager or an environment gate approves. The run pauses and waits.
8. **Deploy to prod.** Send 5% of traffic to the new version first, then 100%. Roll back on its own if errors go up.

## How it maps to the agent workflow

- **Most of an agent workflow is a pipeline you already know.** Guardrails, context loading, validation, human gates, and shipping all have CI/CD equivalents. Only the plan and execute steps are new.
- **Human gates work the same way.** A release approval pauses the pipeline. A plan approval pauses an agent run. Both need saved state so the run can wait for hours.
- **Runner minutes are like tokens.** Both are billed by usage, so both need timeouts and caps.
- **Required checks are like evals.** Branch protection blocks a merge until tests pass. An eval suite blocks a prompt or model change until the pass rate holds.
- **A canary rollout is like an A/B test of a prompt or model.** Send part of the traffic to the new version and compare results before sending all of it.
- **The agent never deploys.** In the agent workflow, the agent's output enters this pipeline as a normal pull request.

See also: [React app pipeline](react-app-pipeline.md), [Agent workflow](agent-workflow-architecture.md), [Solution principles](../topics/03-solution-principles.md)
