<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Phases 26–27 · Two adapters, one simulation

[Home](Home) · [Contract](Host-ABI) · [Shared game](Validation)

**Planned integrations.** Each platform owns its devices, input mapping, pacing, presentation and service permissions. Neither implements a second version of the game rules.

## Phase 26: Frea as a black-box client

Instantiate the prebuilt Wasm game, negotiate the interface, reserve bounded exchange space and create a session. The TypeScript SDK should translate typed batches and checked results, not expose a world, component store, query API, per-entity getters or JavaScript system callbacks. Frea’s earlier Legion credits [Maxwell Forbes](https://maxwellforbes.com/posts/typescript-ecs-implementation/); retain that migration history. This design imports no TypeScript ECS implementation.

1. An input adapter such as Finesse maps controls to actions. A pacing adapter such as Kali determines when a fixed tick is due. Profiling such as Yggdrasil observes the call without supplying gameplay time.
2. Submit one batch, then step within a host budget. When pending, yield to the browser and retain the last completed view in host-owned storage. Avoid an unbounded catch-up loop after a background tab resumes.
3. On completion, read one packet. Resolve asset IDs to host resources, batch sprite instances for a renderer such as WebGPU, and dispatch UI and audio changes. Process one-shots once per session epoch, tick and event ordinal. If several ticks complete before drawing, consume each event stream even if only the latest pose is drawn.
4. Bound retention, release views and dispose sessions on teardown. If the GPU is unavailable, presentation can fail or be rebuilt without changing collision results.

A typed view can avoid one CPU copy; it does not eliminate packing or GPU upload. Count boundary calls, allocations, copied bytes and upload bytes separately. Test Bun for headless use and real browsers for memory growth, pacing and presentation. Neither substitutes for the other.

## Phase 27: HOS application boundary

Initially link the native game into the AArch64 image. No on-device Rust compiler, dynamic native loader, Wasm engine or new polling task is needed. Build on the statically linked desktop lifecycle without treating it as an already public SDK. Legion is optional application machinery, not the kernel scheduler.

- **Launch:** check memory requirements and requested services against actual grants before acquiring resources. HOS owns devices and storage leases. A declared save requirement cannot grant access to a volume.
- **Run:** core 0 owns the world, deadlines and publication. Defer work out of interrupts. Hand workers owned values through synchronized queues, never mutable world references. Local interrupt masking does not synchronize other cores. Merge results by logical order rather than completion time.
- **Yield:** preserve the simulation cursor and return to the cooperative scheduler. At 50 Hz a tick represents 20 ms, not permission to block for 20 ms. Arrange a wakeup for due work and preserve tickless idle otherwise.
- **Suspend or exit:** reach a safe boundary, stop new submissions, drain outstanding storage work and confirm release before handing the volume to another application. A failed release must prevent conflicting ownership. Keep a recoverable diagnostic rather than pretending the switch succeeded.
- **Resume:** reacquire grants as needed, restore a compatible checkpoint or retained session and rebase deadlines. Do not simulate time spent in the village. Reject late responses from retired sessions.

A linked application shares the kernel’s trust boundary. Lifecycle checks improve correctness but are not process isolation. See [HOS scheduling](https://github.com/bsgbryan/hos/wiki/Cooperative-tasks) and [tickless deadlines](https://github.com/bsgbryan/hos/wiki/Tickless-time-and-deadlines).
