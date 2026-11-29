<!--
FINAL candidate for Gate 3 (identical to v5). DRAFT v5, written 2026-11-29: v4 revised to the latest facts, with both author
placeholders replaced by drafted content. v1 to v4 are kept.

Facts re-checked live on 2026-11-29 (versions and release dates; the A2UI,
UI SDK, AG-UI, MCP Apps, AI SDK, json-render and Tambo pages): A2UI Python
agent SDK 0.12.1 and CLI v0.5.0 (23 Nov); UI SDK 0.1.0-beta.19 (27 Nov);
Gemini Enterprise docs list A2UI v0.9 and v0.8. New claims are in the addendum
at the end of reviews/fact-check.md.

Drafted content the author must read and own at Gate 3 (no experience was
invented):
  - The opening thought experiment, built from A2UI's own reservation example
    and labelled as a thought experiment, not an incident.
  - "Where I would spend the effort": a recommendation drawn from the evidence
    in the draft. It is a drafted opinion, not the author's lived experience.
  - "How this was checked" says nothing was run first-hand; change it if you
    try any of these.

Not verifiable, accepted or changed by the author at Gate 3 (absence claims the
thesis rests on): no runtime content-correctness control found in the documents
read; no A2UI page says whether data sent back to the agent reaches the model;
no independent evaluation found in the sources read.

Before publication: re-copy every code block and quote from its live page and
re-check versions and dates on the day (they change weekly). Not checked: the
A2UI Agent SDK source, eval tests, the MCP Apps spec tail, the Tambo shutdown
post, the @assistant-ui/generative-ui version.
-->

# What the Boundary Doesn't Check: Generative UI After A2UI 1.0

On 11 November 2026, Google called A2UI 1.0 "the first stable version" of its open protocol for generative UI. The next day, according to its docs changelog, Vercel Labs introduced UI SDK, which its README calls "a library of behaviors for agents to build the next generation of user interfaces."

Both put an agent in front of an interface, and both come with controls meant to keep that safe.

Picture the reservation screen from A2UI's own data-binding docs: a data model with a destination at `/reservation/destination` (the docs' sample value is "Kyoto, Japan") and a "Confirm Reservation" button that sends `submit_reservation`. Now suppose the agent fills in the wrong city. This is a thought experiment built from the docs' example, not an incident anyone reported.

Say the app registered the components involved. The value is a valid string, the binding is legal and the action is permitted. As far as the documents read describe, nothing objects. The user is shown a confirmation screen for the wrong trip, and every control has done its job.

This piece skips "which is better" and asks what those controls actually check.

The claim: every runtime control the field offers (a component catalog, a sandbox, a permission layer) limits what an agent can show or do, not whether what it shows is correct. In the documents read, correctness is left to offline evaluation (checks run during development, not on live output) and to checks you write yourself. The reliability work that matters sits outside the boundary.

## How this was checked

Everything here comes from each project's documentation and repositories, read on 21 November 2026, with versions and release dates re-checked on 29 November. Nothing was run first-hand. These projects change weekly, so versions and dates are a snapshot. Two of the four cases below (operating components, and writing code with an agent) are documented by a single vendor's library, so they show one design, not a field.

The claim is about the documents read. Content checks could exist in places this research did not look, so the section "Where content does get checked" says what was found and what would disprove the claim.

## Where an agent meets an interface

There are four cases, and each has a different control. They are a map, not the argument.

### The agent generates the interface from a catalog

In A2UI, the agent says what to show and every app draws it with its own components. Its homepage says it "streams declarative JSON data with two-way bindings — never executable code."

Messages are JSON with a `version` field. Components arrive as a flat list in which parent components reference child components by ID, with one component marked `root`. Bindings use paths such as `{"@path": "/reservation/destination"}`, and buttons send actions back to the agent with resolved values.

What can appear is set by a catalog, which the docs call "a collection of components and functions that acts as a contract between an agent and a renderer." Each component is a JSON Schema, and the homepage puts the consequence plainly: "Agents place only components you registered."

Functions carry permissions too. `allowedCallers` says who may call them (the renderer only, by default). An opt-in `requiresUserActivation` flag limits a function to a direct user action, which the docs say stops incoming agent messages from triggering navigation without user intent.

The control exists to stop the model from picking something the app did not allow. json-render, assistant-ui and Tambo work the same way with Zod schemas. json-render's README says "AI can only use components in your catalog." Here is the start of its catalog:

