<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Validation and phase gates

[Home](Home) · [Determinism](Determinism) · [Provenance](Provenance)

Run `make test` in Legion. Install the Rust targets `aarch64-unknown-none-softfloat` and `wasm32-unknown-unknown`, Clippy, Python 3.11+ and Bun. The table covers the portable core. Separate authoring checks follow; neither fixture is a completed game engine.

| Required evidence | Current check and future obligation |
| --- | --- |
| Unit | Typed stores, entity retirement, world isolation, FIFO operations and turn boundaries. |
| Integration | A separate Rust consumer uses the public API. Run `make test BSP=rpi3` then `make test BSP=rpi4` in HOS. Frea integration is pending. |
| Performance | Bound world and store sizes and time 12,800 native operations per category. Record environment. QEMU does not measure physical Pi speed. |
| Stress | Compare 100,000 churn operations to a model and recover from deferred-command exhaustion. |
| Diagnostics | Reject wrong schemas, foreign handles and changes during a tick. HOS separately verifies scheduler ownership with compiler diagnostics. |
| Conformance | Compare 17 integer counters at all 65 tick boundaries to independent reference values in Bun and native Rust. This is not proof of arbitrary game determinism. |
| Specialization | Check the release Wasm fixture has no imports, one function export and a size under 64 KiB. Future generated games must also prove unused functionality is absent. |

## Phase 28 checks

`make test_specialization` generates nine [specialized builds](Specialization). Compare 144,432 words per executing target against an independent oracle, including withheld partial results, exact events and busy rejection. Check named native symbols, source selection, zero Wasm imports, signatures and negative controls. A native 100,000-tick idle-input batch and each stateful Bun test loop have separate one-second regression ceilings. Bare-metal AArch64 compilation is not execution. `make test_protocol` now runs 20 scenarios; `make test_licensing` audits six packages and four edges.

## Phase 27 checks

[Authoring protocol](Authoring-protocol): `make test_protocol` runs 13 black-box tests with disposable village directories. Rust tests also inject interruptions during publication and rollback. `make test_authoring` checks 145 native and Wasm observations including exact hunk bytes, costs and denied publication. On macOS arm64 with rustc 1.100.0-nightly c656540d6 and Bun 1.4.5, one optimized run took 99.2 ms for 128 native rejection/recovery cycles (budget three seconds). The stripped Wasm probe was 464,538 bytes, below 640 KiB, with no imports and one function export. These are hosted tests, not measurements of a game, editor integration, hardware durability or Pi performance.

## Phase 26 checks

`make test_manifest` compares a complete 264-byte LG26 fixture and 244-byte lock on native and Wasm against independent TypeScript expectations. The Wasm test binary measured 349,943 bytes (under 384 KiB, no imports, one function export). This is hosted build machinery, not additional game runtime code. The portable core probe remained 21,886 bytes.

`cargo test --locked -p legion-composition --test build -- --nocapture` checks every truncated prefix of a fixture, deterministic mutations, hidden invalid variant values, exact nested pins, semantic mismatch, budgets and recovery. A native debug run on `aarch64-apple-darwin`, Rust 1.100.0-nightly `c656540d6`, took 29.648 ms from synthetic source through checked decode for 255 top-level instances. The manifest was 23,624 bytes and the one-package lock 104 bytes (budgets: five seconds, 24 KiB and 128 bytes for this workload). These are not hardware game benchmarks. See [Reproducible builds](Reproducible-builds).

## Phase 25 checks

Run `cargo test --locked -p legion-composition --test discovery -- --nocapture` for the [Catalog](Discovery-and-reuse) integration tests. They cover private scope isolation, ambiguous names, dependency cycles, repeated cost, missing authority, hard constraints, ranking, overlapping effects and 100 rounds of constrained three-way planning followed by recovery. The seven village requests run in `make test`. The overlap regression originally found two solutions where one would apply a boost twice.

One native debug run on `aarch64-apple-darwin` with rustc 1.100.0-nightly `c656540d6` built an index over 10,000 already prepared entries in 44.03 ms and performed 10,000 name-plus-effect queries in 18.43 ms. Each batch must stay under five seconds. The estimated index payload was 2,763,279 bytes (under 4 MiB), counting map key/value payload and string/posting capacities, not borrowed inputs, allocator overhead, map node slack or peak temporary memory. This is a host regression test, not Raspberry Pi performance.

