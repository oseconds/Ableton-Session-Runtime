# Architecture (Proposed)

**Status:** design proposal, not an implementation specification. APIs and version assumptions are tracked in [SDK research](research/sdk-capabilities.md).

## System boundaries

~~~text
            ┌────────────────────────────────────────┐
            │ Code Editor / Existing Live Material   │
            └───────────────────┬────────────────────┘
                                │ musical operations
                  ┌─────────────▼─────────────┐
                  │   Musical Object API      │
                  │  IDs / versions / rights  │
                  ├───────────────────────────┤
                  │   Object Registry         │
                  │  Definition + Instance    │
                  ├───────────────────────────┤
                  │   Composition Engine      │
                  │  Transform / Stack / Cat  │
                  ├───────────────────────────┤
                  │  Pattern Evaluation       │
                  │  Strudel first; pluggable │
                  └─────────────┬─────────────┘
                                │ prepared material
                   ┌────────────▼────────────┐
                   │ Live Projection Adapter │
                   │ Extension SDK clip ops  │
                   └────────────┬────────────┘
                                │
                  ┌─────────────▼─────────────┐
                  │ Ableton Live Session View │
                  │ Clips / Scenes / Devices  │
                  │ Quantization / Playback   │
                  └─────────────▲─────────────┘
                                │
                   ┌────────────┴────────────┐
                   │ Optional M4L Bridge     │
                   │ Launch / Live API /     │
                   │ Control mappings        │
                   └─────────────────────────┘
~~~

The **code editor and Live Session workflow are the primary interfaces**. Optional external clients (MCP, OSC, controllers) may call the same application services later without changing the music object model.

## Responsibilities

| Component | Owns | Does not own |
| --- | --- | --- |
| Authoring adapter | Code UI, editor actions | Master object state |
| Pattern backend | Evaluation of bounded pattern window | Audio playback |
| Object registry | Identity, reference resolution, revisions, binding metadata | Native Live clock |
| Composition engine | Recipes, MIDI transformations, scene selection | Audio/DSP |
| Live projection | New clips/scenes, notes, external-binding validation | Source interpretation |
| M4L bridge (if needed) | ClipSlot/Scene launch; parameter-routing access | Pattern grammar |
| Ableton Live | Playback, quantization, instruments, native clip state | Code registry semantics |
| Optional external adapters | Structured access to existing operations | A separate musical core or timing engine |

## Object identity: definition vs instance

A readable name is **not** a durable identifier.

**Proposed shape** (illustrative schema only, not an implemented API):

~~~typescript
type ObjectId = string;
type RevisionId = string;

type Definition = {
  id: ObjectId;
  alias: string;                   // e.g. "bass.a"
  kind: "pattern" | "control" | "composition" | "scene";
  revision: RevisionId;
  source?: {
    language: "strudel" | "midi" | "custom";
    text?: string;
  };
  dependencies: ObjectId[];
  evaluation?: { bars: number; seed?: number };
};

type LiveBinding = {
  objectId: ObjectId;
  definitionRevision?: RevisionId;
  liveSetFingerprint?: string;
  trackId?: string;
  sceneId?: string;
  clipId?: string;
  lastKnownTrackIndex?: number;
  lastKnownSceneIndex?: number;
  snapshotHash?: string;
};

type Instance = {
  id: ObjectId;
  kind: "clip-instance" | "scene-instance";
  source?: { definitionId: ObjectId; revision: RevisionId };
  binding?: LiveBinding;
  snapshot?: { notes?: NoteRecord[]; controls?: ControlRecord[] };
  editedInLive?: boolean | "unknown";
};
~~~

Properties such as track/scene/clip IDs are **aspirational binding fields**; actual identity support must be checked against the SDK/LOM. Indices alone are not stable under track/scene reordering. Do not assume a Live clip exposes a persistent UUID suitable for arbitrary round trips.

Source text and MIDI snapshots can coexist. A human-edited clip may diverge from its source without corrupting the original definition.

## Commands and state transitions

Separate **authoring**, **materialization**, and **performance**.

~~~text
DEFINE ──> EVALUATE ──> PREPARED ──> LAUNCH_QUEUED ──> PLAYING
  │           │             │              │
  │           └─ error      └─ cancel      └─ cancel / failure
  └─ revise / version
~~~

**Illustrative API** (deliberately backend-agnostic):

~~~typescript
definePattern({ name: "bass.a", language: "strudel", source: "..." });
inspect("bass.a");
composeClip({ name: "bass.c", sources: ["bass.a", "bass.b"], op: "stack" });
composeScene({ name: "drop.c", tracks: { drums: "drums.b", bass: "bass.c" } });

const prepared = await prepare("drop.c");
await launch(prepared.id, { quantization: "global" });
~~~

The result of prepare should report created Live bindings, unresolved targets, and warnings. Launch should only accept a successfully prepared, still-valid artifact.

### Why not overwrite playing MIDI?

Incrementally replacing the active clip may introduce audible discontinuities or depend on unavailable transport access. A new Session slot allows an atomic *musical* transition: the new clip is fully populated **before** triggering its launch. This is the default, not a statement that all clip writes are technically atomic.

The existing clip remains in the Live Set.

## Quantization semantics

**Primary default:** launch according to Ableton's **Global Quantization**.

Other explicitly selected launch policies might include 1 Beat, 1 Bar, 4 Bars, immediate, or a future clip-loop-boundary mode.

Be precise:

- 'Global' refers to the current Live global clip-trigger setting.
- The next quantization grid boundary may occur *before* the end of the previously playing clip's loop.
- Native launch is preferable to host-side sleeps/timers for musical precision.
- Host/editor processing latency must not be used as a beat-level clock.
- Launch requests should carry their destination and policy and return whether the request was accepted; actual playback state may need separate observation.

