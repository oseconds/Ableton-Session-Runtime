# Technical Research — Ableton SDK, Live API, Strudel

**Research baseline:** 2026-10-10  
**Target under discussion:** Ableton Live 12.4.5 Beta, Extensions SDK 1.0 beta, Max for Live LOM.  
**Warning:** Verified *documentation* is not the same as an end-to-end running prototype. API details may change with beta releases.

## Evidence levels

- **Documented:** described in an official Live/Cycling '74 API/manual reference.
- **Reference implementation:** inspected in an open-source project, but not tested here.
- **Hypothesis:** a proposed integration/behavior still requiring a local test.
- **Experimental:** shown in an unofficial/private interface; should not be treated as a stable dependency.

## Capability matrix

| Capability | Evidence | State for this project |
| --- | --- | --- |
| SDK-hosted modal WebView | Doom and Bird Game examples | **Reference implementation** |
| SDK host creates MIDI clips and writes notes | Strudelton and SDK examples | **Reference implementation** |
| WebView evaluates Strudel patterns | Strudelton | **Reference implementation** |
| WebView POST to localhost while modal remains open, triggering clip writes | Proposed protocol | **Hypothesis — P0 test** |
| Live native Note Chance on MIDI | SDK/Strudelton and LOM | **Documented/reference** |
| M4L ClipSlot.fire() and optional launch quantization | Cycling '74 ClipSlot LOM | **Documented** |
| M4L Scene.fire() | Cycling '74 Scene LOM | **Documented** |
| Global Quantization via Song.clip_trigger_quantization | Cycling '74 Song LOM | **Documented** |
| Clip launch quantization property | Cycling '74 Clip LOM | **Documented** |
| Scene/Clip playback status observation | Cycling '74 LOM | **Documented** |
| SDK-only direct quantized clip launching | No confirmed beta API | **Unverified** |
| SDK/official M4L writing arbitrary clip automation envelope points | No confirmed public method in examined LOM | **Unverified / likely bridge required** |
| Live unlinked clip envelopes | Ableton Live manual | **Documented UI capability**, not an SDK guarantee |
| Live-native Follow Action configuration through public LOM | Not present in examined Clip/Scene public LOM | **No confirmed public API** |
| Python Remote Script methods for Follow Actions/automation | Third-party ALiveMCP documentation | **Experimental and unverified locally** |
| Persistent registry ↔ Live clip binding across project reopen | Proposed design | **Hypothesis** |
| M4L pattr and pattrstorage saved in Live Set | Official Cycling '74 docs; m4l-jweb implementation reference | **Documented/reference; ASR untested** |
| M4L live.object Use Persistent Mapping | Official Cycling '74 live.object reference | **Documented; ASR clip lifecycle untested** |
| Native Clip Info Text getter/setter | No confirmed public SDK/M4L accessor; third-party annotation commands are stubs | **Unsupported in examined APIs** |

## References checked

### Official API and manual

