# Follow-up ideas

Candidate ideas only; none has been added to ideas/backlog.yaml.

1. **Build a content eval for your own catalog.** Run A2UI-style stages (schema, deterministic assertions, a judge) against a small catalog and report where the judge fails or passes wrong content. Needs first-hand running, which the article did not do.
2. **Server-side enforcement for agent-operated UIs.** The article says `allow` and `data-agent-confirm` run in the page and authorization belongs on the server (marked as the author's reading). Test it: what does a page-side check actually stop?
3. **Re-run the documents check in three months.** Has any documented runtime control appeared that checks content correctness? The claim is falsifiable, so check it.
4. **What "stable" means for a protocol with 0.x SDKs.** Track A2UI's release cadence and breaking-change notes (core 0.8.0, agent SDK 0.13.0) and what a catalog migration costs.
5. **Who owns each boundary.** For MCP Apps the host enforces the sandbox and the tool author writes the HTML; for a catalog the app developer owns it. What changes when A2UI runs inside MCP Apps?
