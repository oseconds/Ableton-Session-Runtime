# ADR 0001 — Definitions and editable Live instances are distinct

- **Date:** 2026-10-10
- **Status:** Accepted as a design direction; implementation pending.

## Context

A Strudel-to-MIDI exporter can treat generated MIDI as an output artifact. This project instead aims to retain generated clips and use Live-edited MIDI as material for later transformations. Treating one clip name as both source definition and concrete Live object risks losing edits, rewriting source unexpectedly, and breaking references after copying or renaming.

## Decision

1. A **Definition** stores source/recipe, identity, revision and dependencies.
2. An **Instance** stores a concrete Live binding and optionally a musical snapshot.
3. New evaluations normally create **new instances**, retaining the old ones.
4. The displayed name is a mutable alias, **not** the stable reference key.
5. A manually edited MIDI instance can be reused as an input **without** pretending the source code has been reverse-compiled.
6. Compose operations explicitly distinguish definition-level from snapshot-level transformations.

## Consequences

**Benefits:** non-destructive iteration, reproducibility where possible, easier agent collaboration, preservation of manual DAW editing, independent source and performance material.

**Costs:** registry persistence and relinking, duplicate references, revisions, and source/live drift are now first-class problems.

## Alternatives considered

- Rebuild one MIDI clip in place: too destructive and risks playback artifacts.
- Store only Strudel source: loses Live-side edits as meaningful inputs.
- Store only MIDI snapshots: loses procedural intent and source-level transformations.

## Verification required

Design durable identity/reconciliation against the actual Live API. No assumption is made that Live exposes a permanent clip UUID across edits, duplication and set reload.

See [Architecture](../ARCHITECTURE.md) and the [2026-10-10 log](../../devlog/2026-10-10-concept-evolution.md).
