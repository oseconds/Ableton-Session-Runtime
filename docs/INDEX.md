# Documentation Index

The documentation is organized by **purpose**, not by implementation language.

## Current reference documents

| Document | Role | Update policy |
| --- | --- | --- |
| [Concept](CONCEPT.md) | Stable vision, philosophy, vocabulary, non-goals | Update when product philosophy changes |
| [Architecture](ARCHITECTURE.md) | Current proposed boundaries, data model, workflows | Maintain as the **latest design** |
| [Roadmap](ROADMAP.md) | Milestones, acceptance criteria, priorities | Revise as experiments succeed or fail |
| [SDK Capabilities](research/sdk-capabilities.md) | Official references, unknowns and explicit test plan | Mark verified results **with version/evidence** |
| [Clip Metadata & Persistence](research/clip-metadata-persistence.md) | Clip names, Info Text, pattr/pattrstorage, persistent mapping, Set-embedded registry | Research with explicit pass/fail tests before adopting an approach |
| [Live 13 Musical Object Possibilities](research/live-13-musical-object-possibilities.md) | New native clip types, control gestures, Rack curves, and architectural hypotheses | **Exploration only**; no roadmap commitment without experiments |
| [ADR 0001](decisions/0001-musical-objects-and-instances.md) | Definitions and instances stay distinct | Retain decision history; supersede with new ADR |
| [ADR 0002](decisions/0002-prepare-then-quantized-launch.md) | Build artifacts first, then native quantized launch | Retain decision history; supersede with new ADR |

## Historical notes

- [2026-10-10 — Concept Evolution](../devlog/2026-10-10-concept-evolution.md)
- [2026-12-04 — Related Projects and Metadata Discovery](../devlog/2026-12-04-related-projects-and-metadata.md)

## How documents are maintained

**README.md** is a short public entry point, linking to the above; do not turn it into a full design diary.

**docs/** describes the **current intended system**. Research records distinguish documented API behavior from assumptions. Design decisions have immutable rationale.

**devlog/** is an **append-only chronological record** of experiments, findings, failures, decisions, and concept evolution. New discoveries get new dated entries rather than rewriting the previous day.

Recommended future log names:

~~~text
devlog/
  2026-10-10-concept-evolution.md
  2026-12-04-related-projects-and-metadata.md
  2026-10-xx-webview-post-test.md
  2026-10-xx-quantized-launch-test.md
~~~

Each experiment entry should record Live/SDK versions, OS, developer vs installed extension mode, expected vs actual result, evidence, and next action.

Once source code exists, add application/package documentation separately under docs/development/ as needed. Do not invent an entire codebase directory hierarchy prematurely.

## Related projects

- [Original Strudel/Ableton concept](https://github.com/oseconds/strudel-ableton-extension)
- [Control Signal Graph for Ableton](https://github.com/oseconds/Control-Signal-Graph-For-Ableton)
- [Strudelton reference implementation](https://github.com/bfollington/strudelton)
