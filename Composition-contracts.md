<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Phase 24 · From a crystal to a village

[Home](Home) · [Authoring vision](Compositions) · [Validation](Validation)

A player at 3/10 health picks up a red crystal. The intended result is **3/20**, not 13/20. What if the game can increase maximum health but cannot remember that the crystal disappeared? The player could collect the same upgrade again after loading. That is why the example requires one all-or-nothing group for the gameplay effects, while a missing sparkle is harmless.

## Try it

From the Legion 0.2.0 workspace, run:

```sh
cargo run --locked -p legion-composition --example mechanics
```

The [Rust example](https://github.com/bsgbryan/legion/blob/main/crates/composition/examples/mechanics.rs) validates a village with a declared total of 48 bytes and nine work units. It prints six ordered rule paths and then deliberately breaks each mechanic:

| Paths under `town/` | Intended behavior | Rejected change |
| --- | --- | --- |
| `door/unlock` | Spend a silver key and unlock together | Missing state |
| `pickup/collect`, `pickup/sparkle` | Increase maximum health once; presentation is optional | Unsupported action group |
| `potion/expire`, `potion/drink` | Expire before refreshing a nonstacking 500-tick boost | Ambiguous access |
| `shop/trade` | Check eligibility, then charge and repair together | Missing state |

The example checks some outcomes with handwritten Rust. The validator does not play the village or verify a save implementation.

## Reuse without inheritance

1. A `Composition` defines reusable behavior. `Pickup` can expose a typed amount and participant roles. A definition can also combine smaller definitions through `Part` entries, as `Village` does.
2. A `Variant` such as `RedCrystal` names a configuration of one definition. It cannot redefine the rules. A definition default is overridden by the variant, then by a local use. Each supplied value must be valid even if another layer replaces it.
3. An `Instance` selects a root and binds roles to participants. A child maps its roles to parent roles and takes literal arguments or explicitly forwarded parent values. Changing one occurrence does not edit its siblings.

`resolve` checks the shared definition and variant namespace, then expands only reachable uses. It rejects recursive references, including those through variants. Limits are 32 levels and 256 occurrences, counting the root. A path such as `town/pickup` identifies a use for review, not an ECS handle or permanent identifier.

## What validation establishes

Call `validate(definitions, variants, instance, environment)` with borrowed inputs. It resolves the root and returns either a `Plan` with the tree, rule order and total declared cost, or one `Diagnostic` with path, reason and subject. Fix the first error and retry. For example, `town/pickup/collect` with `unsupported action group` and subject `Atomic` calls for checking the exact group, not silently downgrading its failure mode.

- The environment supplies initial state, incoming events, predicates, supported action groups and inclusive byte and work budgets. Zero means zero. Checked sums count every selected occurrence. Estimates are not measurements.
- A role-bound component or resource must have one provider. A nested part can supply it. Availability is not permission to access it: the using definition must declare it. Aliases are compared after binding.
- A rule describes a native action or a trigger with conditions and actions. Emitted events do not automatically become inputs in the same tick. This API does not run callbacks or interpret scripts.
- Each definition may have up to 256 rules and parts combined. Use `after` between siblings to order entire subtrees. A dependency path must order conflicting reads and writes, even across different triggers. Independent ready siblings use lexical order for reproducibility. A cycle leaves work blocked.

| Failure contract | What the implementation must do |
| --- | --- |
| `Independent` | Continue after a failed action. |
| `Conditional` | Stop on failure; keep earlier successes. |
| `Atomic` | Apply all required effects or none. |
| `BestEffort` | Allow optional presentation to fail; no authoritative writes or gameplay events. |

Support must match the exact ordered action names and failure policy. Two separately supported actions are not evidence of a transaction. The caller supplies these declarations; neither them nor the `Assurance` notes prove executable safety, rollback, authority or timing. The [portable ECS](Portable-core) has no general transaction guarantee.

## Where this stops

This is an in-memory Rust API for development. The [Phase 25 Catalog](Discovery-and-reuse) builds on it without choosing a persistent schema, binary manifest, compiler, AI provider or host ABI. The [proposed pipeline](Build-pipeline) still requires consultation with Bryan before manifest design. The Wasm probe tests agreement on selected observations, not a runtime dependency for Frea or HOS.
