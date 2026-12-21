<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Compositions: from a sentence to a game mechanic

[Home](Home) · [Authoring tools and builds](Build-pipeline) · [Validation](Validation)

**Implemented:** [Rust contracts, resolution and validation](Composition-contracts), [structured discovery and proposals](Discovery-and-reuse) and [local authoring and review](Authoring-protocol). **Still proposed:** the conversational workflow below. Legion’s primary authoring experience should be a conversation about what happens in a game. You should not need to know what an entity-component system is to ask for a crystal. You should be able to inspect every decision, correct it by hand and build without the original AI.

> When the player touches a red crystal, increase their maximum health by ten points and make the crystal disappear.

The best first response might be a question, not code:

> You’re at 3/10 health. After touching the crystal, should you have 3/20 or 13/20?

Both outcomes fit everyday descriptions of a health upgrade. Only one might fit your game. That distinction is why Legion needs to preserve what the author meant, not just what an agent happened to generate.

## The five decisions

| Decision | What it means for a developer |
| --- | --- |
| Call them **Compositions** | Give a combination of behavior a name and use it inside other Compositions. |
| Create locally; propose promotion automatically | Experiments stay in your game. When a pattern proves useful, the agent makes a case for sharing it. Nothing is published automatically. |
| Configure trust by risk | Changing a number, introducing Rust, changing shared behavior and requesting OS privileges require different authority. |
| Start with words, keep editable definitions | Read, diff, version and hand-edit the result. A future visual editor should work on the same definitions. |
| Build tools before a first-party AI | External agents use a provider-independent protocol first. An optional Legion interface can later use exactly the same operations and checks. |

## What gets a name?

A **Composition** is a named, reusable combination of behavior. It may reference components, systems, resources, rules, events, parameters, entity definitions, constraints, examples, tests and other Compositions. A component holds data; a system executes Rust code; a Composition explains how parts work together to deliver an observable result. It is not an OS permission, a Rust trait or a new kind of runtime script.

In this example, `RedCrystal` is something a player recognizes. `MaximumHealthUpgrade` is behavior another game object could reuse. A crystal, a sacred flower and a dragon’s breakfast might all use the same rule with different amounts, art and sound. Their names do not justify three implementations.

Think of a locked door the same way. A door combines collision, interaction and an open state. A locked door adds an eligibility check and a transition. A door that opens only at night and closes after 30 seconds might combine the existing door with a time condition and a timer. A specific silver key belongs to the game. See the [locked-door trace](Locked-door) for why an interaction must happen once even when the host draws twice.

Names here are examples, not a list of built-ins. Data types, components, systems, triggers, Compositions, entity definitions and whole game features are useful levels of explanation, not mandatory storage layers.

## Work through the crystal

### 1. Make uncertainty visible

| Source | What the agent can say |
| --- | --- |
| Explicit request | The player makes contact. Increase maximum health by 10. Remove the red crystal. |
| Existing convention | If the game already defines who counts as a player or how pickups persist, point to that definition and check whether it applies. |
| Unanswered | Does current health change? Does the upgrade survive a save? What if only five more points fit? Can two players collect it simultaneously? |
| Accepted choice | Record the answer and a before/after example. Do not silently turn an inference into a project-wide default. |

Ask when alternatives change gameplay, permanence, failure behavior, resource costs, ownership or trust. Reuse a clearly applicable convention for routine details and show it in the proposal. Do not insist that the author specify storage layout, invent a respawn rule or add an unrequested sound effect.

For the rest of this example, **suppose** the author chooses a single player, unchanged current health, an exact increase or no change, consumption only on success, and persistence through saves. These are example answers, not Legion defaults.

### 2. Search for meaning, then check the contract

Search for descriptions like “permanent health boost,” “heart container” and “increase health capacity.” Include negative examples: healing lost health, temporary buffs, armor and invulnerability are different effects. Similar words identify candidates; they do not prove a match.

A useful entry should tell a human and a tool what the behavior does, when to use it, when **not** to use it, who maintains it and how it was verified. Check version compatibility, dependencies, parameters, required state, reads and writes, ordering, target support, numeric limits, persistence, memory and work bounds, rights and known limitations. Separate documented promises from measurements and unverified assertions.

| Candidate | Why it might match | Decision in this example |
| --- | --- | --- |
| Healing potion | A health pickup | Reject: changes current health only. |
| Temporary boost | Raises maximum health | Reject: expires. |
| Permanent upgrade that always heals | Has the right duration | Reject unless healing can be disabled and verified. |
| Configurable maximum-health upgrade | Can add exactly 10 without healing | Reuse only if consumption, failure and save behavior also match or can be composed safely. |

