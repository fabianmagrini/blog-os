# X / Bluesky thread

Each post is at most 280 characters ({ARTICLE_URL} is replaced by a link, which counts as about 23).

1/ A thought experiment from A2UI's docs. A reservation: a destination at /reservation/destination, a "Confirm Reservation" button. An agent writes the wrong city. Registered component, valid string, legal binding, permitted action. As far as the docs describe, nothing objects.

2/ I read A2UI 1.0, UI SDK, json-render, MCP Apps and AG-UI side by side. The pattern: every runtime control (catalog, sandbox, permission layer) limits what an agent can show or do. None of the documented ones checks whether it is correct.

3/ Four cases, four controls. Agent generates UI from a catalog (A2UI, json-render). Agent triggers a shipped UI (MCP Apps: sandbox and CSP). Agent operates existing components (UI SDK: allow, confirmations). Agent writes the code (tests, review).

4/ The vendors mostly say so. json-render: "Completion is not a correctness guarantee." UI SDK warns that an allow callback that returns true answers for the person.

5/ One claim goes further than its docs. A2UI's announcement says "sensitive values never reach the model." The docs show actions and sendDataModel sending values to the agent, and the model can update the data model. Whether a value reaches the model depends on how you build it.

6/ Where content does get checked: A2UI's eval framework (dev time, LLM judge), server-side functions you write, human interrupts. In the docs I read, no runtime gate does it for you.

7/ My order of effort: check values where they are used; evaluate catalog and agent before release; confirm consequential actions and show the values; keep the catalog small. Documents only, nothing run first-hand, as of 5 Dec 2026. {ARTICLE_URL}
