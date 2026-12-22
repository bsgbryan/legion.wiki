<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Architecture: selection, simulation and presentation

[Home](Home) · [Worked example](Locked-door) · [Phase gates](Validation)

**Implemented through 0.3.0:** the [Catalog](Discovery-and-reuse) indexes explicitly visible contracts, checks candidates and ranks bounded reuse proposals; the hosted `legion-composition` library builds an in-memory [plan](Composition-contracts). Its owned collections are for development machines. The `bsgbryan-legion` core does not import it, allocate those collections or execute plans. Both packages have empty dependency lists.

**Implemented in 0.5.0:** [LAP v1](Authoring-protocol) adds two hosted packages. The dependency edges at that revision were `legion-cli` → `legion-authoring` → `legion-composition`. MCP and CLI share a dispatcher; only a trusted host can publish. Neither the portable ECS nor gameplay depends on an editor or model.

**Implemented in 0.4.0:** [offline builds](Reproducible-builds) resolve explicit modules against selected, pinned implementations. LG26 and host feasibility plans are data, not executables.

**Implemented in 0.6.0:** [Village specialization](Specialization) adds CLI → compiler → authoring alongside the earlier edges. Portable gameplay, core and Composition have no package dependencies. The generated fixed-role simulation directly calls selected Rust transitions without importing the general ECS runner or hosted tools.

**Proposed general pipeline.** A game selects functionality as data. Only ahead-of-time compiled Rust systems execute gameplay. A host supplies inputs to a private session and presents its results. A test harness should be able to replace the display, audio device and clock without changing any gameplay decision.

```text
Readable description → canonical compact binary ┐
Reviewed Rust catalogs + target limits ────────┴→ hosted planner
                                                   ↓
                                      selected Rust + storage plan
                                         ↙                  ↘
                            linked AArch64 game          Wasm game
                                  ↕                         ↕
                                HOS                   Frea via typed SDK
```

## Before the build

The author describes outcomes. An agent proposes [Compositions](Compositions), preserves manual edits and explains unresolved choices. The accepted definitions and pinned dependencies are build inputs. The [composition tools](Build-pipeline) must be usable independently of the conversation. The compiler should never need a model to rediscover which rules the author accepted.

## Three lifetimes

1. **Build:** resolve schemas, requirements and system order. Generate specialized code once per target. The manifest is not an executable. The Wasm artifact already contains the gameplay; browser translation of Wasm to machine instructions is not a runtime game compiler.
2. **Session:** validate a compatible level, limits and seed. Create independent state in supplied storage. Two sessions may share immutable assets, never a mutable random generator or command queue. Reset need not rebuild.
3. **Tick:** accept one normalized command batch, run bounded work to completion, commit changes, then expose ordered events and a presentation packet. A render frame may repeat a packet or skip a drawing opportunity. Neither advances the world.

## Alternatives and costs

| Alternative | Attraction | Decision and cost |
| --- | --- | --- |
| Interpret scripts or dispatch JavaScript systems | Fast mechanic edits | Reject a second gameplay execution model and host crossings. New mechanics need a trusted Rust change and rebuild. |
| Ship the entire catalog with a runtime selector | Universal artifact | Specialize instead. Check omitted code and data; track extra variants and build time. |
| Run Wasm on both hosts | One binary | Link native code on HOS first. Avoid a bare-metal Wasm runtime; pay for two backends and replay checks. |
| Give the renderer world access | Flexible queries | Pack bounded outputs instead. This can cost copies but permits storage changes and prevents renderer writes from becoming gameplay. |
| Require identical rendering | Screenshot comparison | Require identical gameplay instead. Displays and visual fidelity can differ. |

A manifest cannot make an unsafe catalog safe. Review extensions like application code. A linked game is not a sandboxed process, a requested service is not permission, and determinism alone does not provide networking, rollback or cheat prevention. No requirement puts every HOS service into an ECS.

## Who told the ferry operator?

**The Ferry in 0.7.0 proves a small part of this story.** Run [the headless test](Validation#the-island-experiment) for typed testimony and one decision. Richer planning, language and social models remain design exercises. Suppose the bridge goes down at dawn. The operator is around the bend. Before the first passengers arrive, what could possibly make her put a second boat in the water?

```mermaid
sequenceDiagram
    participant W as World
    participant A as Witness
    participant B as Operator
    W->>A: Crossing fails within sight
    A->>B: Report the closure
    B->>B: Weigh source and prior evidence
    B->>W: Request another boat
```

Erase the message. The bridge is still down, but in this example the reason to call for help is gone. A renderer can omit a line of speech. It cannot erase the report.

### Give residents something to talk about

Model agents as entities with selected capabilities, not a mandatory character hierarchy. Perception limits what an individual can learn. A memory can distinguish a firsthand observation from an old rumor, retaining source, time and confidence. Relationships, needs, preferences and promises inform goals. A bounded planner considers available actions; it cannot grant itself a boat. The world checks the request against actual ownership, availability and conditions.

A reported closure can outlive the closure. Repair the bridge while the witness is walking to the dock. The operator can now sincerely repeat something false. Asking her what she believes and inspecting the bridge should give different answers. An omniscient dialogue lookup would erase that distinction.

Separate **knowledge**, **intent** and **expression**. An agent can warn another through a structured event without generating a sentence. The same intention can inform a permitted participant through text, speech or an icon. If ambiguity or language comprehension affects a decision, model that in the simulation too. A missing translation must not turn a refusal into a promise.

Use compiled rules for decisions and communication, with no runtime model dependency. A procedural grammar and reviewed authoring assistance are possible starting points. Free-form model output cannot reliably guarantee faithful meaning. Runtime realization would need separate approval, privacy and disclosure rules, bounded costs and an offline fallback. Never let generated speech create facts, commands or memories.

### How much work happens while she waits?

Compare reconsidering every goal every tick with waking on a relevant report or scheduled departure. Give each decision bounded work, explicit tie-breaking and a resumable cursor. Specify limits for retained evidence, contacts, messages and planning. Test the last free slot, the first rejection and recovery. Forgetting a promise is a behavioral choice, not a convenient response to memory pressure. Distance from the camera cannot choose how carefully a resident thinks.

[Try the island experiment](Validation#the-island-experiment) · [Follow a fire through the hosts](Hosts#one-fire-many-expressions) · [Core execution](Portable-core) · [Build selection](Build-pipeline)
