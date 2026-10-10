# ADR 0002 — Prepare new artifacts, then quantized-launch in Live

- **Date:** 2026-10-10
- **Status:** Accepted as an architectural preference; runtime integration unverified.

## Context

A streaming or in-place updating pattern engine must account for transport position, per-event scheduling, playback disruptions, and the limits of the current Extensions SDK. Live already supports quantized launch of native Session clips.

## Decision

Split an execution request into:

~~~text
define/evaluate → prepare a new Live clip or scene → request Live Launch
~~~

Preparation never implies immediate playback. The normal default is **Global Quantization** through Live's native launching mechanisms. The caller may be a human editor or an authorized agent.

Prior clips and scenes are retained. If generation fails or is late, the playing session continues.

## Consequences

**Benefits:** native clock/sound, no external per-note beat scheduler, human and agent share an execution protocol, simpler preview/cancel, non-destructive session history.

**Costs:** requires free slots or allocation policy; launches restart or otherwise affect native clip playback according to Live's own launch behavior; quantization boundaries must not be confused with the previous clip's loop ending.

## Important subtleties

- M4L ClipSlot.fire() is documented; **SDK-only launch remains unverified**.
- Clip-level launch quantization can override Global, so prepared artifacts must have expected settings.
- Scene.fire() can involve stop buttons and may alter unrelated tracks if target policy is not explicit.
- The WebView-to-extension fetch bridge is a **hypothesis until tested in a real Live build**.
- 'At next clip loop boundary' is a separate policy from 'at next Global Quantization boundary'.

## Verification required

See tests T01–T04 in [SDK research](../research/sdk-capabilities.md) and P0 in the [Roadmap](../ROADMAP.md).
