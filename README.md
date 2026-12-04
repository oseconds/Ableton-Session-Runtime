# Ableton Session Runtime

**A programmable musical object system for Ableton Live.**

*Co-developed by [oseconds](https://github.com/oseconds) and ChatGPT (OpenAI, AI co-developer).*

> **Status:** Early concept and architecture research. No working integration or production-ready release is claimed.

Music is defined as **composable objects**, materialized as **editable Live clips**, and performed through **Ableton's native Session engine**.

The project explores an environment where patterns, MIDI clips, control signals, and scenes are named, persistent musical objects. Instead of exporting disposable MIDI, it preserves source definitions and Live-edited instances so both can be referenced, transformed, and composed again.

## Core philosophy

**Music as Objects.** Define, reference, version, transform and compose reusable musical material. Source definitions are distinct from the concrete clips generated in Live.

**Session as Runtime.** Prepare new clips/scenes without interrupting playback, then ask Live to launch them using native quantization. Live owns timing, instruments and audio.

**Bidirectional Composition.** Generate clips from code, edit them directly in Live, and reuse those edits to create new patterns, clips and scenes. Source definitions and Live instances coexist without forcing one to overwrite the other.

## Intended workflow

~~~text
Code Editor / Existing Live Clips
          │
  Named Musical Objects
  Pattern · Clip · Control · Scene
          │
    Evaluate / Compose
          │
 Prepare new Live Clip/Scene
          │
  Quantized Session Launch
          │
   Live Playback / Editing
          │
     Reuse as new input
~~~

For example: create Clip A; keep it while Clip B is prepared and quantized-launched; later create Clip C by composing retained A and B. All clips remain editable as native Live MIDI.

## Proposed technical approach

- **Pattern backend:** Strudel first, but not a core dependency of the object model.
- **Extension layer:** Ableton Extensions SDK for managing native Session artifacts.
- **Launch bridge:** Max for Live only when required for documented Live Object Model operations.
- **Control layer:** reusable envelope/macro definitions, with Merge/Layer backends to be validated.
- **Optional integrations:** MCP, OSC, controllers and other external clients may use the same object operations later. They are not prerequisites for the core workflow.

**Not yet proven:** ongoing communication from an open SDK WebView to the extension host, native quantized launching through the chosen bridge, automation-envelope writing, and durable object↔clip reconciliation. See the research matrix before treating these as supported features.

The core project is intended to stand on its own as a musician-facing environment. Agent friendliness is a useful consequence of a clear object model and command API, **not its primary purpose**.

## Documentation

| Document | Purpose |
| --- | --- |
| [Documentation index](docs/INDEX.md) | Document map and maintenance rules |
| [Concept](docs/CONCEPT.md) | Philosophy, scope and object vocabulary |
| [Architecture](docs/ARCHITECTURE.md) | Registry, composition, preparation and Live integration |
| [Roadmap](docs/ROADMAP.md) | Milestones and proof-of-concept acceptance criteria |
| [SDK research](docs/research/sdk-capabilities.md) | Official sources, implementation references and open tests |
| [Clip metadata and Set persistence](docs/research/clip-metadata-persistence.md) | Exploring clip names, M4L pattr and persistent mappings |
| [Development log — 2026-10-10](devlog/2026-10-10-concept-evolution.md) | Chronological record of the original discussion and design evolution |
| [Development log — 2026-12-04](devlog/2026-12-04-related-projects-and-metadata.md) | Related projects and the evolution of metadata/persistence ideas |
| [Architecture decisions](docs/decisions/) | Why major design choices were made |

**Docs describe the latest intended design; the devlog preserves the history.** Technical claims that depend on the Ableton SDK beta are labeled with evidence and verification status.

## Development credits

- **[oseconds](https://github.com/oseconds)** — Creator, creative direction, architecture, implementation and musical workflow.
- **ChatGPT (OpenAI)** — AI co-developer: architecture exploration, technical research, design discussion, documentation, and implementation assistance.

## Origins and related work

- [Previous Strudel/Ableton integration concept](https://github.com/oseconds/strudel-ableton-extension)
- [Control Signal Graph for Ableton](https://github.com/oseconds/Control-Signal-Graph-For-Ableton)
- [Strudelton reference project](https://github.com/bfollington/strudelton)

This is an independent experimental project, **not affiliated with or endorsed by Ableton AG**. Ableton and Live are trademarks of their respective owner.