```tsx
const catalog = defineCatalog(schema, {
  components: {
    Card: {
      props: z.object({ title: z.string() }),
      description: "A card container",
    },
    Metric: {
      props: z.object({
        label: z.string(),
        value: z.string(),
        format: z.enum(["currency", "percent", "number"]).nullable(),
      }),
      description: "Display a metric value",
    },
    // ...
```

*From the json-render README (Apache-2.0), read 21 November 2026.*

Notice the `description` strings. They are not validation. They are written for the model to read, and that matters later.

The Vercel AI SDK takes a smaller step. Its docs define generative UI as "the process of connecting the results of a tool call to a React component." The model picks a tool, and developer code decides which component renders the result.

### The agent triggers an interface a developer shipped

MCP Apps looks similar but works differently. A tool's description points to a predeclared `ui://` resource that the server supplies, and the host fetches and renders it when the tool is called. On my reading of the spec, the model triggers that interface rather than writing it.

The spec is marked "Stable (2026-01-26)." The overview says web hosts typically use a sandboxed iframe, and the spec makes the sandbox mandatory for web-page hosts. The app talks to the host over JSON-RPC.

The control here is a sandbox and a content security policy, and the spec has the host build the policy from the domains an app declares. It protects against untrusted app code reaching the host. On that reading it is not a check on a model's output, because a model did not produce the HTML. A2UI's docs describe a model-supplied variant, where generated HTML runs as an MCP App inside an A2UI surface. That one is a different case.

AG-UI is not one of these. Its docs say "AG-UI is not a generative UI specification." It carries events between an agent and a front end, and its docs list A2UI, MCP-UI and Open-JSON-UI as formats it supports (its README names MCP Apps in place of MCP-UI).

### The agent operates components that already exist

UI SDK's "Connect an Agent" feature lets an agent read and act on a page, but only on UI SDK components on that page:

```tsx
import { createAgent } from "@ui-sdk/react/agent"

const agent = createAgent()

export { agent }
```

*From the UI SDK docs, Connect an Agent.*

`agent.snapshot()` lists the components on the page, up to the first 100, with the actions each supports, and `agent.act()` runs one:

```tsx
const result = await agent.act({
  steps: [{ ref: "Project name", action: "setValue", args: ["Atlas"] }],
})
```

*From the UI SDK docs, Connect an Agent.*

Nothing here generates a new interface. The risk is different: an agent that can change values and press controls.

The control is a permission layer. An `allow` callback runs before a step changes anything and can refuse it. A control marked `data-agent-confirm` is meant to need a person, but the docs add a warning that undercuts it: "An `allow` that returns `true` without reading `step.confirm` answers yes for the person." Components can be hidden from the agent with `data-agent-hidden`, and values redacted with `data-agent-secret`.

The WebMCP tools are marked with `untrustedContentHint`, and the docs say tool results can include text your users wrote, which is the route by which page content can steer an agent.

### The agent writes the code

The fourth case happens before anyone opens the app. UI SDK also ships a headless library of behaviors (focus, selection, popups, ARIA) and a skill for coding agents:

```
npx skills@latest add vercel-labs/ui --skill ui-sdk
```

*From the UI SDK README.*

Here the controls are tests and code review, and UI SDK's AGENTS.md says `@ui-sdk/core/testing` "checks the result against its WAI-ARIA pattern." That is a structural check on what the agent built.

## The map

| Case | Control, and who owns it | Threat it addresses | What it checks | What it leaves open |
|---|---|---|---|---|
| Generate from a catalog | Catalog and function permissions; the app developer | Model picks something not allowed | Which components and functions, and the shape of props | Whether values and content are right. The A2UI pages read describe no semantic check *(not found)*. The docs say the model can update the data model *(documented)* |
| Trigger a shipped UI (MCP Apps) | Sandbox and CSP; the host enforces, the tool author writes the HTML | Untrusted app code | What the app's code can reach | Whether the author's UI is accurate or accessible *(my reading)*. Docs: "Host support varies by client" *(documented)* |
| Operate registered components | `allow`, confirmations, hidden and secret marks; the app developer | An unwanted action; page content steering the agent | Which actions run, and who confirms | `allow` checks actions; components not marked hidden remain visible in `snapshot()` *(documented)*. It runs in the page *(my reading)* |
| Write the code | Tests and review; the team | Broken or inaccessible components | Structure, ARIA patterns, behaviour | Whether the product logic is right *(my reading)* |

