<p align="right"><b>English</b> · <a href="https://github.com/pandazki/pandazki/blob/main/README.zh-CN.md">简体中文</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="Pandazki: building co-creation infrastructure for humans and code agents. Agents, memory, co-creation." src="assets/hero-light.svg" width="100%">
</picture>

### Pneuma

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pneuma-concept-dark.svg">
  <img alt="A concept animation for Pneuma: a sealed app comes apart into a capability graph, an agent trace runs through it, a person steps in and bends its path, preferences settle along the base, and after a gate the result forks into differently shaped variants." src="assets/pneuma-concept-light.svg" width="100%">
</picture>

The Pneuma family is an experiment in re-architecting software for the agent-native era. Once agents do most of the execution, distribution, domain modelling, change governance, knowledge, persistence and hosting all have to be redesigned; each repository rebuilds one of those layers.

#### [pneuma-skills](https://github.com/pandazki/pneuma-skills)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pneuma-replay-dark.svg">
  <img alt="An illustrative replay of Pneuma: a command starts slide mode, the agent writes slides while a live viewer renders them, a person retitles a slide in the viewer, and the agent updates the subtitle to match." src="assets/pneuma-replay-light.svg" width="100%">
</picture>

An experiment in software distribution — software used to ship features; this ships domain capability, built on mainstream coding harnesses, with long-horizon user preferences maintained automatically. You don't get an app: you fork a capability from a scenario you care about.

The collaboration isn't a black box either. Agents work in files on disk; Pneuma renders the workspace as live, domain-native views — decks, documents, boards, timelines — and people enter the loop through direct edits or structured suggestions, without breaking the agent's flow. Backends: Claude Code, Codex and Kimi Code.

```bash
bunx pneuma-skills slide --workspace ./my-first-pneuma-slide
```

#### [pneuma-base](https://github.com/pandazki/pneuma-base)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/base-dark.svg">
  <img alt="An illustrative run of pneuma-base: sessions run by time in lanes for you, claude-code and pneuma-skills, while the library below holds the same work by artifact, above a row of plugins that are on or off. A pneuma-skills slide session makes a deck from an imported report. Claude-code writes a plugin, marks, and asks to enable it; once you do, its rule is written into PNEUMA-BASE.md. You open the deck, its provenance leads back to the session that made it, and you resume that session from the deck. A later session reads the rules and leaves a mark on the deck." src="assets/base-light.svg" width="100%">
</picture>

A persistent space for agents — what an agent makes today has two places to go: a context that vanishes when the session ends, or whichever project folder it happened to work in. The next session, or a different agent, can't tell what was made before or where it went.

Pneuma Base gives agents a library of their own: an ordinary folder that describes itself. Sessions record work by time; the library records the same work by what it produced, so every artifact leads back to the task that made it: what it was for, which agent made it, what it was based on. The library keeps only deterministic records and leaves management to plugins. Provenance, versions, sync and deploy are each a plugin that writes its rules into the folder's self-description, and agents follow what they read there; an agent can write a new plugin to define its own way of managing things, and the owner chooses which ones are on.

A deck made in Pneuma Skills, for example, can be collected into the library together with the session that made it. Weeks later, starting from that deck, you can see which project and session it came from, and reopen that session to keep editing.

#### [pneuma-knowledge-compiler](https://github.com/pandazki/pneuma-knowledge-compiler)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pkc-dark.svg">
  <img alt="An illustrative run of pneuma-knowledge-compiler: meetings, documents, chats, email and agent sessions flow in as sources, compile under a contract into a knowledge library with each claim linked to its source span, and a question comes back with numbered citations." src="assets/pkc-light.svg" width="100%">
</picture>

A compiler for a personal knowledge library — meetings, documents, chats, email and your coding-agent sessions are treated as source and compiled, under a compile contract, into a Git-versioned library. Every claim is anchored to its source span, and four access levels run in parallel (L0 verbatim, L1 lexical, L2 semantic, L3 canonical claims): search it, question it, or call it by voice.

#### [pneuma-space](https://github.com/pandazki/pneuma-space)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/space-dark.svg">
  <img alt="An illustrative view of pneuma-space: one machine holds a large field of small apps, almost all asleep. An agent publishes a directory and a new app appears without an image build; a visitor's request passes the gateway and wakes one app, its capability edges light up, and it goes back to sleep with its data kept. A hung app is stopped and quarantined while its neighbours keep answering." src="assets/space-light.svg" width="100%">
</picture>

A self-hosted home for what agents build — no agent inside, yet designed for the long tail of small, stateful apps that agents write. An app is a directory whose manifest names the infrastructure it needs; publishing is an upload, not a build. The first request wakes it, idleness puts it to sleep, and its data outlives every sleep and release. A hung app is quarantined while its neighbours keep answering.

