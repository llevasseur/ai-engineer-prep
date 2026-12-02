# React App: How One User Interaction Runs

This diagram shows what happens in a React app between one click and the updated screen. It uses the same layout as the [agent workflow diagram](agent-workflow-architecture.md), so you can put the two side by side. Each part has a "≈ agent" line that names the matching part of the agent workflow.

![React app pipeline](react-app-pipeline.svg)

The diagram is a plain SVG file. To change it, edit [react-app-pipeline.svg](react-app-pipeline.svg) directly.

## How to read it

- **Entry points:** clicks, form input, route changes, WebSocket messages, timers, and parent props all reach an event handler. Every state change then has one shape: a `setState` call or a `dispatch(action)`.
- **Colors** show who does the work: gray is your code, violet is the React runtime, amber is the user, red is a guardrail, and teal is the browser and tooling.
- **The top row** is one interaction, in order.
- **The loops under the row** are the ways an interaction goes back a step: a fetch that finishes sets state again, and the user's next click starts a new run.
- **The teal band** runs under every step. It is not a stage.
- **The bottom row** is how the app improves between releases.

## The eight steps

1. **Validate input.** Check the input against a schema, check required fields and types, and never render user HTML without escaping it.
2. **Update state.** A reducer takes the old state and an action and returns the new state. It is a pure function with no side effects.
3. **Render.** React calls your components. They return JSX, which describes the screen. Nothing on the screen changes yet.
4. **Reconcile.** React compares the new tree with the old tree and finds the smallest set of DOM changes.
5. **Commit.** React applies those changes to the real DOM in one batch.
6. **Paint.** The browser lays out and paints the screen. One frame has about 16 ms.
7. **Run effects.** `useEffect` code runs after paint: fetch data, subscribe, log events. Cleanup runs on unmount.
8. **User sees it.** The user sees a loading state, an error, or data, and then acts again or leaves.

## How it maps to the agent workflow

- **Render is like the plan step.** Both produce a description of what to do (JSX or plan JSON), and something else carries it out. You don't change the DOM yourself, and the model doesn't run tools itself.
- **The React runtime is like the model in one way:** you declare what you want and it decides how. The difference is that React is deterministic. The same state always gives the same output. A model can give a different answer to the same input, which is why agents need validation and evals.
- **Effects are like tool calls.** They are where side effects happen, after the decision is made.
- **The reducer's action log is like the agent's event log.** Redux DevTools can replay actions, and a workflow engine can replay a run.
- **Loops need a limit in both.** An effect that sets state on every run never stops, and the dependency array is the limit. An agent loop has max turns, tokens, and retries.

See also: [CI/CD pipeline](cicd-pipeline.md), [Agent workflow](agent-workflow-architecture.md), [Solution principles](../topics/03-solution-principles.md)
