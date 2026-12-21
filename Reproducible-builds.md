<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Phase 26 · Reproducible game requirements

[Home](Home) · [Discovery](Discovery-and-reuse) · [Format specification](https://github.com/bsgbryan/legion/blob/main/FORMAT.md) · [Validation](Validation)

Run `cargo run --locked -p legion-composition --example build_game` from the Legion workspace. In 0.5.0 the [authoring tools](Authoring-protocol) also expose `lock.propose_update`, `manifest.build` and `manifest.verify` without rewriting accepted inputs. The [village](https://github.com/bsgbryan/legion/tree/main/crates/composition/examples/village) uses four pinned packages, five instances and seven ordered rules. Its two gates share an implementation but pay separate storage and work costs. The example builds in memory; it does not write a new lock or compile a game.

## What should appear in a diff?

Change the red crystal from ten points to twelve. The definition changes and the resolved gameplay bytes change. The package pins should not. Rename a section alias and its stable ID remains the same. Reorder the scene and the accepted game still has the same bytes. Change a leaf implementation revision and just that package line changes, not every consumer of it.

`Game.lock` has one LF-terminated line per selected ID, including source and implementation revisions and sorted direct dependency IDs. All lines sort by durable ID regardless of root status. Dense binary indexes never enter the lock. The format has no timestamps, counts or summary hash to create unrelated churn. Cargo’s `--locked` flag controls `Cargo.lock`, not this game lock.

- **Resolve:** supply one authorized offline declaration per package ID. Parse the root and explicit modules. `Lock::resolve` proposes the exact reachable closure. No directory scan, latest-version search or download occurs.
- **Build:** parse the committed lock and call `Project::build`. Missing pins, cycles, changed revisions and unpinned nested parts are errors. The trusted provider must bind revision labels to immutable material. The lock cannot detect a provider reusing a label for different bytes.
- **Update:** inspect `Lock::propose_update`, including both changed records and transitive consumers from the old and new graphs. Accept the replacement explicitly or retain the old lock. No source edit is implicit.

## What the compiler will receive

A restricted UTF-8 source language selects reviewed Rust contracts, named variants and instances. It does not run scripts. `Document::replace` preserves unrelated bytes; `canonical` is a separate normalized rendering, not an editor save operation. `Project::locations` links IDs to modules and sections; field locations are available on the document.

LG26 v1 uses a fixed header and four packed sections: tick and costs, pinned dependency graph, configured occurrences and semantic execution order. IDs survive renames. References inside the graph use dense indexes. The manifest refers to pinned contracts rather than duplicating their Rust implementations or carrying the entire Catalog. It requires those contracts for a trusted build.

The decoder verifies framing and structure without trusting the writer. Compare against independently accepted requirements (`decode::checked`), then verify the actual target against current approvals (`Host::plan`). Neither an ID nor a successful parse confers authority. Native and Wasm plans can have different implementation support and budgets; neither may silently change gameplay. Only explicitly approved configurable slots can qualify as content-only replacements. Pin changed authoritative data for replay. Presentation assets and save migration are separate concerns.

**Still ahead:** agent integration, specialization, linked native and Wasm games, host SDKs and actual replay across hosts. Smaller manifest bytes are a build-time result, not evidence of faster gameplay.
