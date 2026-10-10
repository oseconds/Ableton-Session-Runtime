# Roadmap

**Status:** proposed milestones — no implementation milestone is claimed complete.

The goal is to reach a **small, usable vertical slice** before building the full object registry, control graph, or MCP server.

## P0 — Validate the Ableton integration boundary

**Goal:** establish the shortest reliable code → Live MIDI clip → Session launch path.

- [ ] Record exact Live 12.4.5 Beta and Extensions SDK versions.
- [ ] Launch an SDK WebView with a minimal editor.
- [ ] Test localhost POST from an open modal into the Extension host.
- [ ] Create a new empty MIDI clip slot and write a handful of notes.
- [ ] Quantized-launch the prepared clip using SDK if possible, otherwise a thin M4L bridge.
- [ ] Verify previous clip retention and launch timing at several Global Quantization settings.
- [ ] Record reproducible results, errors and fallback architecture in a dated devlog.

**Exit criterion:** Ctrl+Enter prepares Clip B while Clip A plays; Live performs the queued quantized transition; Clip A remains reusable.

**Risk gate:** if a modal WebView prevents practical live editing, investigate a non-modal/standalone editor while retaining a common object API.

## P1 — Reusable musical clips

**Goal:** stop treating generated clips as disposable exports.

- [ ] Stable application-side definition/instance identities.
- [ ] First-class named PatternDefinition and MIDI ClipInstance.
- [ ] Bounded Strudel evaluation with explicit bars/cycles/seed policy.
- [ ] Preserve Live-native MIDI note attributes where available.
- [ ] Read existing Live clip notes as a new snapshot object.
- [ ] Non-destructive Stack and Concat operations that create new clip instances.
- [ ] Detect occupied slots and avoid unintended overwrites.
- [ ] Save/reopen and relink registry objects to Live artifacts.

**Exit criterion:** generate A; generate B; edit A by hand; snapshot A; create C from selected A+B inputs without modifying A or B.

## P2 — Programmable Session composition

**Goal:** create coherent musical structures across multiple tracks.

- [ ] Name/reuse scene definitions.
- [ ] Compose a new scene from clips in different source scenes.
- [ ] Explicit empty-slot/stop-button handling.
- [ ] Prepare scene without launch; launch by native Session quantization.
- [ ] Inspect launch request/triggered/playing state.
- [ ] Maintain a clear human-visible history of generated scenes.

**Exit criterion:** create Scene C from Scene A's Bass and Scene B's Drums/Synth, then quantized-launch C without destructive modification of A or B.

## P3 — Parameter and control objects

**Goal:** make parameter movement composable musical material.

- [ ] Define independent ControlDefinition (curve, length, target, value domain).
- [ ] Prototype a Layer backend using Macro/M4L routing.
- [ ] Investigate the native envelope read/write surface in supported APIs.
- [ ] Try Merge into one new clip *only where envelope support is verified*.
- [ ] Verify unlinked length and envelope preservation in duplicated clips.
- [ ] Define controlled fallback if a target is unavailable.

**Exit criterion:** reuse one defined control motion with more than one note clip, without rewriting either source definition.

## P4 — Shared MCP / agent interface

**Goal:** expose the *same* commands humans use, rather than a parallel DAW automation model.

- [ ] MCP tools for inspect, define, transform, compose, prepare, launch and observe.
- [ ] Permissions for observe / compose / prepare / perform.
- [ ] Dry-run, diff, revision preconditions and operation history.
- [ ] Cancellation and disable-agent-launch control.
- [ ] Multi-agent conflict handling on named objects.
- [ ] Demonstrate 'agent composes next scene, prepares it, then Live quantized-launches it'.

**Exit criterion:** a human and an agent can alternate creating and launching named musical structures in one running Live Session without breaking transport timing.

## P5 — Optional research tracks

Not on the critical path:

- Alternative pattern backends (Tidal-inspired representations, custom DSL, MIDI import).
- Agent-assisted pattern interpretation and similarity retrieval.
- Higher-order transition/follow-action rules.
- OSC, TouchDesigner or external visual/control integration.
- Richer graph visualizations.
- Reuse of ideas from Control Signal Graph / Signal Rack.

## Implementation order

~~~text
P0  WebView ↔ Extension ↔ New MIDI Clip ↔ Quantized Launch
 ↓
P1  Named Objects + Snapshot + Clip Composition
 ↓
P2  Scene Composition
 ↓
P3  Control Objects / Envelope or Macro Backend
 ↓
P4  MCP and Shared Agent Performance Interface
~~~

## Definition of done for each milestone

- **Demonstration:** reproducible in the target Live beta.
- **Evidence:** tests/logs captured in dated devlog entries.
- **Documentation:** update Architecture and the technical research matrix with actual findings.
- **Safety:** no accidental overwrites of an existing clip/scene by default.
- **Failure behavior:** current music keeps playing if preparation or agent reasoning fails.
- **Portability:** distinguish an SDK beta-specific implementation detail from the backend-agnostic object model.

See [Concept](CONCEPT.md), [Architecture](ARCHITECTURE.md), and [SDK research](research/sdk-capabilities.md).
