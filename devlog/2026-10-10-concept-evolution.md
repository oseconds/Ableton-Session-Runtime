# Development Log — 2026-10-10

**Stage:** Concept formation and technical investigation  
**Theme:** From Strudel-to-MIDI integration to a programmable Ableton Session environment  
**Legend:** **Observed** = backed by inspected source/documentation; **Proposed** = design direction; **Unverified** = needs a working Live prototype.

This is a chronological record of how the idea developed on October 10, 2026. It intentionally preserves earlier approaches and open questions rather than rewriting history as if the current architecture had been obvious from the start.

---

## 01 — Initial problem: pattern languages and Ableton are disconnected

The discussion began with a practical live-performance setup involving turntables, Serato, TidalCycles, Strudel, and Ableton Live.

The motivating question was whether a live-coding language could use **Ableton as its musical execution and sound environment**, avoiding a separate SuperCollider audio engine and complicated clock/OSC/audio-routing workflows.

An earlier exploration of this direction already existed in [oseconds/strudel-ableton-extension](https://github.com/oseconds/strudel-ableton-extension). Its ideas included using Ableton as the master timeline, generating editable MIDI instead of recording rendered audio, and letting AI transform pattern code. We rediscovered this repository later in the discussion.

**Initial working direction:** Strudel pattern logic → Ableton Extensions SDK → native MIDI clips/instruments.

## 02 — Investigating the Extensions SDK UI model

We inspected examples from [federico-pepe/ableton-live-extensions](https://github.com/federico-pepe/ableton-live-extensions).

- **Doom:** The game uses an Extensions SDK modal WebView and a localhost HTTP server serving an HTML/JavaScript application. It is **not** a Max for Live jweb patch. The browser runs a DOSBox/WASM game; this does not imply Ableton receives real-time MIDI.
- **Bird Game:** Animation and audio run in real time *inside the WebView*, but the game records note events in memory. On exit it sends the accumulated MIDI description back through the modal response mechanism, and the extension writes a Live MIDI clip afterward.

**Observed:** A native SDK modal can host substantial JavaScript UI.  
**Unverified:** A page hosted from the extension's localhost server can POST an evaluated pattern while the dialog stays open, and that request can safely trigger SDK clip edits. The UI may still be modal relative to the main Live interface.

## 03 — Simplifying the timing problem

Rather than scheduling every Strudel event in real time, we proposed:

1. Write/edit Strudel code in a WebView.
2. Press Ctrl+Enter to evaluate an explicit window of the pattern.
3. Convert the result to MIDI notes.
4. Write a Live MIDI clip.
5. Let Live play and loop the clip using its own transport and instruments.

This dramatically reduces the amount of real-time communication required. Timing and audio no longer need to cross the WebView–host boundary on every note.

**Important semantic limitation:** Baking arbitrary probabilistic Strudel operations into fixed note data is not the same as preserving the source pattern's random process. Native Live Note Chance can preserve *per-note playback probability distributions* for supported controls, but not necessarily seeded cross-cycle dependencies, conditional logic, or exact Strudel outcomes.

## 04 — Existing reference: Strudelton

We inspected [bfollington/strudelton](https://github.com/bfollington/strudelton), especially its [proposal](https://github.com/bfollington/strudelton/blob/main/PROPOSAL.md), [findings](https://github.com/bfollington/strudelton/blob/main/FINDINGS.md), and [baking code](https://github.com/bfollington/strudelton/blob/main/src/bake.mjs).

**Observed in the repository:**

- An Ableton Extension hosts a Strudel editor and bakes pattern events into native MIDI clips.
- Strudel evaluation is moved into the WebView to avoid limitations encountered in the extension host.
- The existing editor typically returns its result when its modal closes.
- A custom probability control maps to Live MIDI Note Chance.
- The author's original ambition was a continually refreshed, cycle-by-cycle 'living MIDI clip'; they documented SDK transport visibility and runtime restrictions as blockers.

Our scope differs: **compiling a complete pattern and launching a prepared clip** is useful even without continual cycle-by-cycle rewriting.

## 05 — Key turn: do not modify the currently playing clip

We first considered replacing notes in a playing clip on Ctrl+Enter, possibly at the next 1-beat/1-bar/4-bar boundary.

Then the architecture improved:

> Prepare a *new* clip, and ask Live to launch it with native launch quantization.

This moves the scheduling responsibility to Live itself:

~~~text
Ctrl+Enter
  → evaluate pattern
  → create new Session MIDI clip
  → populate notes
  → queue Clip/Scene Launch
  → Live performs the switch at a quantized boundary
~~~

**Design decision:** Prefer staged creation + quantized launch over live editing of a playing clip.

The public Max for Live Live Object Model supports ClipSlot and Scene launching. Whether the current Extensions SDK can perform every operation without a narrow M4L bridge remains to be verified.

**Subtlety:** Launch quantization means a launch boundary, **not necessarily the end of the currently playing clip's own loop**. 'Next bar' and 'next clip-loop boundary' must be separate execution policies if both are offered.

## 06 — Second key turn: generated clips are retained as material

At first, two clips seemed like a rotating A/B buffer. We abandoned the idea of limiting the system to two disposable buffers.

Instead, each evaluated pattern can become a **persistent Session clip**:

- Generate A and launch it.
- Generate B and quantized-launch it; keep A.
- Re-launch either later.
- Read A and B as musical inputs.
- Build a new clip C from A+B.

This makes Session View both a performance environment and a **library of reusable musical material**.

Native MIDI edits made by the human are part of the workflow, not merely deviations from 'source code'. A modified clip may be snapshotted and referenced without requiring perfect MIDI-to-Strudel reverse compilation.

## 07 — Named musical objects

A stronger concept emerged: reference a pattern by name, similar in spirit to SuperCollider's named pattern abstractions (Pdef) rather than only a synth definition.

Proposed first-class object kinds:

- **PatternDefinition:** source language, source code, evaluation settings, identity and revision.
- **ControlDefinition:** parameter curves, modulation/macro intent, independent rhythmic length.
- **ClipInstance:** actual generated/imported Live clip and its MIDI/control snapshot.
- **Composition:** a recipe referencing other definitions or instances.
- **SceneDefinition/SceneInstance:** named cross-track arrangements and their Live projection.

Names are readable aliases; internal IDs/revisions must remain stable when names change or instances are duplicated.

**Design decision:** Keep **Definition** (reproducible musical rule) separate from **Instance** (editable Live artifact).

## 08 — Scene composition across tracks

The idea expanded beyond one track. A scene can select clips originating from *different* existing scenes:

~~~text
Scene A: drums.A | bass.A | synth.A
Scene B: drums.B | bass.B | synth.B
Scene C: drums.B | bass.A | synth.B
~~~

The third scene is a new named composition, not a destructive rewrite of A or B.

Ableton Session View has particular semantics: only one Session clip per track plays at a time. Simultaneous patterns on one track therefore require a merged clip, an additional track, or another explicitly designed layer.

## 09 — Parameter/control objects, dummy clips and unlinked envelopes

We discussed treating **control information as independently reusable material**:

- A MIDI-note object and a filter-curve object could be combined into a new clip.
- An envelope may loop independently of the notes (Live's unlinked envelope concept).
- Note-free 'dummy clips' can carry automation/modulation in relevant Live workflows.
- Alternatively, a **Layer** can drive Rack Macros/M4L parameter mappings from separate control logic.

Two execution modes were proposed:

- **Merge:** materialize notes + supported parameter envelope(s) in one Live clip.
- **Layer:** execute a control object separately and route to Macro/M4L mappings.

**Unverified:** Public SDK/M4L access for *creating and editing* arbitrary clip automation envelopes and their unlinked loop parameters. Live UI capability does not automatically imply public API support. An experimental Python Remote Script may expose additional functions, but that does not establish supported SDK behavior.

## 10 — Follow Actions: optional, not a core dependency

Native Clip/Scene Follow Actions were investigated. Public Live Object Model control of their full native configuration appears limited; some third-party Python Remote Scripts advertise access that requires verification.

The discussion concluded that Follow Actions do not need to define the architecture. A named transition/launch rule in the editor can provide richer semantics when needed:

~~~text
after an explicit condition → choose named destination → prepare → quantized launch
~~~

A custom agent/controller scheduling policy must distinguish musical-time guarantees from approximate external timers. Use Live's own native launching wherever possible.

**Design direction:** Treat transitions as an optional higher-level object, not a blocker for the first prototype.

## 11 — Agent collaboration becomes a native design goal

The discussion moved from ordinary 'DAW MCP automation' to collaborative live performance.

Rather than exposing hundreds of granular DAW operations as the primary language, expose musical operations such as:

~~~text
define_pattern → inspect → transform → compose_clip → compose_scene
            → prepare → launch → observe
~~~

The same object registry should be readable and writable by:

- a human code editor;
- an MCP-connected agent;
- other eventual adapters (OSC, controllers, visual systems).

The agent can prepare material asynchronously relative to musical time, while Live queues a quantized launch once it is ready. It can also launch autonomously **if explicitly allowed by the performance policy**.

**Design decision:** Separate **prepare/build** from **launch/perform**; do not require a human to be the only launcher.

Failure behavior matters: if generation is slow, crashes, or misses the desired boundary, the current clip should continue playing unless a deliberate stop was requested.

## 12 — Name and project scope

The name **Ableton Session Runtime** was chosen and [the new repository](https://github.com/oseconds/Ableton-Session-Runtime) was created.

Proposed tagline:

> A programmable musical object system for Ableton Live.

Principles:

1. **Music as Objects** — identifiable, composable, versioned musical material.
2. **Session as Runtime** — Ableton provides instruments, playback, quantization and performance state.
3. **Human–Agent Collaboration** — shared musical operations, not separate human/agent control models.
4. **Bidirectional Workflow** — definitions produce clips; Live-edited clips can be reused as inputs.
5. **Backend Independence** — Strudel is a first pattern backend, not the system's identity.

An important prior influence is [oseconds/Control-Signal-Graph-For-Ableton](https://github.com/oseconds/Control-Signal-Graph-For-Ableton), which independently proposed reusable control-signal abstractions. This project should **not** silently merge the two codebases or conflate their scopes; future integration is a separate design choice.

## 13 — Current architecture hypothesis

~~~text
Human Editor / Agent MCP / Other Adapters
                     │
        Musical Object Registry
       (definitions + instances)
                     │
          Composition Engine
                     │
       Evaluate / Materialize
                     │
    Extension SDK (clip operations)
                     │
    Optional M4L Launch/Control Bridge
                     │
     Ableton Live Session Runtime
 (clips, scenes, launch quantization, DSP)
~~~

No audio-rate or per-note agent/MCP scheduling is required for the initial workflow.

## 14 — Validation agenda, in order

1. **Modal communication:** Can the WebView POST to a localhost endpoint while staying open, and can the receiving extension edit the Live Set?
2. **Clip creation:** Can a prepared MIDI clip be generated in an unused Session slot while another clip is playing?
3. **Quantized launch:** Can SDK alone launch it, or does an M4L bridge need to invoke ClipSlot.fire()/Scene.fire()? Confirm Global Quantization behavior empirically.
4. **Instance retention:** Can the system store source metadata, resolve stable references, and preserve hand-edited MIDI snapshots?
5. **Composition:** Can two existing clips be read and merged/concatenated into a third with correct length, velocity and probability?
6. **Session scene generation:** Can clips from different scenes be safely composed into a new scene?
7. **Control data:** Which envelope and macro operations are accessible through supported APIs, versus only experimental paths?
8. **Recovery:** Does project reopening reconstruct registry bindings, and how are deleted/renamed/copied clips handled?
9. **Agent safety:** Can an MCP client prepare and launch without destructive side effects, and can automatic launch be disabled instantly?

## 15 — Boundaries and open questions

- Ableton SDK 1.0 beta/Live Beta details may change. All implementation-dependent claims need version-stamped validation.
- Strudel patterns can be infinite/stateful; materializing them requires an explicit horizon and a policy for loop-period and random semantics.
- Treat an editor-side JS object named 'clip' distinctly from a real Live clip instance.
- Define an undo/recovery path for agent-created slots and scenes.
- Do not assume that native Note Chance perfectly reproduces Strudel's probabilistic operators.
- Avoid claiming the project is a full DAW, DSP engine or deterministic real-time event scheduler.

---

## Immediate next step

Build a **minimal vertical slice**: WebView Ctrl+Enter → evaluate simple Strudel notes → create a *new* Live Session clip → quantized launch → keep both original and generated clips. Validate this before building a complex object DSL, control-envelope engine or autonomous agent loop.

For the current intended design, see [Concept](../docs/CONCEPT.md), [Architecture](../docs/ARCHITECTURE.md), [Research](../docs/research/sdk-capabilities.md), and [Roadmap](../docs/ROADMAP.md).
