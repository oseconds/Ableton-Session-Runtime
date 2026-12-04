# Roadmap

**Status:** proposed milestones — no implementation milestone is claimed complete.

The goal is to reach a **small, usable musician-facing vertical slice** before expanding to full object composition, control backends, or optional external interfaces.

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
- [ ] Evaluate a small clip-name token plus a **Set-embedded M4L registry** against an external JSON fallback (tests M01–M05 in [metadata research](research/clip-metadata-persistence.md)); do not make the P0 proof depend on this.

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

## P4 — Musician-facing performance workflow

**Goal:** make the core runtime practical for composition and live performance without external automation.

- [ ] Clear editor workflow for define → evaluate → prepare → launch.
- [ ] Inspect available patterns, clip instances, controls and scenes by name.
- [ ] Preview prepared changes and expose source/instance differences.
- [ ] Navigate and relaunch retained clips/scenes without losing edits.
- [ ] Review history, resolve broken bindings and recover from failed operations.
- [ ] Verify ordinary editing and launching stays usable throughout playback.

**Exit criterion:** a musician can compose, prepare, quantized-launch and revise a growing Live Session using the editor and native Live workflow alone.

## P5 — Optional integrations and research

Not on the critical path:

- MCP interface for inspecting, composing, preparing and authorized launching.
- OSC, MIDI controllers, TouchDesigner or external visual/control integration.
- Alternative pattern backends (Tidal-inspired representations, custom DSL, MIDI import).
- Higher-order transition/follow-action rules.
- Richer graph visualizations.
- Reuse of ideas from Control Signal Graph / Signal Rack.
- Agent-assisted pattern variations and autonomous performance, when explicitly enabled.

## Research backlog — not committed milestones

The [Live 13 Musical Object Possibilities](research/live-13-musical-object-possibilities.md) document records potential native Step Sequencer and return-track Envelope Clip projections, Capture Automation as reusable control material, nonlinear Macro Mapping Curves, and Live 12/13 metadata persistence comparisons.

These are **ideas and verification experiments**, not new deliverables or P0 blockers. In particular, do not assume the Extensions SDK can create/read native Step Sequencer rows or programmatically write return-track Envelope Clips. Promote an item to P1–P4 only after the relevant API and musical benefit are demonstrated in Live.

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
P4  Musician-facing Performance Workflow

P5  Optional MCP / OSC / Other Interfaces (independent extension)
~~~

## Definition of done for each milestone

- **Demonstration:** reproducible in the target Live beta.
- **Evidence:** tests/logs captured in dated devlog entries.
- **Documentation:** update Architecture, technical research and [metadata/persistence research](research/clip-metadata-persistence.md) with actual findings.
- **Safety:** no accidental overwrites of an existing clip/scene by default.
- **Failure behavior:** current music keeps playing if preparation or editing fails.
- **Portability:** distinguish an SDK beta-specific implementation detail from the backend-agnostic object model.

See [Concept](CONCEPT.md), [Architecture](ARCHITECTURE.md), and [SDK research](research/sdk-capabilities.md).