#### pneuma-craft · pneuma-framework

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img alt="Two lanes: pneuma-craft grows a tree of variants and picks one into a timeline; pneuma-framework passes a change through gates to publish, with rollback." src="assets/stack-light.svg" width="100%">
</picture>

- **[pneuma-craft](https://github.com/pandazki/pneuma-craft)** · The domain kernel for human–AI creation — generative work yields a tree of variants, not an edit history. Provenance is a first-class primitive, and humans and agents act through the same event-sourced command interface.
- **[pneuma-framework](https://github.com/pandazki/pneuma-framework)** · A governance layer for AI-native creation tools — "the agent said so" is not done. The framework owns the sequencing and gates of the change loop (verify, approve, publish, rollback), fail-closed; every effect stays with the host.

### Agent Harness

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/omne-dark.svg">
  <img alt="An illustrative run of omne-harness-lite: session, agent, model and tool runtimes each have their own lifecycle; the agent's execution process is killed mid-run while the session, the in-flight model call and the journal survive; a new process reads the journal, reclaims the original responsibility, re-attaches to the same model call through its original reference, and finishes at the single terminal commit point." src="assets/omne-light.svg" width="100%">
</picture>

**[omne-harness-lite](https://github.com/nemori-ai/omne-harness-lite)** · An agent harness on a Cordis kernel, built for long-running work — processes die; the work shouldn't. The agent runtime is decoupled from persisted state: kill the execution process mid-run and a new one reclaims the original responsibility from the journal. A pending model call resumes through its original reference instead of being re-issued, waiting work is reconciled against the original operation on wake, and an unknown outcome stays unknown. Capabilities evolve at runtime, tenant isolation holds from day one, and every step is observable. Currently in 0.0.0 → 0.1.0 development.

### Memory and attention

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/memory-dark.svg">
  <img alt="Nemori's memory pipeline: a conversation is cut into episodes at topic shifts, episodes condense into semantic knowledge, and a predict and calibrate loop folds new facts back in." src="assets/memory-light.svg" width="100%">
</picture>

**[Nemori](https://github.com/nemori-ai/nemori)** ([paper](https://arxiv.org/abs/2508.03341)) · Self-organising long-term memory for agents. What should the unit of memory be? Nemori's answer is the human episode: it segments dialogue along event boundaries, then uses predict–calibrate to distil new knowledge from the gap between expectation and reality.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/fold-dark.svg">
  <img alt="An illustrative pass of fold-skill: inputs from several channels become one uniform form, an agent assigns each item a tier, shares fill a fixed budget of 64 and lower items yield when something more important arrives, a person's note is acknowledged on the next pass, and the same state is rendered in several forms side by side." src="assets/fold-light.svg" width="100%">
</picture>

**[fold-skill](https://github.com/nemori-ai/fold-skill)** · Attention, maintained by an agent — when someone comes back after time away, what should they see first? Inputs from many channels become one uniform form; an agent estimates and trades them off in context, keeping a structured state under an attention budget. One state, twelve forms of expression.

### Agent infrastructure

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/plexus-dark.svg">
  <img alt="An illustrative run of plexus: local apps are sliced into capability facets with read, write and execute verbs behind one self-describing endpoint; an agent discovers and calls them, a read flows on a standing grant, a write waits for the owner's approval, a call outside the agent's subset bounces, a grant is revoked, and every step lands in the grants ledger and the audit log." src="assets/plexus-light.svg" width="100%">
</picture>

**[plexus](https://github.com/nemori-ai/plexus)** · An agent-native, self-describing gateway for local capabilities — exposes the software on your machine as semantic facets, and makes authorization and audit domain primitives.

- **[cc-master](https://github.com/nemori-ai/cc-master)** · An orchestration layer for long-horizon work — promotes a coding-agent session to project lead: the task graph survives context resets, thousands of schedule simulations estimate the ship date, and decisions come back to you only when they need your judgment.
- **[Advanced Agentic Dev Patterns](https://panqiwei.github.io/advanced-agentic-dev-patterns/en/)** · A book on agentic systems engineering · co-author: [@panqiwei](https://github.com/PanQiWei)
- **[code-journal](https://github.com/pandazki/code-journal)** · A local almanac of human–agent programming — rebuilds what actually happened from session transcripts, and finds the moments where the human, not the agent, set the direction.

### Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/momentum-dark.svg">
  <img alt="Contributions per month since 2024, low through 2025 and rising through 2026, and where the last twelve months of public commits went, led by pneuma-skills and pneuma-framework." src="assets/momentum-light.svg" width="100%">
</picture>

<sub>Charts drawn by <a href="scripts/render.mjs"><code>scripts/render.mjs</code></a> from GitHub data, refreshed weekly by <a href=".github/workflows/refresh.yml">a workflow</a>.</sub>
