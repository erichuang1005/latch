# Latch

Latch is an open-source catalog of interface components for agents that ask only when they must, name who is handling the work, and confirm before they act.

The components speak [A2UI](https://a2ui.org/) v0.9.1. An agent sends a small JSON message. A client that knows the catalog, `latch://catalog/v1`, renders it. The same message can land in a chat, a document, or a note.

The examples are fictional: a team offsite, a laptop request, a travel policy. Latch is not published to npm yet.

## Live demo

Deploy the static export, then replace this placeholder with the public URL:

https://REPLACE-WITH-YOUR-LATCH-DEMO

## Components

| Component | What it is for |
| --- | --- |
| ConfirmCard | A consequential action is a review, not a button. |
| ClarifyForm | Ask only for the one fact that blocks the work, then collapse it. |
| HandoffCard | Name who is handling the request, and log a wrong handoff. |
| ThinkingSteps | Show the work as quiet prose. No card, no timer. |
| ChoiceList | A decision is a list with one selected. |
| ItemSummary | Quantity and money stay editable until confirm. |
| StatusPill | A status is a short sentence. |
| Citation | The figure in the sentence opens the source file, on the line that supports it. |

The adapter also accepts A2UI v0.8 streams (`surfaceUpdate`, `beginRendering`, `literalString`) and renders Text, Row, Column, Card, Button, and Divider from the basic catalog. Anything else is reported as unsupported.

## Install

The package entry is TypeScript source. Peer dependencies are React 19 and React DOM 19.

```bash
npm install github:erichuang1005/latch
```

```tsx
import { ConfirmCard } from "latch-ui";
import "latch-ui/tokens.css";

export function Hold() {
  return (
    <ConfirmCard
      title="Hold the Lisbon rooms"
      rows={[
        { label: "When", value: "12–16 May" },
        { label: "People", value: "12" },
      ]}
      checks={["Refundable until 1 May"]}
      actionLabel="Confirm hold"
      onConfirm={() => {}}
    />
  );
}
```

Render a message the agent already produced:

```tsx
import { A2uiRenderer } from "latch-ui";

export function Surface({ messages }: { messages: unknown }) {
  return <A2uiRenderer input={messages} onAction={(action) => console.log(action)} />;
}
```

## Embed

`embed/` is a framework-free bundle for a static page. It does not call a CDN. Load the stylesheet, then mount the citations demo:

```html
<link rel="stylesheet" href="./latch.css" />
<div id="latch"></div>
<script type="module">
  import { mount } from "./latch.js";
  mount(document.querySelector("#latch"), { demo: "citations" });
</script>
```

`Latch.mount` is the same function. Details, keyboard behavior, and a minimal `example.html` are in [embed/README.md](embed/README.md).

## Develop

```bash
npm install
npm run dev
```

```bash
npm run typecheck
npm run lint
npm run test
npm run test:e2e
npm run build
```

`npm run build` writes a static export to `out/`.

The demo on the site is scripted. `examples/llm-route.ts` shows a server handler that calls an OpenAI-compatible API when `LATCH_LLM_API_KEY` is set, and stays scripted when it is not. The static site does not mount that route.

## License

[MIT](LICENSE) © Eric Huang

## About the author

Product Designer · Agentic UX for Enterprise Systems of Record
Vancouver, BC · [erichuangwork.com](https://erichuangwork.com) · [LinkedIn](https://www.linkedin.com/in/zehao-eric-huang) · [Resume](https://erichuangwork.com/resume.pdf)

I design governed AI agents inside Workday's Sana front door, where agents
act on HR and finance data under policy, approval, and audit. My work covers
the agent interaction model, admin governance tooling, and trust and recovery
patterns, from first sketch to production React code.

The problem I work on: enterprise agents are only useful if an organization
can trust them with real transactions. That means an admin defines in advance
what the agent may do, the agent shows its sources and asks before it spends,
and every action leaves an audit trail. I design that full loop.

### Focus areas

- Human-in-the-loop approval and trust patterns for enterprise agents
- Deterministic workflow and recipe design: agents that only do what an
  admin has approved in advance, tested before users see them
- Citation integrity, failure recovery, and evals-driven design
- Cross-app workflow orchestration and status tracking across intake,
  contract lifecycle management, and strategic sourcing
- Permissions, access design, and information architecture
- Design engineering in React and TypeScript, shipped to production

### Open source

- [Latch](https://github.com/erichuang1005/latch): React/A2UI component
  library of reusable agent trust and human-in-the-loop patterns, with live
  interactive demos. Includes Citation, source cards with document previews
  so users can verify what the agent based an answer on, and Action Review,
  structured approval cards that collapse into receipts after a decision.

### Background

- **Senior UX Designer, Financial Design at Workday (2022-present)**
  - Enterprise procurement agent across requester, approver, and admin
    surfaces: natural-language requests matched to admin-written recipes,
    conversational inputs instead of modal forms, top-3 catalog picks with
    inline expand
  - Deterministic recipe builder for admins: upload policy documents to
    draft trigger conditions, ordered steps, and responses, edit any rule
    directly, test before release
  - Unified workflow and sub-workflow tracker inside the agent, showing
    phase progress, blockers, and owners across applications in one view
  - Policy compliance console with guided workflows for AI-driven
    automation and human oversight, cutting configuration time 94% with
    100% task completion in usability testing
  - Production React code as a top-3 frontend contributor across 21
    handheld inventory tasks, rebuilding desktop-proportioned screens into
    dense scan-driven flows; components contributed back to the design
    system
  - Partnered with US public sector and healthcare customers to turn
    regulatory constraints into shippable workflows
- **UX Designer 3, Admin Experiences at Diligent (2021-2022)**
  - Redesigned role-based access provisioning, cutting admin task time
    about 70%
  - Established a cross-product design system for admin workflows
- **Product Designer 2 at Copperleaf (2019-2021)**
  - Workflow configuration tooling letting enterprise admins set up complex
    multi-step asset evaluation processes without engineering dependency
- **Co-inventor, US Patent 12,681,957 B2 (2026)**: AI-augmented data
  retrieval and policy-based task routing
- **Mentor on ADPList**, 1,000+ minutes, mentees placed at Workday and
  other companies
- Master of Digital Media, University of British Columbia (2019)
- BA in Communication, Beijing Normal University (2015)

### Skills

Agentic and AI product UX · Deterministic workflow design · Human-in-the-loop
and trust patterns · Evals-driven design · Cross-app workflow orchestration ·
Permissions and access design · Information architecture · Design engineering
(React, TypeScript, Cursor, GitHub) · Design systems · Interaction and visual
design · Figma · Usability testing

### Contact

eric.chakho.wong@gmail.com
