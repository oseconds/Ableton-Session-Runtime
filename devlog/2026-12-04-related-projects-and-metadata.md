# Development Log — 2026-12-04: Related Projects and Metadata Discovery

**Stage:** Comparative research and architecture exploration  
**Work performed:** Reviewed public repositories, official Cycling '74 documents, and source code. No local Ableton/Max prototype was executed.

This entry preserves the discussion and the questions that caused our direction to evolve. Current technical hypotheses, including validation procedures, are maintained separately in [Clip Metadata & Persistence Research](../docs/research/clip-metadata-persistence.md).

## 01 — Revisit the ecosystem after the initial October concept

We returned to the Ableton Session Runtime idea and searched for projects overlapping with named musical objects, Strudel integration, compositional clip graphs, and Session View execution.

Notable references:

| Project | Relationship to ASR | Important difference |
| --- | --- | --- |
| [Mutateful](https://github.com/carrierdown/mutateful) | Live Session as a musical spreadsheet; MIDI references and transformations | Primarily formula-driven clip transformations |
| [Streusel](https://github.com/pstoica/ableton-streusel-extension) | Extensions SDK; named references, clip dependency graphs, pattern propagation | Updates/rebuilds dependent clips, rather than treating retained revisions and quantized switching as the primary performance model |
| [Strudelton](https://github.com/bfollington/strudelton) | Strudel MIDI generation through Extensions SDK | Bake-to-clip approach, modal UI constraints |
| [Strudel Live](https://github.com/valenfys/strudel-live) | Strudel code produces stems and multiple Session scenes | Renders audio and replaces clips on re-render |
| [Clip Sync](https://github.com/chymeramusic/clip-sync) | Reuses MIDI clips and persists group mappings | Location/name based identity is vulnerable to moves/renames |
| [m4l-jweb](https://github.com/alienmind/m4l-jweb) | M4L-based UI, data persistence and clip access | An integration toolkit, not ASR's musical object lifecycle |

**Lesson:** named clips, formula dependencies, transformations, and code-generated Session structures all have precedent. Avoid describing any one of them as novel. ASR should differentiate by its integrated workflow of **non-destructive materialization, retained editable instances, composition, and Live-native quantized launching**.

The original project direction remains focused on **musician-facing programmable Session View**. Agent/MCP integration is optional and not the raison d'être.

## 02 — A practical SDK communication clue

Streusel uses Node's HTTP server in its Extension host, listening on localhost. Its public implementation exposes an external HTTP route that triggers MIDI evaluation through an SDK transaction.

Strudel Live also uses an extension-hosted localhost server to receive browser-rendered data.

These are useful **implementation references**, not proof that the specific ASR workflow of an *open modal editor triggering live clip writes without closing* works; both the modal behavior and installed-extension behavior still require a local experiment.

References:
- [Streusel HTTP trigger in src/extension.ts](https://github.com/pstoica/ableton-streusel-extension/blob/main/src/extension.ts)
- [Strudel Live HTTP server](https://github.com/valenfys/strudel-live/blob/main/src/server.ts)

## 03 — A surprising metadata design in Strudel Live

Strudel Live stores the source code used to generate audio inside a **custom RIFF chunk of the WAV file**, so the rendered audio can retain its procedural origin.

This raised a new question: could a native **MIDI clip** carry similar metadata?

It is crucial not to confuse a WAV custom chunk, MIDI file meta events, native Ableton MIDI clips, and Live Set serialization. A Live MIDI clip is not directly an arbitrary WAV- or SMF-like container with user-defined fields exposed by the SDK.

Reference: [Strudel Live WAV encoding](https://github.com/valenfys/strudel-live/blob/main/src/wav.ts).

## 04 — First practical idea: the clip's name

Ableton's public Clip APIs permit reading/writing the clip name. A short machine-friendly marker could be embedded alongside a musical title:

~~~text
Bass A [ASR:7f31]
Bass B [ASR:9a20]
~~~

This would be easy to inspect and would survive normal Set saving. But it is not enough on its own. A human can edit the name; duplicating a clip may duplicate the marker. A third-party Live API quirks report also documents # being substituted by Live's auto-number feature.

We did **not** find a verified public maximum name length. A set of explicit round-trip and save/reopen length tests was proposed rather than claiming unlimited capacity.

## 05 — Second idea: Clip Info Text and offline .als inspection

Live's Edit Info Text appears attractive: unlike a short name, it can hold readable explanatory content.

But the inspected SDK/M4L public Clip API does not expose a known getter/setter for that text. In one third-party Remote Script repository, advertised clip-annotation methods turned out to be stubs that always return an unsupported error. We must distinguish a method's **name** from its **actual implementation**.

Inspecting a closed copy of an .als file may help locate serialized fields. It is not an acceptable first-release strategy to modify a running Live Set using undocumented XML internals.

## 06 — More promising: M4L persistent mapping

Cycling '74 officially documents **Use Persistent Mapping** for live.object, which keeps a mapped Live API object reference across Set save/reopen.

This was a meaningful correction to the assumption that all references are necessarily limited to temporary slot indices.

Still unknown: behavior after an actual clip is duplicated, deleted/recreated, moved, or transferred between Sets; and how many mappings a dynamic registry can maintain. Persistent Mapping does not add an arbitrary custom property directly to the clip.

Reference: [official live.object documentation](https://docs.cycling74.com/reference/live.object).

## 07 — M4L state can be saved *inside* a Live Set

Cycling '74's documentation confirms that **pattr with Parameter Mode enabled** can save non-automatable state with a Live Set; **pattrstorage in Parameter Mode** can also embed its entire storage without a separate JSON file.

A more concrete existing implementation was found in [m4l-jweb's architecture document](https://github.com/alienmind/m4l-jweb/blob/main/doc/ARCHITECTURE.md): it describes a Max dictionary linked to a parameter-enabled Blob pattr, including actual serialization and message handling. This is a particularly useful code reference for ASR.

Potential shape:

~~~text
Live Set
  MIDI Clip A / MIDI Clip B
  Session Runtime.amxd
    - dict + pattr: definitions, sources, revisions, lineage
    - live.object persistent mappings
  optional exported JSON backup
~~~

This potentially keeps the registry **inside the same saved project** and avoids requiring a sidecar database for basic composition.

However, the registry is saved as **device state**, not embedded directly in each MIDI clip. Duplicating/exporting a clip alone may leave that registry behind, and duplicating the device can create competing registry owners. These are design problems, not solved facts.

## 08 — Updated technical judgment

**Promising prototype**, not an architecture decision:

- Small, human-legible clip names with optional ASR markers.
- A registry stored through M4L dict + pattr (or pattrstorage if tests favor it).
- Persistent Mapping for selected Live object references.
- Optional external JSON export for backup, transfer and recovery.

**Next step:** test the minimal embedded registry save/reopen and persistent clip mapping **before changing the canonical architecture to mandate Max**.

The object model and user-facing purpose are unchanged. We simply found possible ways to make identities and definitions travel more naturally with the Live Set.

## Experiment queue

1. **M01:** Clip names, Info Text and native clip lifecycle.
2. **M02:** dict+pattr Blob save/reopen with Unicode/nested data.
3. **M03:** pattrstorage file-less save/reopen alternative.
4. **M04:** live.object Persistent Mapping across moves/duplicates/deletion.
5. **M05:** integrated ASR A→B→C composition with saved registry and recovery.
6. **M06:** offline .als inspection on a scratch copy, optional.

Details and pass/fail criteria: [Clip Metadata & Set-Embedded Registry](../docs/research/clip-metadata-persistence.md).

**No experiments have passed yet.** Existing third-party projects and documentation support feasibility, not end-to-end verification for ASR.
