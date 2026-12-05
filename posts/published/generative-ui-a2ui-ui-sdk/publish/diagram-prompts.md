# Diagram prompts

Drawn only from the article. Check each against the text before using.

## 1. The boundary map

Draw a four-row diagram. Each row is a case, with the control that bounds it and the part it leaves open.

- Agent generates UI from a catalog: control is the catalog and function permissions, owned by the app developer. Leaves open whether values and content are right.
- Agent triggers a shipped UI (MCP Apps): control is a sandbox and content security policy, enforced by the host. Leaves open whether the tool author's UI is accurate or accessible.
- Agent operates registered components (UI SDK): control is `allow`, confirmations and hidden or secret marks. Leaves open what `allow` does not check: it covers actions, and components not marked hidden stay visible.
- Agent writes the code: control is tests and code review. Leaves open whether the product logic is right.

Style: plain boxes and arrows, one colour for "what the control checks" and one for "what it leaves open". Alt text: "Four cases of an agent meeting an interface, each with its control and the part it leaves unchecked."

## 2. The thought experiment

Draw a left-to-right flow: Agent, then `updateDataModel` writing a wrong city to `/reservation/destination`, then a registered component showing it, then a "Confirm Reservation" button sending `submit_reservation`, then the user. Mark four checkpoints along the flow (registered component, valid string, legal binding, permitted action) as passing, and add a fifth checkpoint, "is the content correct?", drawn as absent. Label the diagram "A thought experiment from A2UI's docs, not an incident." Alt text: "An agent writes the wrong city into a reservation. Every control passes. Nothing checks the content."
