<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Phase 27 · Review a game change before it lands

[Home](Home) · [Compositions](Compositions) · [Reproducible builds](Reproducible-builds) · [Validation](Validation)

> Give the red crystal twenty points of maximum health. Don't heal me.

From 3/10, expect 3/30. That example resolves an ambiguity a type checker cannot. An external agent can turn the sentence into a typed edit, but the author reviews the exact result. The local tools work without a model.

## Follow one edit

From the Legion workspace on Unix:

```sh
cargo build --locked -p legion-cli
target/debug/legion project.inspect crates/composition/examples/village
target/debug/legion --json change.propose crates/composition/examples/village 'intent=Increase maximum health only' file=Game.legion 'section=variant red_crystal' key=value.amount value=20
```

1. Inspect the accepted village: five occurrences, four pinned packages. Search by meaning, then check the actual contract, supported roles, values and targets. A refreshing potion does not provide permanent haste.
2. Review line 11. Only 10 becomes 20. The comment stays, the crystal instance ending in `21` is affected, and no lock record changes. A third independent gate would instead increase state and work without another implementation.
3. Resolve assumptions and questions. Accepted decisions can be kept in `Decisions.lap`; supersede the active decision for the same field explicitly. Never save private conversations as decisions.
4. Revalidate. Even an unrelated manual comment invalidates an old proposal. Do not replay a stale change. The local process retains one proposal and one pagination cursor; a one-shot command cannot continue another process’s review.
5. Only a human at a trusted terminal should run `change.apply` with the intended edit. This builds a fresh review, not a redemption of a proposal ID. Read the actual diff before typing `APPLY`. Publication compares all inputs under the writer lock. Build and verify accepted LG26 separately. It is a requirements file, not executable gameplay.

## Read-only build evidence in 0.6.0

Use `build.plan`, `build.estimate` and `build.explain` for selected bindings, layout and rules. `build.compare` models a crystal amount without editing a file. `artifact.inspect` returns generated Rust and `artifact.verify` compares exact text, not binary identity. None of these operations accepts a path to execute or grants permission to build. Run the [trusted local comparison](Specialization) separately.

## Connecting an agent

`legion mcp ROOT` exposes 26 tools as of 0.11.0 over local stdio, including `legion_change_propose` and `legion_change_validate`. It cannot apply or recover. MCP is the transport; LAP is the authoring contract. Synchronous work cannot be interrupted by a later cancellation. Editor configuration needs separate consent. Check which tools and project information a provider can access: other shell or file tools do not inherit these restrictions.

The compiled village profile permits only two source files, the lock and optional history. Rust hosts can supply reviewed contracts. No arbitrary plugins, automatic code generation or persistent proposal database. Use a trusted local Unix directory with cooperating writers. Preserve interrupted journals for explicit terminal recovery. Atomic multi-file visibility to unrelated readers and physical power-loss durability are not guaranteed.

[Hands-on guide and optional Zed settings](https://github.com/bsgbryan/legion/blob/main/AUTHORING.md) · [LAP v1 reference](https://github.com/bsgbryan/legion/blob/main/PROTOCOL.md) · [Specialization](Specialization)

## What Did You Have in Mind?

Start at 3/10 health. Someone asks for a stronger crystal. Should ten more points take us to 3/20 or 13/20? From a trusted Legion 0.11.0 checkout with the Rust toolchain, run:

```sh
cargo build --locked -p legion-cli
target/debug/legion design.review crates/composition/examples/village 'intent=A stronger crystal' effects=max-health alternative=heal
```

The agent proposes those effect keys. The checker leaves the fork open even though only one branch has a matching contract. Remove `alternative=heal` and add `budget=1`. An incomplete search cannot justify adding new behavior. Remove the budget to recover. Try `target=gpu`: the grant and the flash have different failure rules, but neither has a reviewed GPU path.

Now let a party find the crystal. Can the second player pick it up after the first? Ask that before designing a record for each player. Propose leaving the health gain alone, but flag any conflict and wait for agreement.

**Discover generously. Reuse conservatively.** A visitor log might help us remember who picked up a crystal. Does it record pickups, or only who walked past? Check the effect and permissions before selecting it. See [what a match establishes](https://github.com/bsgbryan/legion/blob/main/AUTHORING.md#discover-generously-reuse-conservatively).

`design.packet` returns only public fixture cards and computation facts. It does not isolate an agent. See [the trial boundaries](https://github.com/bsgbryan/legion/blob/main/AUTHORING.md#independent-artifact-only-trial-future-not-run) and [protocol](https://github.com/bsgbryan/legion/blob/main/PROTOCOL.md#design-investigation--design-1). No model evaluation or captain trial result is claimed.
