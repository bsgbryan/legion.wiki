<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Who decides, who checks, and what gets built?

[Home](Home) · [Compositions](Compositions) · [Runtime architecture](Architecture) · [Validation](Validation)

**Current boundary:** [Phase 24](Composition-contracts) resolves and validates Rust descriptions. [Phase 25](Discovery-and-reuse) adds deterministic search, inspection, assessment and bounded reuse proposals. [Phase 26](Reproducible-builds) builds pinned requirements. [Phase 27](Authoring-protocol) implements the deterministic review workflow for the village. [Phase 28](Specialization) compiles the supported village bindings into Rust. Conversational interpretation belongs to an external agent. A person explains what they want. An AI agent can interpret that request and propose a change. Deterministic tools check the proposal. Project policy determines who may accept it. A game must not depend on access to the model that helped create it.

## Four things worth keeping separate

| Concern | Example from the [crystal](Compositions) | Why it matters |
| --- | --- | --- |
| Intent | “A red crystal gives ten more points of maximum health.” | Keep the purpose, not a private transcript. |
| Resolved choices | At 3/10 finish at 3/20. Consume once on success. Persist through saves. | Record explicit requirements, accepted defaults, relevant conventions, examples and outstanding questions. |
| Editable Composition | `RedCrystal` references a compatible, pinned `MaximumHealthUpgrade` with amount 10. | Review the actual dependencies, data, source, configuration and tests in version control. |
| Derived binary manifest | Compact input for the build, derived from accepted choices and pinned inputs. | Regenerate and verify it without prompt replay. Never require hand-editing binary data. |

These are responsibilities, not a requirement for four files. A model may make different suggestions tomorrow. Rebuilding yesterday’s accepted game must use the accepted definitions, code, resources, dependency versions, tools and target configuration, not tomorrow’s suggestion. Record enough information to explain changes. Reproducible inputs and deterministic gameplay are separate obligations; neither alone proves byte-identical binaries.

Natural language is the primary interface, not the only one. A developer can inspect a diff, edit a number or replace a reference directly. The next request starts from those edits. If the description and definition disagree, surface the conflict instead of overwriting either. A visual editor, when appropriate, should edit the same definitions and pass the same checks. If it cannot represent a manual change, preserve it or decline the edit rather than silently discarding it.

## Deterministic tools first

Compare the [implemented LAP operations](Authoring-protocol) with the broader goals below. These are proposed responsibilities, not command names, a wire format or a dependency on one editor.

| Operation | Evidence returned to the caller |
| --- | --- |
| Discover | Candidates in permitted scopes, their origin and versions, and positive and negative examples. Semantic ranking can suggest candidates; it cannot certify them. |
| Inspect | Contracts, requirements, dependencies, consumers, cost evidence, rights, limitations and target support. |
| Propose | A reviewable change against a known revision. Show reuse, new code, affected consumers, assumptions, unresolved questions and required approvals without applying it. |
| Validate | Deterministic diagnostics for the same inputs, explicit failures and missing evidence. Distinguish a policy denial from a compiler failure. |
| Build and verify | Target artifacts, selected implementation, measured costs and test results tied to accepted inputs. Never substitute a new dependency silently. |

Extend the provider-independent authoring protocol as further operations become available. An editor agent, a local model and a future first-party Legion interface should all use the same tools. Keep model-specific conversation and discovery separate from validation. A first-party interface is optional and gets no extra authority. An author who stops using AI must still be able to inspect, edit, validate and rebuild the project.

## Configurable trust boundaries

Policies can be stricter for a shared project than for a private prototype. The following illustrates what a policy might allow, **not a grant of permission**. Missing or unclear policy means stop at a proposal. An agent may not change its own permissions, treat generated tests as approval or use a low-risk data edit to introduce executable work.