The agent explains its choice. Deterministic tools check the facts they can establish. Human review and independent examples cover the gap between a well-typed program and the game the author actually wants.

### 3. Prefer the smallest change that works

1. **Reference** an existing compatible Composition unchanged.
2. **Configure** one, for example by selecting an amount of ten.
3. **Combine** existing Compositions when their guarantees fit together.
4. **Name a new local Composition** using existing primitives, such as contact, eligibility, checked modification and consumption on success. This may need no new Rust.
5. **Extend an existing implementation compatibly** if that is a better fit than a separate primitive. Check every affected consumer and obtain the relevant approvals.
6. **Propose a new Rust primitive** only when the simpler routes fail. Explain the missing guarantee, not just the missing name.

For example, an existing “consume on contact” rule is unsafe here if the stat update can fail. Merely placing those two behaviors side by side does not guarantee consumption **only on success**. Nor does deferring removal alone prevent a second contact in the same tick. The proposal must account for both cases and for an exhausted command queue. The [portable core](Portable-core) does not roll back earlier value edits on error.

### 4. Agree on observable tests before writing implementation

These are example acceptance criteria, independent of any Rust types or authoring syntax. Health is shown as current/maximum.

| Scenario | Expected result after the completed tick |
| --- | --- |
| Player at 3/10 touches one crystal | 3/20. Crystal gone. One successful collection event. |
| Two contacts with that same crystal before deferred removal | Still 3/20, not 3/30. One event. |
| Enemy makes contact | No upgrade, no successful event, crystal remains. |
| Player at 80/95 with a cap of 100 | Exact +10 cannot fit. Remain at 80/95; keep the crystal. No wrap or silent partial grant. |
| No capacity to commit required removal | No partial upgrade or consumption. Report exhaustion and allow recovery according to the agreed policy. |
| Save after success, reload and revisit | 3/20, no crystal and no second collection event. |
| Yield during processing or draw twice | No new input or partial output on yield; no duplicated event on redraw. |

If existing primitives cannot deliver the agreed failure behavior, report the gap. Do not weaken the expected result to match the implementation. Exercise normal, boundary, failure and recovery paths under all [seven validation categories](Validation).

### 5. Handle the next sentence as a change, not a restart

> Actually, let the red crystal heal five points as well.

Read the current editable definitions and manual changes first. Check the game’s healing and cap conventions. If the chosen Composition already supports that option, the proposed change might read:

- **Changed:** `RedCrystal` now restores five current health on successful collection. At 3/10 the expected result becomes 8/20.
- **Reused:** contact, exact maximum increase, eligibility, persistence and single-use behavior.
- **Untouched:** other pickups using the same Composition, art, movement, combat and unrelated hand edits.
- **Verification required:** update the crystal example, retain failure and duplicate-contact cases, and check a second consumer still behaves as before.

If the new behavior requires changing a shared primitive, say so before expanding the scope. Report what actually ran, what failed and what remains unverified. A proposed test is not a passing test.

## How a useful idea travels

Start in the narrowest scope. **Game** means a single game’s own definitions. **Project** means shared work across a project or organization. **Legion** means independently reviewed, generally reusable behavior. Reuse can cross these boundaries by reference without automatically moving a definition or changing anyone’s rights.

If several pickups use the same behavior, the agent should automatically **propose** promotion. Evidence could also be a second consumer, a general contract or a maintenance benefit. Show which consumers benefit, what stays private, how competing definitions differ, what migration costs, and whether documentation, versions, tests, performance, rights and target compatibility support sharing. A second use is evidence, not a license or an automatic threshold.

Keep the crystal’s art, story and private names local. Obtain explicit maintainer approval before moving or publishing the general rule. If promotion is declined, the local game should keep working. Never upload private project content to a model, index or shared catalog without authorization.

## When new executable behavior is necessary

Write down preconditions, effects, access, ordering, failure semantics, arithmetic, limits, compatibility and independent expected results. Propose the smallest change, document its source and permissions, run compiler and lint checks, exercise diagnostics and recovery, measure costs, inspect artifacts and compare native/Wasm execution. Repair the implementation rather than negotiating away a failed test. Present the evidence and residual risks to whoever can approve integration.

A compiler can check Rust types. A validator can reject a missing dependency. Measurements can reveal a regression on a particular machine. None of these proves that arbitrary code always terminates, that the author intended a rule, or that a contributor has authority to license it. The [trust policy and tooling](Build-pipeline) must preserve those distinctions.