`make test_discovery` compares ten native/Wasm observations against independent Bun expectations, including ordering, exclusions by scope, incremental costs, exhaustion and diagnostics. With Bun 1.4.5 the optimized discovery fixture measured 190,765 bytes (under 256 KiB). Separate Composition and core fixtures measured 106,606 and 21,886 bytes respectively. All three require no imports and one function export. The runtime core remains independent of both hosted probes. These checks do not prove arbitrary code behavior or production specialization.

## Phase 24 checks

`make test` exercises domains, overrides, binding, cycles, access conflicts, failure support and budget arithmetic. The [village](Composition-contracts) is a separate consumer. Public API tests hit depth 32, expansion 256 and 256 siblings, reject one beyond each and exercise recovery. Unselected definitions cannot add rule paths or cost. Cargo metadata must show no dependencies for the core or Composition package; only the four hosted edges described in [Architecture](Architecture) are allowed.

On `aarch64-apple-darwin`, rustc 1.100.0-nightly `c656540d6`, one debug run took 21.72 ms for 1,000 pairs of rejected and successful validations of a two-child instance (three-second regression ceiling). Reproduce with `cargo test --locked -p legion-composition --test coverage repeated_recovery_budget -- --nocapture`. This is not a worst-case latency guarantee or Pi measurement.

`make test_composition` compares native and Wasm observations with independent expected values: two plans, four diagnostics and an invalid request. The optimized hosted fixture measured 105,957 bytes (under 128 KiB), versus 21,886 bytes for the separate core replay (under 64 KiB). Both require zero imports and one function export. These checks do not demonstrate game specialization, executable rollback or a production ABI.

## Evidence for a proposed Composition

Apply the same seven requirements to generated and handwritten behavior. For the [crystal](Compositions), derive the expected outcomes from the agreed examples before checking the code. Test the exact health change in isolation, then the full pickup, save and restore path. Measure work and storage against a stated budget. Flood duplicate contacts and exhaust command capacity; verify recovery. Check that invalid parameters and incompatible requirements fail with a precise cause, not a cascade. Compare canonical health, remaining pickups and ordered events after every completed tick on compatible targets. Inspect specialized outputs for unwanted systems, dependencies and host calls. These are future acceptance tests, not current results.

A report should say which revision and targets were tested, what was measured, which checks were blocked and what the tests cannot establish. A model that wrote a function and a matching test can misunderstand the same requirement twice.

## The island experiment

**Headless proof in 0.7.0; the full island is still proposed.** From a trusted Legion checkout with the tools above plus TypeScript (`tsc`) and `nm`, run `make test_world`. Before reading the output, predict whether removing the viewer should also remove the warning.

`full` exercises action authorization, dock views and optional reporting. `quiet` strips command authorization and the dock projection but retains delivery. `silent` also strips sending. All three contain a trusted test recorder, not a player-facing interface. `nm` checks the selected native functions. The Wasm checks exercise behavior, allowed exports, zero imports and a 16 KiB size ceiling; size is not evidence of removal.

