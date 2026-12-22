<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Two adapters, one simulation

[Home](Home) · [Contract](Host-ABI) · [Island experiment](Validation#the-island-experiment)

**Planned integrations.** Each platform owns its devices, input mapping, pacing, presentation and service permissions. Neither implements a second version of the game rules.

A world can run with no observer. A participation Composition describes possible views and actions; a host still checks grants. Publish only authorized completed facts. Removing the last camera need not suspend the simulation. See [the world design](https://github.com/bsgbryan/legion/blob/main/ARCHITECTURE.md#a-world-without-a-player).

## Frea as a black-box client

Instantiate the prebuilt Wasm game, negotiate the interface, reserve bounded exchange space and create a session. The TypeScript SDK should translate typed batches and checked results, not expose a world, component store, query API, per-entity getters or JavaScript system callbacks. Frea’s earlier Legion credits [Maxwell Forbes](https://maxwellforbes.com/posts/typescript-ecs-implementation/); retain that migration history. This design imports no TypeScript ECS implementation.

1. An input adapter such as Finesse maps controls to actions. A pacing adapter such as Kali determines when a fixed tick is due. Profiling such as Yggdrasil observes the call without supplying gameplay time.
2. Submit one batch, then step within a host budget. When pending, yield to the browser and retain the last completed view in host-owned storage. Avoid an unbounded catch-up loop after a background tab resumes.
3. On completion, read one packet. Resolve asset IDs to host resources, batch sprite instances for a renderer such as WebGPU, and dispatch UI and audio changes. Process one-shots once per session epoch, tick and event ordinal. If several ticks complete before drawing, consume each event stream even if only the latest pose is drawn.
4. Bound retention, release views and dispose sessions on teardown. If the GPU is unavailable, presentation can fail or be rebuilt without changing collision results.

A typed view can avoid one CPU copy; it does not eliminate packing or GPU upload. Count boundary calls, allocations, copied bytes and upload bytes separately. Test Bun for headless use and real browsers for memory growth, pacing and presentation. Neither substitutes for the other.

## HOS application boundary

Initially link the native game into the AArch64 image. No on-device Rust compiler, dynamic native loader, Wasm engine or new polling task is needed. Build on the statically linked desktop lifecycle without treating it as an already public SDK. Legion is optional application machinery, not the kernel scheduler.

- **Launch:** check memory requirements and requested services against actual grants before acquiring resources. HOS owns devices and storage leases. A declared save requirement cannot grant access to a volume.
- **Run:** core 0 owns the world, deadlines and publication. Defer work out of interrupts. Hand workers owned values through synchronized queues, never mutable world references. Local interrupt masking does not synchronize other cores. Merge results by logical order rather than completion time.
- **Yield:** preserve the simulation cursor and return to the cooperative scheduler. At 50 Hz a tick represents 20 ms, not permission to block for 20 ms. Arrange a wakeup for due work and preserve tickless idle otherwise.
- **Suspend or exit:** reach a safe boundary, stop new submissions, drain outstanding storage work and confirm release before handing the volume to another application. A failed release must prevent conflicting ownership. Keep a recoverable diagnostic rather than pretending the switch succeeded.
- **Resume:** reacquire grants as needed, restore a compatible checkpoint or retained session and rebase deadlines. Do not simulate time spent in the village. Reject late responses from retired sessions.

A linked application shares the kernel’s trust boundary. Lifecycle checks improve correctness but are not process isolation. See [HOS scheduling](https://github.com/bsgbryan/hos/wiki/Cooperative-tasks) and [tickless deadlines](https://github.com/bsgbryan/hos/wiki/Tickless-time-and-deadlines).

## One fire, many expressions

**Proposed design.** Rain reaches a campfire. What should you hear before you see it? A hiss might tell you the fire is dying. If the fire is hidden from you, that hiss could also give away a campsite. Decide which sounds can travel to this listener before generating them.

```mermaid
flowchart TD
    R[Rain and fuel] --> F[Heat and combustion]
    F --> D[Exposure and damage]
    F --> V[Permitted facts and events]
    V --> L[Light and embers]
    V --> A[Crackle and hiss]
    V --> M[Musical response]
```

The fire consumes fuel once. A tile animation and a shader can express the same dwindling heat. If smoke affects sight, keep its relevant extent in the world; do not ask a particle buffer whether a guard can see you.

A shared material can inform several models. A brittle crystal might fracture under impact, produce sharp fragments and excite resonant tones. Declare which properties affect which models. Do not assume that a decorative mesh determines collision or that changing a sound changes mass.

| Clock | Work to explore | Boundary to protect |
|---|---|---|
| World tick | Decide that wet wood sizzles; publish ordered facts | No renderer, audio callback or model needed |
| Display frame | Generate geometry, procedural textures and GPU-resident sparks | A skipped frame cannot consume or repeat an interaction |
| Audio sample clock | Schedule envelopes, noise, oscillators and musical motifs | Preallocate voices, define overload policy and never wait on graphics |

Music can respond to tension through harmony, rhythm and instrumentation without restarting a track. Separate choosing notes, scheduling them and synthesizing samples. Explore portable Rust signal processing in a browser AudioWorklet and, later, a native HOS audio backend. At 48,000 samples per second a 128-sample block spans about 2.67 ms; waiting for a 60 Hz frame could miss several blocks. This is arithmetic, not a device measurement or a fixed block-size contract.

### Where should a calculation run?

Start with portable CPU rules. Compare identical workloads on native Rust, Wasm, GPU compute with readback and GPU-resident rendering. Record adapter, limits, warmup, transfers, waits, CPU submission and GPU completion separately. For collision candidates, prove completeness, deterministic ordering and overflow recovery against a reference before allowing an accelerated path to affect outcomes. Faster arithmetic alone is not enough.

A future build could select reviewed shader templates and explicit layouts, emitting WGSL for WebGPU. Negotiate only vetted variants against real device limits at startup. A smaller procedural expression language or SPIR-V output could follow if duplicated calculations warrant it. SPIR-V is an intermediate representation, not a graphics API or hardware driver. See [HOS hardware research](https://github.com/bsgbryan/hos/wiki/Legion-and-HOS#beyond-the-first-board). No shader compiler, audio engine or native GPU backend ships with Legion 0.6.0.
