<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Phase 23 · A portable, bounded ECS

[Home](Home) · [Architecture](Architecture) · [Next: specialization](Build-pipeline)

**Introduced in v0.1.0.** The 0.7.0 workspace retains this core; its fixed-role village uses a separate [specialized backend](Specialization). HOS still pins the earlier revision; the [authoring library](Composition-contracts) is not part of its kernel. The core comes from HOS `f531ccc`, `src/ecs.rs`, `src/ecs/runner.rs` and `src/ecs/tests.rs` ([history](Provenance)). An entity identifies a participant; a component holds one kind of data; a system applies a rule to matching data. A query for position and inventory should find a player without requiring every door to have an inventory.

| Portable Rust without std or a global heap | Host adapter |
| --- | --- |
| Entity validity, membership, typed stores, queries, deferred operations, progress cursor | Clock, alarms, scheduler turns, channels, worker wakeups, hardware and storage |
| Caller-supplied bounded world and scratch space | Obtain storage and enforce the application budget |
| Report pending, completion or a specific fault | Decide when to resume, idle, suspend or retire the session |

The HOS starting limits are 128 entities, eight component IDs and eight systems. They are **not** a Legion ABI. Before scaling, check mask shifts, index widths, reserved values, generation wrap, queue sizes and multiplication overflow. Test the last legal slot, the next insertion and reuse after removal. Reject stale handles rather than letting an old reference mutate a new occupant.

## Where did counter seventeen go?

Picture seventeen counters on a table. One system updates them, eight at a time. After the first two turns, how many counters can the host inspect through `completed()`?

None. Sixteen values may already have changed, but **the world is still on loan to the runner**. One row remains. That’s the difference between having done some useful work and having a result you can show someone.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Busy: First eight rows
    Busy --> Busy: Next eight rows
    Busy --> Idle: Last row and Ready
    Idle --> Idle: Apply between ticks
```

For this particular [probe](https://github.com/bsgbryan/legion/blob/main/tests/probe.rs) there are no deferred operations. When a system queues structural changes, those need their own turns after the last query. `Pending` means resume; `Ready` means check the result. Neither means “try the same input again”.

Run `make test_conformance` in the [prepared workspace](https://github.com/bsgbryan/legion#validation). Predict the last counter after one tick: it starts at 16 and the rule is `3 × value + 1`, so look for **49** on line 34 of `target/native.txt`. The first seventeen lines are the initial world. If you found 16 instead, check which boundary you sampled. [The oracle](https://github.com/bsgbryan/legion/blob/main/tests/compare.ts) checks every counter at all 65 boundaries.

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
