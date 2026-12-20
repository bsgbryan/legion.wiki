<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Validation and phase gates

[Home](Home) · [Determinism](Determinism) · [Provenance](Provenance)

Run `make test` in Legion. Install the Rust targets `aarch64-unknown-none-softfloat` and `wasm32-unknown-unknown`, Clippy, Python 3.11+ and Bun. The checks apply to the compiled core, not a completed game engine.

| Required evidence | Current check and future obligation |
| --- | --- |
| Unit | Typed stores, entity retirement, world isolation, FIFO operations and turn boundaries. |
| Integration | A separate Rust consumer uses the public API. Run `make test BSP=rpi3` then `make test BSP=rpi4` in HOS. Frea integration is pending. |
| Performance | Bound world and store sizes and time 12,800 native operations per category. Record environment. QEMU does not measure physical Pi speed. |
| Stress | Compare 100,000 churn operations to a model and recover from deferred-command exhaustion. |
| Diagnostics | Reject wrong schemas, foreign handles and changes during a tick. HOS separately verifies scheduler ownership with compiler diagnostics. |
| Conformance | Compare 17 integer counters at all 65 tick boundaries to independent reference values in Bun and native Rust. This is not proof of arbitrary game determinism. |
| Specialization | Check the release Wasm fixture has no imports, one function export and a size under 64 KiB. Future generated games must also prove unused functionality is absent. |

## The shared-game milestone

Replay the [door example](Locked-door) from a compatible checkpoint and input recording. Compare logical state and ordered events after each tick on native Rust, browser Wasm and the Pi targets. Vary draw frequency and scheduling without changing inputs. Locate the first divergence, not just the final score. Cross-restore in both directions and reject incompatible saves without modifying live state. These remain acceptance criteria, not results.
