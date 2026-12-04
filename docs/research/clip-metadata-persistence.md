# Research — Clip Metadata and Set-Embedded Registry

**Date:** 2026-12-04
**Status:** Design exploration. API documentation and repository source were inspected; no local Live runtime test has been performed.
**Question:** Can ASR keep its musical-object identity, source code, revisions and dependencies together with a Live Set, without relying entirely on an external JSON registry or making clip names unreadable?

## Why this question appeared

A new [Strudel Live](https://github.com/valenfys/strudel-live) implementation stores Strudel source in a custom WAV **RIFF chunk**. That works because the project renders **audio files**, not native Live MIDI clips. It led to a more useful question: what native per-clip or per-Set persistence mechanisms can we access programmatically?

There are three different substrates:

1. **Standard MIDI files (.mid):** meta events exist, but Live imports MIDI contents into its own Set representation; exporting/embedding SMF metadata is not a supported native per-clip metadata API.
2. **Native MIDI clips in Live:** names, notes, color, manually authored Info Text and other properties; only some are exposed by public APIs.
3. **Max for Live device state saved inside the Set:** potentially suitable for source code, object lineage and a registry, though the data is attached to a device rather than physically attached to each clip.

## Storage candidates

| Method | Survives Set save? | Programmable? | Status |
| --- | --- | --- | --- |
| Live clip name | Yes | SDK Clip.name and M4L Clip.name | **Practical** short alias or marker |
| Live clip Info Text | Available in Live UI | No confirmed public Clip annotation getter/setter | **Not available for automation yet** |
| Special MIDI notes as data | Yes, as note data | Note API | **Rejected by default:** fragile, can affect music |
| External JSON registry | Yes as file | Yes | **Fallback / export / backup** |
| M4L pattr (Parameter Mode, Blob / Stored Only) | Officially documented | Yes via Max | **Strong prototype candidate** |
| M4L pattrstorage (Parameter Mode) | Officially documented | Yes via Max | **Alternative to test** |
| M4L live.object Persistent Mapping | Live-device reference persists | Yes via Max | **Candidate for binding**; not a custom clip field |
| Copied .als / exported .alc analysis | Serialized in Live ecosystem | Offline inspection possible | **Research only; format not a public runtime API** |

## 1 — Clip names as small anchors

The public [Extensions SDK Clip API](https://ableton-sdk-ref.ryanjarv.sh/classes/Clip.html) and [M4L Clip Live Object Model](https://docs.cycling74.com/apiref/lom/clip/) both expose a writable name.

Illustrative names (not a finalized naming convention):

~~~text
Bass A [ASR:7f31]
Bass B [ASR:9a20]
~~~

These short markers can provide a **recovery hint** when a Set is reopened, especially if a persistent link cannot be resolved. They must not be treated as unique hardware-style identifiers: users can rename clips, and duplicating a clip can duplicate the marker. Collision detection and relinking are mandatory.

No official numeric max-length for arbitrary clip names was established during this research. A third-party [Live API quirks report](https://github.com/ntworm/ableton-mcp-server/blob/main/docs/KNOWN_BUGS.md) documents **#** as an auto-number replacement character in names, so machine markers should avoid it.

## 2 — Info Text versus a programmable metadata field

Live's Edit Info Text is a clip-level human annotation. It is tempting to write an ASR JSON payload there.

The publicly inspected SDK and M4L Clip properties do **not** provide a confirmed info-text/annotation getter or setter. The functions get_clip_annotation and set_clip_annotation in [Ziforge/ableton-liveapi-tools](https://github.com/Ziforge/ableton-liveapi-tools/blob/main/ClaudeMCP_Remote/liveapi_tools.py) are **stub functions returning an unsupported error**, not functional accessors.

Do not claim that a CLI or M4L integration can currently modify Clip Info Text. Inspecting a *copy* of a saved .als might explain the serialized representation but would not create a supported live API.

## 3 — Persistent Mapping from Cycling '74

The [official live.object documentation](https://docs.cycling74.com/reference/live.object) describes **Use Persistent Mapping**: an object's Live API ID association persists when the Set is saved and restored, and as the Max device moves between Live and Max.

This means the earlier assumption that **all** object bindings must use an ever-changing track/scene index was too pessimistic.

But it does **not** mean:
- Live gives arbitrary clips a writable user-UUID metadata field.
- One M4L live.object instance automatically maintains a database of arbitrary clip IDs.
- A clip's ID survives *deletion and recreation*.
- Clip duplication, track reorder, Set duplication, device duplication or migration to another Set have been verified for ASR.

Those operations require testing. Persistent mappings are a bridge-bound association, not an independent clip annotation format.

## 4 — pattr and pattrstorage: persistent registry inside the Set

Official Cycling '74 sources:
- [Using pattr in Live Devices](https://docs.cycling74.com/userguide/m4l/live_pattr/)
- [Saving State with pattr](https://docs.cycling74.com/userguide/pattr/)
- [pattr reference](https://docs.cycling74.com/reference/pattr/)

For Max for Live, an ordinary Max pattr alone is not enough: its **Parameter Mode Enable** setting must be active and storage visibility set appropriately, e.g. **Stored Only**. **Blob** is the non-automatable type for complex data. The pattr reference documents dictionary storage.

The guide also states that **pattrstorage in Parameter Mode saves its entire storage state inside the Live Set**, removing any requirement for a separate JSON/XML file; file-less behavior can use savemode 0. Initial Value and Auto-update settings matter.

**Important additional implementation reference:**
[alienmind/m4l-jweb — state persistence architecture](https://github.com/alienmind/m4l-jweb/blob/main/doc/ARCHITECTURE.md) already describes a practical **Max [dict] + [pattr]** state implementation, with parameter_enable 1, parameter_type 3 (Blob) and parameter_invisible 1. It explicitly addresses save/reload, device-instance isolation, and message-atomization of JSON in the Max bridge. This is stronger than a speculative idea: there is concrete source/architecture to study. **ASR has not independently run the example yet.**

Possible ASR payload (example only):

~~~json
{
  "schemaVersion": 1,
  "objects": {
    "clip-7f31": {
      "alias": "bass.a",
      "definitionId": "def-a1",
      "revision": 3,
      "parents": ["clip-001"],
      "sourceLanguage": "strudel"
    }
  }
}
~~~

**Research caveat:** Saving some data is documented. Saving *arbitrarily large nested registries with stable references and no data loss* must still be verified (Unicode, size, nested dicts, device duplication, version upgrades, autosave, Save As, Undo).

## Proposed hybrid design

~~~text
          Ableton Live Set (.als)
     ┌──────────────────────────────┐
     │ Session View                 │
     │  Bass A [ASR:7f31]           │
     │  Bass B [ASR:9a20]           │
     │                              │
     │ Session Runtime.amxd         │
     │  [dict] / [pattr]            │
     │  sources, revisions, lineage │
     │  live.object mapping(s)      │
     └──────────────────────────────┘
                 │
          optional JSON backup
~~~

The **clip name** can be a visible recovery hint, **pattr** the Set-embedded registry, and **live.object** a selected durable reference. They solve different problems, so none should be presented as a complete solution alone.

Do not lock the architecture to Max. Keep the registry persistence interface abstract until prototype tests determine whether an embedded store is dependable. If a device is missing, Live's native clips must remain playable.

## Prototype validation matrix

### M01 — Name, Info Text and clip lifecycle

- Create MIDI clips and assign readable names with short ASR markers.
- Round-trip name sizes 64, 256, 1024, 4096 characters: test values, not guaranteed limits.
- Test Korean, Unicode, punctuation, save/reopen, duplicated clips, moved clips, renamed tracks.
- Add Info Text manually, save/reopen, and inspect separately from the public API.
- Detect copied and user-removed markers. Never conflate duplicates by the same ID.

### M02 — [dict] + [pattr] storage

- Create a minimal M4L device and parameter-enabled pattr using Stored Only / Blob.
- Store one nested registry including Korean text, Strudel source and dependency lists.
- Save, close, reopen and compare exact serialization.
- Test 1KB, 10KB and 100KB data and update latency (trial sizes, not an assumed limit).
- Test Save As, device duplication, parameter recall, Undo, and device removal.

### M03 — [pattrstorage] alternative

- Reproduce M02 via pattrstorage Parameter Mode, file-less storage.
- Verify savemode/Initial Value behavior and that data survives without any sidecar file.
- Select the simpler proven implementation, not both without a reason.

### M04 — Persistent mapping

- Bind live.object to a clip with Use Persistent Mapping enabled.
- Reopen the Set and check exact identity.
- Rename, move and duplicate the clip; reorder tracks/scenes; repeat.
- Delete/recreate the clip and verify missing references are **not** silently rebound to the wrong clip.
- Save As and duplicate the device; observe ownership ambiguity.

### M05 — Combined workflow

- Prepare two native clips A and B and save metadata inside the Set.
- Hand-edit A; save/reopen; detect divergence from its previous snapshot.
- Compose new Clip C from edited A and B without modifying their source instances.
- Export a portable JSON backup; simulate missing M4L device and verify graceful recovery.

### M06 — Offline format analysis (optional)

- Save the Set, close Live and copy the .als to a scratch location.
- Inspect serialized Info Text and saved M4L state to understand actual representations.
- Do **not** edit a running Set or treat private .als XML structures as a stable production API.

## Current outcome

**Most promising:** embedded Max [dict]+[pattr] for object metadata, plus a small clip-name marker and carefully tested Persistent Mapping.

**Still open:** full clip lifecycle identity; persistence across project/device copies; practical registry sizes; dependence on an M4L device; portable clip export.

**No final implementation choice has been made.**

Related: [Architecture](../ARCHITECTURE.md), [SDK capability matrix](sdk-capabilities.md), [Roadmap](../ROADMAP.md), [development log](../../devlog/2026-12-04-related-projects-and-metadata.md).
