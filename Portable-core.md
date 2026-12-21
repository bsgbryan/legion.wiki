<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Phase 23 · A portable, bounded ECS

[Home](Home) · [Architecture](Architecture) · [Next: specialization](Build-pipeline)

**Introduced in v0.1.0.** The 0.2.0 workspace keeps the same core implementation. HOS still pins the earlier revision; the [authoring library](Composition-contracts) is not part of its kernel. The core comes from HOS `f531ccc`, `src/ecs.rs`, `src/ecs/runner.rs` and `src/ecs/tests.rs` ([history](Provenance)). An entity identifies a participant; a component holds one kind of data; a system applies a rule to matching data. A query for position and inventory should find a player without requiring every door to have an inventory.

| Portable Rust without std or a global heap | Host adapter |
| --- | --- |
| Entity validity, membership, typed stores, queries, deferred operations, progress cursor | Clock, alarms, scheduler turns, channels, worker wakeups, hardware and storage |
| Caller-supplied bounded world and scratch space | Obtain storage and enforce the application budget |
| Report pending, completion or a specific fault | Decide when to resume, idle, suspend or retire the session |

The HOS starting limits are 128 entities, eight component IDs and eight systems. They are **not** a Legion ABI. Before scaling, check mask shifts, index widths, reserved values, generation wrap, queue sizes and multiplication overflow. Test the last legal slot, the next insertion and reuse after removal. Reject stale handles rather than letting an old reference mutate a new occupant.

## A turn is not a tick

1. At a completed boundary, latch the next tick’s input. Retain the last complete packet separately.
2. Traverse systems in planned order. Bound work inside expensive systems as well as between them. A collision loop may need a pair cursor; counting an entire loop as one unit does not bound latency.
3. Queue structural edits while a query is live. At a defined barrier, apply them in [canonical order](Determinism). Specify which subsequent queries see them. Do not invalidate an iterator by compacting storage underneath it.
4. On budget exhaustion retain the phase, system, iteration position and command progress. Resume, never restart. After the final barrier publish the new tick and its events together.

Proposed failure policy: preflight bounded batches where possible. If a required command cannot fit after private mutation, fault the session, expose no partial result and recover from a valid boundary. Do not silently drop the last spawn or claim rollback without reserved recovery storage.

## Layout is an implementation choice

Dense stores avoid scanning empty slots. If removing row 2 moves the last row into its place, update the entity lookup too. Independently packed position and inventory rows need a join by identity, not a zip by row number. Define observable traversal independently of compaction. Compare records against separate numeric columns for particle updates; measure joins and removals as well as sequential scans. Faster iteration is a hypothesis, not a result.

[Phase gates](Validation) include parity with the HOS adapter, not just a successful portable build.

## Using the extracted runner

`Runner::new(world)` takes exclusive ownership. `step_tick()` advances at most eight candidate rows of a single system, or eight queued operations. `Poll::Pending` means call again, not that a waker is registered. `apply` rejects changes with `TickActive` and `completed()` withholds read access while pending. `Poll::Ready` includes the first error after finishing work; earlier value edits are not rolled back. All 16 deferred slots are shared across the tick. The HOS adapter holds the active request until completion and runs its callback outside the queue lock.