- [Cycling '74 — Live Object Model index (Live 12.4.5)](https://docs.cycling74.com/apiref/lom/)
- [ClipSlot — fire, create_clip, duplicate_clip_to, has_stop_button](https://docs.cycling74.com/apiref/lom/clipslot/)
- [Clip — MIDI notes, launch_quantization, loop_jump](https://docs.cycling74.com/apiref/lom/clip/)
- [Scene — fire, scene state](https://docs.cycling74.com/apiref/lom/scene/)
- [Song — clip_trigger_quantization, current_song_time](https://docs.cycling74.com/apiref/lom/song/)
- [Ableton Live 12 Manual — Clip Envelopes, including Unlinked Envelopes](https://www.ableton.com/en/live-manual/12/clip-envelopes/)
- [Cycling '74 — live.object Use Persistent Mapping](https://docs.cycling74.com/reference/live.object)
- [Cycling '74 — Saving State with pattr/pattrstorage](https://docs.cycling74.com/userguide/pattr/)
- [Cycling '74 — pattr reference (Stored Only, Blob and dictionary)](https://docs.cycling74.com/reference/pattr/)

**Important launch detail:** ClipSlot.fire() accepts an optional launch_quantization argument; if provided it can override Global Quantization. The documented Scene.fire() method does **not** expose the same quantization override parameter, so do not write a Scene API abstraction assuming identical signatures.

**Important scene detail:** Scene.fire() triggers a row of slots, which may include stop buttons or empty slots. Implement an explicit policy for all tracks, not only the slots containing MIDI.

### Public extension examples

- [federico-pepe/ableton-live-extensions](https://github.com/federico-pepe/ableton-live-extensions)
  - [Doom extension source](https://github.com/federico-pepe/ableton-live-extensions/blob/main/extensions/doom/src/extension.ts): SDK modal with locally served HTML/JS + DOSBox/WASM.
  - [Bird Game source](https://github.com/federico-pepe/ableton-live-extensions/tree/main/extensions/bird-game): realtime *WebView activity*, MIDI clip written after modal return.
- [bfollington/strudelton](https://github.com/bfollington/strudelton)
  - [PROPOSAL.md](https://github.com/bfollington/strudelton/blob/main/PROPOSAL.md): original living MIDI clip concept.
  - [FINDINGS.md](https://github.com/bfollington/strudelton/blob/main/FINDINGS.md): documented restrictions in SDK host and installed mode.
  - [src/bake.mjs](https://github.com/bfollington/strudelton/blob/main/src/bake.mjs): Strudel evaluation and Note Chance mapping.

Strudelton is a **valuable potential starting point**, but its source/editor licensing and build constraints should be reviewed before copying code. Its existing modal return-based bake workflow does not establish that ongoing HTTP updates from an open modal work.

### Experimental/community implementation

- [zandermax/alivemcp](https://github.com/zandermax/alivemcp): publicly documents get_clip_follow_action, set_clip_follow_action and set_follow_action_time, plus automation envelope operations in a Python Remote Script. Some methods appear to depend on host capabilities not exposed in the official M4L LOM. **Treat as an experiment to verify, not a dependency or proof of official support.**
- [alienmind/m4l-jweb state architecture](https://github.com/alienmind/m4l-jweb/blob/main/doc/ARCHITECTURE.md): implemented **dict+pattr Blob** pattern to save JSON-like device state inside Live Set. Inspect and test in the ASR context.

## Prior assumptions to correct

### 'Next quantized boundary' ≠ 'end of playing clip loop'

A 4-bar clip may switch after 1 bar when the launch policy is 1 Bar. If the product needs 'after this clip finishes its next cycle', design a separate boundary policy and verify how to schedule it. Clip.loop_jump is observable through the M4L LOM, but detection and launch may have practical timing nuances.

### Live Note Chance ≠ complete Strudel probability semantics

A mapped static note probability can re-randomize per Live loop. Strudel's cycle-seeded randomness, per-event relationships, and higher-order operators may not survive simple baking. The materialization backend must explicitly classify supported transformations and fidelity.

### Native UI support ≠ programmatic write access

Live supports unlinked envelopes and Follow Actions in the UI. That alone does not prove that SDK methods exist for creating/editing all related settings. Separate data-model design from backend capabilities.

### Runtime restrictions differ by mode

The SDK development environment and installed/managed extension host may differ in process spawning, filesystem access, packaging, and host globals. Follow Strudelton's reported experience: WebView evaluation was used because Node-host evaluation encountered runtime issues. Local testing must cover the intended deployment mode.

## Minimum end-to-end tests

### T01 — Live WebView message path

- Start modal from an Extension.
- Host editor from localhost.
- Ctrl+Enter triggers HTTP POST with a tiny note list.
- Extension receives request and writes into an unused MIDI clip slot.
- **Pass:** clip appears/updates *without closing* the modal and without unexpected restrictions.
- **Fail or fallback:** if the WebView/host design blocks it, compare close-and-return and an external editor before changing the object model.

### T02 — Quantized launch

- Track A is playing existing Clip A.
- Build Clip B in another slot.
- Launch using M4L ClipSlot.fire() without overriding Global Quantization.
- Test global 1 Beat, 1 Bar, 4 Bars, and None.
- **Pass:** launch timing and transition match Live settings; current clip remains until native switch.
- Test that Clip B's own launch_quantization is set to **Global** when Global behavior is expected.

### T03 — Preserve prior clips and compose MIDI

- Create A then B and retain both.
- Read both as MIDI (pitch/time/duration/velocity/probability).
- Produce C by Stack and D by Concat with explicit loop-length policy.
- **Pass:** originals unchanged and new artifacts editable as native MIDI.

### T04 — Scene composition and affected tracks

- Create Scene A/Scene B; use a subset of each in Scene C.
- Test target track with an empty Scene C slot and with a stop button.
- **Pass:** behavior matches the documented 'preserve/stop' policy, not accidental audio cuts.

### T05 — Control object backend

- Build an automation-only MIDI clip manually in Live.
- Test MIDI clip duplication and whether its envelope/unlinked loop survive.
- Try documented SDK/LOM access first; record exact missing methods.
- Only then evaluate M4L Macro Layer or experimental Remote Script paths.

### T06 — Persistence and reconciliation

- Run the targeted [metadata research M01–M05 experiments](clip-metadata-persistence.md), including live.object persistent mapping and pattr/pattrstorage data round-trip.
- Create A, save and reopen the Live Set.
- Rename, duplicate, reorder or delete clips.
- **Pass:** object registry resolves uniquely or reports ambiguity and offers relinking. It must not silently modify arbitrary slots.

## Test record template

Copy into a future dated devlog entry:

~~~markdown
## Txx — Short title
- Date:
- Ableton Live version:
- Extensions SDK version:
- OS:
- Extension mode: developer / installed
- Expected:
- Actual:
- Evidence (logs, video, screenshot, links):
- Result: PASS / FAIL / PARTIAL
- Decision:
- Follow-up:
~~~

## Near-term integration decision

Do not commit to an M4L/Python/standalone browser strategy until **T01 and T02** have been run. A thin M4L launch bridge is a reasonable proposed fallback, not yet demonstrated as working with this extension.

See [Architecture](../ARCHITECTURE.md), [Roadmap](../ROADMAP.md), and the [initial development log](../../devlog/2026-10-10-concept-evolution.md).