The tags show the evidence class per cell.

Vendors and others have drawn their own maps. CopilotKit's spectrum runs from full developer control to full agent autonomy, and AG-UI's categories and a community list draw similar lines (my reading). That axis is different from this one, which asks what is checked. One vendor page announces three pillars and shows four bands, so treat these as vendor and community taxonomies, not standards.

## What the controls leave open

### The documents say so themselves

json-render's documentation for its experimental composer says "Completion is not a correctness guarantee," and warns that registering an action does not make it safe to run with arbitrary values: authorize and validate requests in your handler as usual. UI SDK's permissions page has a section on what `allow` covers, and lists the gaps. A2UI's docs say the app developer controls what the agent "can and cannot do." Control of form and authority is what is offered, and on this point the vendors mostly do not claim more.

The checks that do run on values are documented for a different purpose. A2UI's `@checks` attach to input components, and its `regex`, `required` and `email` functions are documented for input validation. The agent attaches the rules and the renderer runs them on what a person enters.

### One claim goes further than the docs

A2UI's announcement says its server-side binding means "sensitive values never reach the model." The docs support part of it: deterministic agent-side code can inject data into a surface without passing it through the model.

But button actions send resolved values to the agent, `sendDataModel` attaches the full surface data model to every message to the agent that created the surface, and the docs say the data model can be updated by the language model during generation. None of the A2UI pages read says whether data sent to the agent's server then reaches the model.

So whether a given value reaches the model depends on how you build it, and nothing read here turns that into a guarantee.

### The boundary and the model are not separate

It is tempting to treat this as a contest between the boundary and the model. The json-render catalog above shows why it is not. Its descriptions steer the model. My reading is that a catalog with poor descriptions would hurt even a good model, and a good catalog would be wasted on a weak one; the documents do not test this.

A more useful division is worst case against typical case. A boundary caps the worst case, what can appear and what can happen. The model, and any checks you add, set the typical case: whether the choice and the values are right. An agent that picks a registered component and fills it with wrong values has stayed inside every boundary on the map.

## Where content does get checked

If the claim is wrong, it should be easy to disprove: find a documented runtime control that checks content correctness. The search for one found a partial counterexample and several leads.

A2UI ships an eval framework. Its roadmap lists, as available today, "an eval framework that scores the project datasets with schema checks, assertions, and an LLM judge." The design document describes three stages: schema and structure; deterministic assertions such as required components and bindings; and an LLM judge that grades the payload against a rubric attached to each sample.

That last stage is a content-level check. It runs at development time on the project's own datasets, which are encrypted at rest, and its default judge is Gemini. With the judge switched off, the scorer passes any sample that cleared the first two stages. A "tool usage as a judge" feature is on the roadmap, not shipped.

Two more routes exist, and both are yours to build. A2UI's agent-side functions run on the server, and its docs give examples such as checking live seat inventory or verifying a booking code. AG-UI lists interrupts: pause, approve, edit, retry or escalate mid flow.

Offline benchmarks of generated UI also exist. Some are run by vendors of competing formats: Thesys, the company behind OpenUI, benchmarks it against A2UI v0.9 and json-render 0.19, both older than the current releases. No figures from them are used here.

The runtime controls check form and authority. Content is checked offline, by judges and humans, and by code you write. The documents read describe no runtime gate that does it for you.

## The cost of leaning on the boundary

Three costs come with the controls themselves.

**Prompt injection.** An agent that reads page content can be steered by it. UI SDK marks its tools as handling untrusted content, and `allow` and confirmations are the response, but they depend on the policy you write and on a person reading the prompt.

**Enforcement location.** `allow` and `data-agent-confirm` run in the page. Authorization that matters still belongs on the server the controls call. This is my reading. The docs do not discuss it.

**Version drift.** A2UI's protocol is 1.0, and its released packages are 0.x, which the release notes show implementing it: the Python agent SDK was at 0.12.1 on 23 November, after 0.12.0 on 17 November. The costs sit in the consumers. The announcement says Gemini supports 0.9.1 today, the Jetpack Compose renderer is at 0.9.1, and ByteDance's Lynx renderer supports 0.9 and is adapting. Gemini Enterprise's own docs list v0.9 and v0.8, on a page with no date. The evolution guide says catalogs written for 0.9 "cannot be used directly" with 1.0. If your catalog is your boundary, it has a migration cost.

