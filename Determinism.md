<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Strict gameplay, platform-specific presentation

[Home](Home) · [Door trace](Locked-door) · [Replay tests](Validation)

**Approved requirement, not a demonstrated guarantee.** Given compatible rules and gameplay data, the same initial logical state, seed and ordered tick-indexed inputs must produce identical canonical authoritative state **and ordered gameplay events after every completed tick** on every supported target. There is no tolerance for a near miss in a hit test. There is no requirement for equal pixels, frame times, addresses or audio waveforms.

## Draw the boundary at the decision

A spark may drift differently on two GPUs. If it can ignite grass, the simulation must compute the ignition using authoritative data. A renderer may then draw ten sparks or none. Similarly, animation completion cannot decide when an attack ends. Give the rule a tick duration and let the host visualize progress.

A physical key arriving near a deadline may land in different ticks on two devices. Record the **normalized** batch, not the wall-clock interrupt time. The replay promise starts at equal batches. Specify player and action order, quantization, held versus edge semantics and the meaning of no input. Do not treat an unavailable batch as an implicit neutral batch on just one host.

## Rules the implementation must pin down

| Source of drift | Required control and a useful adversarial case |
| --- | --- |
| Arithmetic | Fix widths, units, intermediate range, overflow, shifts, division and rounding. Prefer integers or specified fixed point for collisions. Test negative half steps and exact edges in debug and optimized builds. |
| Time | Fixed simulation steps; never integrate render delta. Split the same tick across different budgets and pauses. |
| Randomness | Specify generator, version, seed expansion, stream IDs and draw order. Save stream progress. Extra cosmetic draws cannot advance the loot stream. |
| Traversal | Define stable entity and system order and ties, including after deletion and reuse. Perturb insertion and packing where logical order is unchanged. |
| Deferred edits | Define barriers and a total command order, for example system rank, stable issuer ID, then local sequence. Specify conflicts such as remove versus update. Reverse worker return order in tests. |
| External results | Exclude ambient clock, device state and unrecorded I/O. If a result matters to rules, define and record it as an ordered input, not a race with a callback. |

Those are constraints, not a selected numeric format or generator. A planner can check declared conflicts; it cannot prove arbitrary trusted Rust obeys these rules. Review systems and compare traces.

## Checkpoints are not heap images

At a completed boundary encode game and rules identity, gameplay content versions, schema, tick, logical entities and memberships, resources, timers, random streams and any future-affecting work. Include allocation or generation state if it affects future identities. Order fields and records canonically, with explicit byte order and lengths. Exclude padding, pointers, GPU objects, worker IDs, host leases, profiling data and boot-local handles.

Validate compatibility, bounds, references and capacities into staging storage before replacing live state. Reject an unsupported version or insufficient staging space without changing the current session. Rebuild derived caches, invalidate old views, rebase host pacing and resume at the next tick. Do not replay the last cue as a new event. Version migrations require explicit tests; neither a matching ABI nor deterministic execution guarantees save compatibility.

## A checkpoint you can inspect

In the [Ferry proof](https://github.com/bsgbryan/legion/blob/main/WORLD.md#10-ferry-checkpoint-candidate-f291), byte 40 is the low byte of a little-endian delivery tick. At 11, with reporting enabled, expect 12. After delivery expect zero. The operator now remembers the warning; the pending message has gone. Restoring either record must not produce a fresh event until the next tick. [Run the experiment](Validation#the-island-experiment). This is evidence for one closed schedule, not arbitrary saves.

## Diagnose the first difference

Keep fixture identity, seed and batches. Compare canonical bytes and ordered event lists tick by tick; digests can locate a candidate mismatch, but inspect the actual differing fields. Report the earliest tick, entity/component or event index, expected and observed values, target, plan and toolchain. Replay from the preceding good checkpoint. If state matches but events differ, check emission order before debugging the renderer.

[Host contract](Host-ABI) · [Platform responsibilities](Hosts)

## Move the warning

A predictable answer need not be a scripted answer. Give the operator the report at 12; the one decision opportunity is at 13. Move the delivery to 17 and predict 18 before running the test. Withhold it, or hold the decision, and no request follows. Test the predicted times; never put those answers into the decision rule, even for a prototype. In [the river experiment](Validation#before-the-ferry-moves), move dusk instead.