Expect 600 boundaries per target and 1,160 restore comparisons **each way per profile**. At the first differing byte, compare the input flags and tick with [the oracle](https://github.com/bsgbryan/legion/blob/main/WORLD.md#11-the-ferry-oracle). Restore on the same boundary should reproduce state without repeating an event. Advance one tick to see the pending consequence. Native Rust and Bun ran on the same Mac; no browser, Pi execution or graphical view switching is implied.

 See the [Ferry contract and golden checkpoint](https://github.com/bsgbryan/legion/blob/main/WORLD.md) for the precise headless fixture. The view-switching exercise needs the later hosts. Start with a stream, a footbridge, a ferry, a witness and an operator. Add the garden, fishery and workshop only when we can explain the first queue. Fix the initial state, seeds, rules and a schedule: the crossing fails at tick 10, a trusted report arrives at 12, and the operator requests help at 13 only if warned. No other evidence arrives before 14. These numbers describe a test fixture, not universal social behavior.

| Experiment | Expected evidence |
|---|---|
| Run sealed, with no participant or renderer | At 10 the crossing is blocked. At 11 the operator still expects normal traffic. At 12 her belief changes. At 13 there is one request, not a guaranteed boat. |
| Remove the report, keeping the failure | No request at 13. If one appears, look for a planner reading global truth. Restore the report to reproduce the original trace. |
| Attach a passive viewer, skip frames and mute audio | Identical completed state and ordered events, including the report. A resident view cannot inspect private testimony merely by zooming out. |
| Join, issue a permitted command and relinquish control | Replay the accepted input at the same boundary. Preserve identity and memories. Reject a stale controller without altering state. |
| Save after 11 and restore in each direction | The in-flight report arrives once. Compare the remaining trace against uninterrupted execution. Reject incompatible data without replacing live state. |
| Switch between 2D and 3D | Compare allowed routes, sight, interactions and disclosures. A matching final position alone cannot detect a leaked shortcut. |

When traces disagree, find the first divergent completed tick. Compare pending work and knowledge sources before looking at pictures. Test-only access to private state for comparison does not belong in the observer API. [Why the report matters](Architecture#who-told-the-ferry-operator).

## Keep the smaller game regression

Replay the [door example](Locked-door) from a compatible checkpoint and input recording. Compare logical state and ordered events after each tick on native Rust, browser Wasm and the Pi targets. Vary draw frequency and scheduling without changing inputs. Locate the first divergence, not just the final score. Cross-restore in both directions and reject incompatible saves without modifying live state. These remain acceptance criteria, not results.

## Before the ferry moves

From a trusted Legion 0.8.0 checkout, try `cargo run --locked -p legion-gameplay --example evening`. Which release spot would you choose if the current changed without warning? Mira tries 4 again, reaches Reeds, then tries 5 to reach Willow. The boat can look identical before and after a decision. Save both: a committed trip resumes with motion, not another choice. `make test_river` checks the native/Wasm histories with differently timed evenings and an attachment-free control. See [the contract and limits](https://github.com/bsgbryan/legion/blob/main/RIVER.md). No browser bridge or permanent save format is implied.

What if someone is speaking when the light catches the Western Reach? Compare river probes 6 and 7. In both, Mira has agreed to listen. In 6 the speaker continues through the observation; in 7 they pause just before it. Predict tomorrow’s cloudy choice in the full profile: Willow after uninterrupted speech, the Reach after the pause. Check tag 5 and the learning bytes, too. Missing the light must not teach her it was dark. Probe 8 keeps the speech but removes the agreement. What changes?

## Something Worth Seeing

Why would Mira visit a place she has never seen in the right light? With the [Legion toolchain](https://github.com/bsgbryan/legion#readme) and a 0.9.0 checkout, run `cargo run --locked -p legion-gameplay --example story`. Willow is closed on the first evening only. Predict where she goes when it reopens.

In the silent control she explores Willow. When she hears the account she tries the Reach. In the last run look for a cloudy visit, then another trip to the Reach. What was her attachment **before** that third departure? Zero. Only the question brought her back. Clear darkness would have answered the question about this visit, not disproved an earlier observation.

Try `make test_river` on a trusted checkout. Probe 11 changes the report to Reeds. Probe 12 has cloud, then light. If a restore repeats the report, check the stage and receipt time in [RIV2](https://github.com/bsgbryan/legion/blob/main/RIVER.md#riv2--trusted-fixture-only) and resume with the next sample, not another copy of the offer. The 104-byte trusted record is not a player view or a migration of RIV1. The explorer profile omits attachment and can still investigate. These tests exercise native Rust and Wasm, not a browser host.

## The Empty Place on the Dock

Suppose the ferry regular slips past while Mira is listening to someone. Would her checkpoint differ from a morning when the regular never came? Try `cargo run --locked -p legion-gameplay --example dock` with the [Legion toolchain](https://github.com/bsgbryan/legion#readme) at 0.10.0.

The narrator rewinds to the same dawn. Watching the empty landing produces Absent; listening produces Unknown, even when someone walks past. The two listening records must match, all 136 bytes. When the regular returns after a watched absence, look for the original unanswered tick. Recognizing someone today cannot tell you where they were yesterday.

Run `make test_river`. Compare cases 14 and 15 at byte 129 after the middle sample, before closing. If both have complete coverage, check that speech overlaps an accepted exchange. Case 20 moves the arrival to closing: it must still count. See the [contract and measurements](https://github.com/bsgbryan/legion/blob/main/RIVER.md#dock-verification). The regular profile covered 1,818 boundaries on each target and 11,970 restores each way. This trusted probe is not a camera, browser test or permanent save format.

## Design reports

Run `make test_protocol` for CLI/MCP packet parity, decision supersession, stale constraints and error recovery on disposable copies. `make test_authoring` compares native/Wasm observations against independent expected results, including the unresolved choice and unsupported GPU. `make test` also runs withheld-card, bounds, stress and omission controls. These check deterministic tooling, not how well a model understands the request. [Try the fork](Authoring-protocol#what-did-you-have-in-mind).

[Did we help the author?](https://github.com/bsgbryan/legion/blob/main/AUTHORING.md#did-we-help-the-author) is a separate research question. A build can pass while an author loses control of a decision. Compare results by task and audience, keep failures visible and never require live model access to run the software tests.