The original source pattern's cycle semantics and a Session clip's loop length are not automatically identical.

## Materialization: bounded pattern evaluation

The Strudel adapter evaluates a **bounded horizon** (e.g. 1 or 4 bars, explicitly defined against tempo/meter/cycles), then emits normalized MIDI data:

~~~typescript
type NoteRecord = {
  pitch: number;
  startBeat: number;
  durationBeats: number;
  velocity: number;
  probability?: number;
  muted?: boolean;
};
~~~

Normalization includes pitch bounds, clipping/rebasing negative times, duration validation, deduplication policy, resolution, and clip-length computation.

**Semantic traps:**

1. Deterministic source randomness and Live Note Chance are different systems.
2. Probability *distribution* may be portable while seeds and correlations are not.
3. Infinite/evolving patterns cannot always be faithfully represented by one finite looping clip.
4. Long-cycle functions may require a longer materialization horizon.
5. Device/audio effects from Strudel should not silently pretend to be portable MIDI note attributes.

Record materialization settings with each instance so a musician or external client can inspect and reproduce what was generated.

## Clip composition

Provide distinct operators, never overload '+' without a defined contract:

- **Stack**: align starts; merge notes; loop-length policy explicit.
- **Concat**: place B after A with beat offsets.
- **Transform**: operate on MIDI snapshots or definitions with backend-specific operations.
- **Slice / Repeat**: named, time-bounded operations.
- **Snapshot**: preserve current Live clip notes as a distinct input object.

For the first prototype, preserve MIDI pitch, velocity, note start/duration, and note probability where available; warn or refuse when unsupported data would be lost.

**Crucial distinction:** composing *source definitions* and composing *already materialized MIDI snapshots* can produce different musical results. The operation API must say which it is doing.

## Scene composition

A SceneDefinition maps target **tracks** to clip definitions or clip instances. Composition may reference clips in different existing Live scenes.

- Prepare a new scene or available row without destructively changing the referenced sources.
- Copy/read clip data using supported native operations.
- Validate track membership and occupied slots before writing.
- Launch the resulting scene with Live's own Session launch behavior.

A Session scene row can have empty slots and stop buttons. The policy for unaffected tracks must be explicit (preserve current playback vs stop). A Scene launch is not automatically equivalent to launching only the clips that are present in the scene.

## Control objects and envelopes

A ControlDefinition describes motion independently of destination implementation:

~~~typescript
type ControlDefinition = {
  target: { trackAlias?: string; deviceAlias?: string; parameterAlias: string };
  domain: "normalized" | "native";
  lengthBeats: number;
  curve: Array<{ beat: number; value: number }>;
  loop: "linked" | "unlinked";
};
~~~

Two possible backends:

- **Merge backend:** render control automation/modulation into a new clip where the available API supports envelope creation/writing and loop configuration.
- **Layer backend:** route a control source via M4L or Rack Macro mapping without embedding it in the note clip.

Neither should be treated as fully available until validated. Avoid implying two Session clips can play concurrently on the *same track*.

## Registry persistence and reconciliation

**The registry persistence mechanism remains unresolved.** An early proposal favored versioned external JSON; research on 2026-12-04 identified a potentially simpler Set-embedded approach using Max for Live **dict + parameter-enabled pattr** (or pattrstorage) and **live.object Use Persistent Mapping**. Those official storage primitives exist, and m4l-jweb has a concrete dict+pattr implementation; **ASR's clip lifecycle and registry round-trip are not yet validated**. The registry should retain an abstract persistence interface; external JSON export remains valuable for portability and recovery. See [Clip Metadata & Persistence Research](research/clip-metadata-persistence.md).

On reopening a set:

1. Read registry/metadata and Live's current tracks/clips/scenes.
2. Revalidate external bindings; never trust stored indices blindly.
3. Mark missing/duplicated/renamed resources as unresolved where identity is ambiguous.
4. Provide repair/relink operations; do not silently overwrite hand-edited notes.
5. Surface drift between source revision, generated snapshot, and current MIDI.
6. Distinguish **clip-attached** name/notes from **device-attached** embedded registry state. Detect copied ID markers, missing devices and duplicated registry devices.

This supports reproducible, inspectable composition and Git-based workflows without pretending that the current beta SDK provides project-native durable metadata storage.

## Optional external-client integration

The musical object API should remain understandable and useful **without** any agent or network client. A future MCP, OSC, controller or other adapter can reuse its semantic operations:

- **Inspect**: definitions, instances, Live bindings, and current playback.
- **Compose**: source revisions and non-destructive musical transformations.
- **Prepare**: create artifacts in selected Live slots.
- **Launch**: request native Session performance, subject to the caller's permissions.

Remote/autonomous callers should have explicit access controls, revision checks, and a way to disable automated launches. These are adapter requirements, **not prerequisites for building the core runtime**.

## Thin integration strategy

Use an Extensions SDK WebView for editing and Live clip writes **if proven viable**. Keep M4L optional and narrow, primarily for Live LOM operations (launch and certain control tasks) absent from the SDK surface.

The proposed WebView-to-extension localhost POST channel is **unverified**; official close-and-return modal responses are a separate working pattern. If the modal architecture prevents a usable editor/Live workflow, consider a standalone editor client while preserving the same registry and application API.

## Related documentation

- [Concept](CONCEPT.md)
- [Technical research and verification matrix](research/sdk-capabilities.md)
- [Clip metadata and embedded registry research](research/clip-metadata-persistence.md)
- [Roadmap](ROADMAP.md)
- [2026-10-10 concept evolution](../devlog/2026-10-10-concept-evolution.md)
