<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Phase 25 · Can a mushroom borrow a potion’s magic?

[Home](Home) · [Composition contracts](Composition-contracts) · [Validation](Validation) · [Authoring vision](Compositions)

A designer asks for a mushroom that doubles movement speed for ten seconds, refreshing rather than stacking. An agent might suggest the village haste potion. It sounds right. But the original potion has a **fixed 25% bonus**. Its only parameter is duration. Passing a new multiplier to it must fail.

Run this from the Legion 0.3.0 workspace:

```sh
cargo run --locked -p legion-composition --example discovery
```

The [example](https://github.com/bsgbryan/legion/blob/main/crates/composition/examples/discovery.rs) first supplies reviewed example contracts, including a separate `ScaledHaste` with a factor parameter. It asks for 500 logical ticks (assuming 50 ticks per second) and a factor of two. The original fails on `factor`; the extension accepts both arguments. The extension is handwritten, not generated or added to the catalog by a search.

| Request | Outcome and reason |
| --- | --- |
| Heart container | The alias finds `Pickup`. The example sets its default increase to ten. No override is needed. |
| Magic mushroom | Configure `ScaledHaste`; `Haste` cannot change magnitude. |
| Gold key | Configure `KeyedGate`; `LockedDoor` only supports silver. The new action must check and spend the selected key. |
| Blacksmith who lifts curses | `Repair` covers the repair, not curse removal. The result is partial. |
| Cursed crystal | Combine `Pickup` and `Slow` only as independent effects. They might fail separately. A shared trigger does not guarantee joint success. |
| Persistent defense | The session-only upgrade excludes persistence. An unrelated saved pickup is not a saved defense upgrade. |
| Checkpoint | Report the `hos.storage` requirement. The proposal does not grant it. |

These are checks on contracts, not a playable game, persistence test or OS integration. The hypothetical implementations, evidence and cost estimates are fixtures.

## From structured requirements to alternatives

The [Catalog API](https://github.com/bsgbryan/legion/blob/main/crates/composition/src/catalog.rs) runs on the development host. A person or future agent must still translate words into structured requirements. No model, embeddings, network service or runtime interpreter is involved.

1. **Build a view.** Supply borrowed `Entry` records and an explicit list of scopes. A host could grant foundation, project and game scopes together, or just a private game. There is no implicit inheritance or filesystem discovery. Hidden records are filtered before registration diagnostics. Rebuild the disposable index after changing definitions. Recheck approvals against the exact source revision: local `(scope, name)` pairs are not permanent identities.
2. **Discover.** `search` matches a whole case-insensitive term against names, aliases, capabilities or effects. Structured filters are conjunctive and exact. Parameter domains check types and bounds. The index starts with the shortest applicable posting list. Compositions sort before primitive categories, then by scope and name. `named` rejects ambiguous names; `inspect` uses a qualified key. A hit supplies a reason, not a safety verdict.
3. **Specify intent.** `Need` records required and forbidden effects, parameter values, participants and optionally one exact action group. Claims must hold for the full declared parameter domain. Use precise labels: “permanent maximum health increase” is not “heal”. State additional restrictions explicitly. The tool does not infer unstated intent, equivalence, or the absence of other effects.
4. **Assess.** `Context` supplies target, approved entries, granted permissions, linked code, available state, supported actions and remaining budgets. `assess` walks the dependency tree. Parts bind to local definitions unless explicitly imported. Missing, cyclic or ambiguously named selections fail. The current bridge requires direct definitions with unique selected names, not Phase 24 variant names as part targets. The same name in separate scopes remains searchable; it cannot be silently merged into a single validation namespace.
5. **Review.** `propose` tries relevant Composition roots, not arbitrary primitive combinations. It returns the request, ranked solutions, partial coverage with missing effects, rejected sets with their first diagnostics, visits, attempts and an `incomplete` flag. No definition is edited. If no entry offers an effect, proposing a new contract is a separate decision.

## When the planner stops

Defaults: 256 indexed posting visits, 256 candidate sets and one root. Increasing width explicitly permits independently validated combinations. Sizes are explored smallest first, at most one root per requested effect, subject to the existing expansion limits. The synthetic parent of a multi-root check also consumes a level and occurrence. Shared root parameter and role names receive the same binding. Use an authored wrapper for different bindings, ordering, repeated effects or transactional coupling. A requested group must match a single rule on a single leaf exactly. A checked group declaration cannot implement rollback.

`incomplete` means a limit prevented exploration. Results can still be useful, but do not claim there is no match or that the first alternative is globally optimal. Even a complete report covers only this explicit search model, not all possible Rust programs. The limits count visits and assessments, not elapsed time, input bytes or every internal operation. Bound untrusted input separately.

## Why the smallest candidate might lose

Mandatory requirements come first. Review must cover every selected definition, not just a parent. Missing evidence, unsupported targets, unconfirmed determinism and unauthorized services block selection. Phase 24 checks parameter configuration, state, actual declared rule support, ordering, aliases and cost. Multiple roots promising the same effect are rejected rather than silently applying it twice.

The default ordering minimizes declared work, then persistent bytes, then incremental code bytes. `Footprint` prioritizes incremental code, storage, then work. Ties favor fewer roots, unchanged defaults and fewer dependencies, with stable enumeration. Occurrence costs count repeatedly; already linked code adds no executable bytes. Missing estimates for unlinked code block selection. These are reviewed estimates, not measured game performance. Caller-provided review decisions are not a security sandbox or legal clearance.

**Next boundary:** [Phase 26](Reproducible-builds) adds durable IDs and binary requirements. Permanent catalog storage remains undecided. No publication, code generation, promotion or automatic integration follows from a proposal.
