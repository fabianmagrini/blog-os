A thought experiment from A2UI's own docs.

A reservation screen holds a destination at /reservation/destination ("Kyoto, Japan" in the docs' sample) and a "Confirm Reservation" button. An agent writes the wrong city. The component is registered, the value is a valid string, the binding is legal and the action is permitted. As far as the documents I read describe, nothing objects.

That is the pattern I found reading A2UI 1.0, Vercel's UI SDK, json-render, MCP Apps and AG-UI side by side. Every runtime control (a component catalog, a sandbox, a permission layer) limits what an agent can show or do. None of the documented ones checks whether what it shows is correct.

The vendors mostly say so themselves. json-render's docs: "Completion is not a correctness guarantee." UI SDK's docs warn that an allow callback that returns true answers for the person. One claim goes further than its docs: "sensitive values never reach the model."

Where content does get checked: development-time evals (A2UI ships one, with an LLM judge), server-side functions you write, and people.

Caveats: documents only, nothing run first-hand, and a snapshot as of 5 December 2026.

Full write-up: {ARTICLE_URL}