Add the usual risks of young projects. UI SDK's README says "UI SDK is in beta," with the `@ui-sdk` packages at 0.1.0-beta.19 on 27 November, up from beta.13 on 19 November. The AI SDK's RSC route is "currently experimental." Tambo's README opens with "Tambo Cloud is shutting down": the hosted API was scheduled to stop after 31 October 2026, and I did not check whether it did.

I found no independent evaluation of reliability, accessibility or security for any of these in the sources read.

## The objection

The strongest objection is that this is least privilege restated. Anyone who has put validation and permissions around a non-deterministic component already believes controls should be narrow and content should be checked separately. Fair. The new part is the map: what each documented control checks, where the vendors say it stops, and which claims go further than the documents.

Another objection is that absence from the pages read is not absence from the field. Also fair, and it is why the claim is phrased as falsifiable. One documented runtime content check would break it.

The last is that a thin boundary might argue for spending effort elsewhere. It might. That is a judgment about where your effort belongs, and it is exactly what the controls above leave to you. Here is mine.

## Where I would spend the effort

This is a conclusion from the documents, not from running any of these. If I were putting one in front of users, I would spend the effort in this order.

**1. Check the values that matter where they are used.** json-render's docs say it outright: registering an action does not make it safe to run with arbitrary values, so authorize and validate in your handler. A2UI's agent-side functions, which run on the server and verify things like a booking code, are the documented place to do it. Whatever the screen showed, the system that moves money or data should check the request itself.

**2. Evaluate the catalog and the agent together, before release.** A2UI's eval framework shows the shape: schema checks, deterministic assertions, then a judge that grades content against a rubric. It is built around the project's own datasets, so you would write scenarios for your product. Treat the judge as a signal, not a gate. It is a model too, and with it switched off the framework passes any sample that cleared the first two stages.

**3. Put a person in front of consequential actions, and show them the values.** UI SDK's `data-agent-confirm` carries a sentence such as "Charges $20 to your card for 1,000 credits." Its docs also warn that an `allow` callback that returns true answers for the person. A confirmation nobody reads, or one that does not display the values, is not a control.

**4. Keep the boundary, and keep it small.** A catalog with few components and precise descriptions is cheap, and it shrinks the space of mistakes the other three have to catch. It is necessary. On the evidence above, it is not sufficient.

I hold the narrow claim firmly, because it is what the documents say. I hold this ordering more loosely, because I have not tested it.

## Questions to ask

1. **What does the control check at runtime?** Form, authority, or content?
2. **Who owns it?** A catalog you maintain, a sandbox the host enforces, or a callback you write?
3. **Where is content checked?** Offline evals, a human, a server-side function, or nowhere?
4. **What does the vendor say it leaves open?** Read that page first.

## What is left to you

Models and protocols will keep changing. The controls on this page decide what an agent can show and do. In the documents read, whether it got the content right is the part left to you.

## Sources

Read on 2026-11-21, with versions and release dates re-checked on 2026-11-29. Quotation and figures come from these pages.

- Google Developers Blog, "A2UI 1.0: Build delightful, fast, reliable, agentic experiences" (2026-11-11): https://developers.googleblog.com/en/a2ui-10-build-delightful-fast-reliable-agentic-experiences/
- A2UI documentation and repository: https://a2ui.org/ (including the data-binding page) , https://github.com/a2ui-project/a2ui (evolution guide, releases, eval framework: eval/DESIGN.md)
- Gemini Enterprise, register and manage an A2UI agent: https://docs.cloud.google.com/gemini/enterprise/docs/a2ui-agents/register-and-manage-an-a2ui-agent
- UI SDK repository and documentation: https://github.com/vercel-labs/ui , https://ui-sdk.dev/docs/agents (Connect an Agent, Permissions, WebMCP, Skills)
- json-render: https://github.com/vercel-labs/json-render , https://json-render.dev/docs/jev
- Vercel AI SDK: https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces , https://ai-sdk.dev/docs/ai-sdk-rsc/overview
- assistant-ui: https://www.assistant-ui.com/docs/tools/generative-ui ; Tambo: https://github.com/tambo-ai/tambo
- MCP Apps: https://modelcontextprotocol.io/extensions/apps/overview , https://github.com/modelcontextprotocol/ext-apps
- AG-UI: https://docs.ag-ui.com/introduction
- CopilotKit, "What is the Generative UI Spectrum?": https://www.copilotkit.ai/generative-ui-spectrum