| Change | Example | Boundary |
| --- | --- | --- |
| Local data or Composition | Adjust an approved upgrade from 10 to 12. | Automate only if policy allows that scope and the new value passes validation. |
| New executable behavior | Add a Rust primitive for an effect that existing rules cannot express. | Require permission to generate, build, run and integrate it at each applicable stage. Treat new code as untrusted until reviewed under policy. Approval to edit data is insufficient. |
| Shared behavior | Promote a local upgrade or change a rule used by several games. | Show consumers, migration, budgets, compatibility and rights. Require explicit maintainer approval for promotion and sensitive shared changes. |
| Licensing or distribution | Share a private project definition in Legion. | Verify origin and permissions. New licensing boundaries need explicit human approval. Never infer publication rights from reuse. |
| Privileged host work | Request persistent storage or change an HOS service. | Require human approval for privileged work. The host independently grants or denies actual service access. |

Validate data separately from executable extensions. A reviewed manifest cannot make arbitrary Rust safe. Bound work, storage and arithmetic, reject unexpected imports and dependencies, and treat native code linked to HOS as part of the kernel trust boundary. On failure preserve the last accepted state, explain the failing requirement and propose a repair. Never weaken a test or silently escalate privileges to finish a task.

## What ships

Aim to specialize approved Rust systems ahead of time, including only required behavior. HOS links native code; Frea treats Wasm as a [black-box simulation](Hosts). Hosts supply ordered inputs, pacing and presentation. No AI inference, prompt replay, runtime rule interpreter, JavaScript gameplay systems, arbitrary plugins or per-entity host calls. A new rule may need a new build. Changing a sprite should not change the authoritative result. Verify [strict gameplay determinism](Determinism) rather than assuming it follows from using Rust.

## Proposed sequence, not a release commitment

Phase 23 delivered the [portable core](Portable-core). Phase 24 delivered [Composition semantics](Composition-contracts) and four worked mechanics. Phase 25 delivered [structured discovery and reuse](Discovery-and-reuse). Phase 26 delivered [resolved definitions and binary manifests](Reproducible-builds). Phase 27 delivered [agent tools and human review](Authoring-protocol). Phase 28 delivered [closed village specialization](Specialization). Develop deterministic operations before building an AI interface around them.

Bryan Maynard chose a persistent, observable world as the first shared destination. **Design the world contract before the host interface.** Otherwise a convenient first function like “advance one player frame” might accidentally require both a player and a display.

| Phase (30–32 proposed) | Question | Evidence |
|---|---|---|
| 29 · [World contract](https://github.com/bsgbryan/legion/blob/main/WORLD.md) | What persists when nobody is connected? | 0.7.0: [the headless Ferry](Validation#the-island-experiment) tests time, identity, knowledge, participation, bounded work and compatible restore. Handwritten proof, not new manifest lowering or a production ABI. |
| 29.5 · [A Life of Her Own](Validation#before-the-ferry-moves) | Does a remembered evening affect a later choice? | 0.8.0 headless river, separate from F29 and production hosts. |
| [Something Worth Seeing](Validation#something-worth-seeing) | Can a report change a route without creating affection? | 0.9.0: optional headless inquiry, RIV2 and replay probes. |
| [The Empty Place on the Dock](Validation#the-empty-place-on-the-dock) | When is a vacancy evidence? | 0.10.0: one routine, coverage and experimental RIV3. |
| [What Did You Have in Mind?](Authoring-protocol#what-did-you-have-in-mind) | Can we distinguish missing evidence from missing behavior? | 0.11.0: hosted design reports, not a GPU backend. |
| 30 · [Frea](Hosts#frea-as-a-black-box-client) | Can a browser join, present and leave safely? | Versioned Wasm interface and typed SDK, real browser tests, ordered input, permitted views, recovery and measured transfer costs. Review migration separately. |
| 31 · [HOS](Hosts#hos-application-boundary) | Can a native host run the same rules within its limits? | Application lifecycle, explicit grants, bounded scheduling, checkpoint handoff and both emulated boards. |
| 32 · [Persistent island](Validation#the-island-experiment) | Does the same history survive a change of perspective? | Unattended, observed and inhabited runs; native and browser cross-restore with authorized 2D and 3D views. |

The island needs neither a quest nor a GPU driver. Nested simulations, branching histories, optional language realization, shader generation and accelerated physics are research questions, not dependencies of Phase 29.

**Consult Bryan before permanent catalog storage, changing durable identity or incompatible format changes.** The [v1 specification](https://github.com/bsgbryan/legion/blob/main/FORMAT.md) defines the current build inputs, ordering and binary layout.
