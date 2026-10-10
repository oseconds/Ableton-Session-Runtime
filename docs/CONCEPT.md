# Concept

**Ableton Session Runtime** is a proposed **programmable musical object system for Ableton Live**.

It is not a second sound engine, a generic collection of DAW automation commands, or a Strudel-only MIDI exporter.

Its aim is to let people, code, and software agents work with the **same persistent musical objects** while Ableton Live handles clip execution, launch quantization, devices, and audio.

> Music is defined as composable objects, materialized as editable Live clips, and performed through Ableton's native Session engine.

**Project maturity:** concept and investigation. None of the full end-to-end flows described here should be interpreted as implemented functionality yet.

## Motivation

Typical external live-coding setups can have a split between pattern logic, clocks, sound engines, and DAW recording. A baked MIDI export solves editability but often treats each export as a disposable final result. Many DAW automation integrations expose a large number of low-level actions without a shared vocabulary for *musical structure*.

The proposed alternative is to treat the DAW Session as both **performer and reusable musical workspace**:

- Write or generate a pattern.
- Evaluate it into a native MIDI clip.
- Prepare the clip in a free Session slot while the current music continues.
- Launch it on Live's quantized boundary.
- Keep prior clips, edit them manually, reuse them as sources, or compose new clips and scenes from them.

The pattern source and the edited Live MIDI are both valuable. Neither automatically invalidates the other.

## Five design principles

### 1. Music as Objects

Patterns, MIDI snapshots, control definitions, clip instances, scene compositions, and eventually transition rules have explicit identities and references.

Objects can be **named, inspected, transformed, composed, versioned, and re-used**. A name is a human alias; internal identity cannot depend exclusively on the visible Live clip name.

### 2. Session as Runtime

Ableton remains responsible for **native playback, launch scheduling, instruments, effects, and saved project material**.

The external runtime manages *what to prepare* and *which clip or scene to queue*, not the timing of every MIDI note or audio sample.

A quantized Session launch is the default unit of a musical transition. When preparation is late, the running music can continue. 'Prepare' and 'Launch' are separate operations.

### 3. Bidirectional Musical Workflow

A musical definition may generate multiple independent instances. A Live instance may be edited without rewriting its original definition.

A Live-edited clip is readable as MIDI material, and can become an input to further composition. This is **not** a promise to reconstruct the original Strudel syntax from MIDI.

### 4. Human–Agent Symmetry

A musician using a code editor and an MCP-connected agent operate on the **same registry and higher-level musical commands**.

Agents may propose, prepare, compose, inspect, and—when permitted—launch. This differs from making the DAW itself into an agent-exclusive automation target.

The performance policy must make automatic actions visible, cancellable, and bounded.

### 5. Engine Independence

Strudel is a practical first **pattern frontend/backend**, not the identity of the project.

Later adapters may provide MIDI imports, custom algorithms, Tidal-style pattern transformations, OSC, control signals, or agent-authored definitions without changing the core object model.

## Musical object vocabulary

| Term | Meaning |
| --- | --- |
| **Definition** | Reproducible source/recipe that describes musical intent |
| **Instance** | Concrete Live artifact created or imported from a source |
| **Pattern** | Note/event-generating musical logic |
| **Control** | Parameter/envelope/macro movement that can be composed or routed |
| **Composition** | Named recipe referring to multiple objects |
| **Scene** | Cross-track composition projected into a Live Session row |
| **Projection** | Materialization of a definition/composition into native Live artifacts |
| **Launch** | Quantized request for Live to perform a prepared clip or scene |

Definition and Instance are **not synonyms**. A composition may reference a definition, an instance snapshot, or another composition; the difference should be explicit.

## A deliberately non-destructive session

~~~text
Pattern A ── materialize ──> Clip A (retained)
Pattern B ── materialize ──> Clip B (retained, launched)
Clip A + Clip B ──────────> Clip C (new)
Scene A + Scene B ────────> Scene C (new)
Control X + Clip C ───────> Clip D (if supported by an envelope backend)
~~~

The normal operation is **create and preserve**. Overwriting or deleting existing clips requires a separate, explicit action.

## Control composition: two modes

**Merge:** combine MIDI notes and envelope data in a new Live clip. This depends on which envelope operations are actually accessible through the installed Ableton interfaces.

**Layer:** play or process a control object separately through Rack Macro/M4L/other parameter routing. Layer mode may require a separate track or bridge since Live does not play two Session clips simultaneously on the same track.

The abstract Control object should survive even if an automation-envelope backend is unavailable.

## Relationship to agentic music

Agent integration is a first-class interface to the same system, not a separate musical engine.

- **Compositional latency** is allowed: an agent may need seconds to devise a variation.
- **Musical timing** remains Live's responsibility after a prepared launch has been requested.
- **Permission** is explicit: agents may be limited to observe, propose, prepare, or perform.
- **Safety** is structural: non-destructive default, preview/diff/snapshots, scoped track/scene selection, and a reliable way to stop agent-driven launches.

## What this project is not

- Not a replacement for Ableton Live, Max/MSP, SuperCollider, or their DSP capabilities.
- Not required to stream every Strudel event into Live in real time.
- Not a guarantee that any arbitrary infinite/stateful pattern has a lossless finite MIDI representation.
- Not a promise that every Live UI feature is accessible through the public SDK or Max for Live LOM.
- Not an 'AI music generator' product centered on a specific model.

## Definition of early success

A person can write a small pattern, create an editable native Session clip, quantized-launch it while preserving the previous clip, and then reference two retained clips to create a third—all without manual MIDI note entry.

An agent should eventually be able to perform **those same high-level operations** through MCP, with explicit execution permissions.

## Related projects and origins

- [Original Strudel/Ableton concept](https://github.com/oseconds/strudel-ableton-extension)
- [Control Signal Graph for Ableton](https://github.com/oseconds/Control-Signal-Graph-For-Ableton)
- [Strudelton: comparable Extensions SDK prototype](https://github.com/bfollington/strudelton)
- [October 10 concept formation log](../devlog/2026-10-10-concept-evolution.md)

See [Architecture](ARCHITECTURE.md) for the proposed boundaries and [Roadmap](ROADMAP.md) for validation milestones.
