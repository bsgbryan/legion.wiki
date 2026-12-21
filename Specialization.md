<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Phase 28 · The disappearing blacksmith

[Home](Home) · [Authoring protocol](Authoring-protocol) · [Requirements](Reproducible-builds) · [Validation](Validation)

Remove the blacksmith. Does the game still allocate a till? Can a repair request still take money? Did the machine code change? These are different questions, so Legion checks them separately.

## Try the experiment

From a trusted Legion 0.6.0 checkout run `make test_specialization` with Rust nightly, Clippy, Python 3.11+, Bun, Make, `nm`, and the bare-metal AArch64 and freestanding Wasm targets installed. This is a trusted compiler invocation, not an agent tool. Compare `target/phase28/village/` with `target/phase28/no_smith/` and `target/phase28/rebalanced/`.

1. Inspect `selection.report`. Each occurrence has a stable ID, an implementation, storage binding and checked rule order. Two doors use the same code but different keys. The village has five occurrences and seven rules.
2. Read `memory.report`. The village uses 52 bytes for its state and 72 including scheduling and content. Removing the smith drops three four-byte values. Generated Rust asserts actual layout. Declared costs are separate estimates.
3. Look at `simulation.rs`. Rules are direct calls, not interpreted strings. The compiler accepts only known pins and role pairs and verifies the complete rule path sequence against the accepted game. It does not splice author text into source. An unsupported request fails rather than falling back to a runtime interpreter.
4. Compare `requirements.lg26` and `content.txt`. Rebalancing the crystal from 10 to 20 must change replay requirements but leave generated Rust and both Wasm artifacts byte-identical. The timed potion duration is not a replaceable slot.
5. Inspect the test evidence. The no-smith case omits the repair call and linked native repair symbol and rejects repair input. On macOS arm64 with rustc 1.100.0-nightly c656540d6 and Bun 1.4.5, stateful Wasm measured 16,586 bytes with the smith and 16,325 without. Smaller size alone is not proof of omission.

## A completed tick, not a partially visible world

Submit input once. Each turn executes at most one rule. While busy, the simulation rejects more input and hides state and events. Each rule has room for at most one event, so eight reserved slots suffice. The saved crystal flag and health grant commit together. Exhaustion leaves both untouched; losing a sparkle does not undo success. Haste expires before refresh on the same tick. A full till or closed shop must not charge the buyer.

The TypeScript oracle predicts logical values independently. Native and Wasm tests cover 1,003 ticks per build, including a refresh on the expiry boundary. A separate Wasm wrapper exposes reset, submit, step and read to exercise individual yields. The fixed-role backend does not use the general ECS runner. No game renderer, durable save I/O, production ABI, arbitrary extension loading or board execution is implied.

[Build matrix, input bits, limits and measured budgets](https://github.com/bsgbryan/legion/blob/main/SPECIALIZATION.md) · [Next: host integration](Hosts)
