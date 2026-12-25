<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Legion: a world of its own

**HOS is a bare-metal runtime for Legion. Frea is a browser runtime for Legion.** That’s Bryan Maynard’s vision. The hosts may draw different rivers; they shouldn’t tell different histories. Today HOS pins the portable core and Frea has browser experiments, not a shared production host contract.

Leave an island alone overnight. Come back to find a long queue for the ferry. Did the bridge fall? Who knows? Did the ferry operator hear about it before you did?

Bryan Maynard’s goal for Legion is to describe and run worlds whether you play, watch or leave them alone. Start with [the island](https://github.com/bsgbryan/legion/blob/main/ARCHITECTURE.md#a-world-without-a-player), [follow a warning](Architecture#who-told-the-ferry-operator), then [try to catch a leak](Validation#the-island-experiment). The headless warning now runs in native Rust and Wasm. The larger island and its graphical hosts are still proposals. The [roadmap](Build-pipeline#proposed-sequence-not-a-release-commitment) separates them from what runs today.

[What Did You Have in Mind?](Authoring-protocol#what-did-you-have-in-mind) asks why a stronger crystal might need a question rather than a patch.

[The Empty Place on the Dock](Validation#the-empty-place-on-the-dock) lets you change who walks past without changing what Mira knows. Try the 0.10.0 headless experiment.

[Something Worth Seeing](Validation#something-worth-seeing) asks why Mira visits the same bend three times when her attachment to it is still zero. Try the headless 0.9.0 experiment.

In 0.8.0, [follow Mira to the bend](Validation#before-the-ferry-moves). What happens when the current changes but her chart does not?

## A game you can describe

“Give the player ten more points of maximum health when they touch a red crystal.” Should the crystal heal them too?

Start with **[Compositions: from a sentence to a game mechanic](Compositions)**. Follow one idea through clarification, reuse, tests and a change of mind. Then [try a locked door](Locked-door) to see why drawing twice must never collect an item or spend a key twice.

**Legion 0.11.0** combines the [portable ECS](Portable-core) with a separate Rust library for [Composition contracts](Composition-contracts). Try the village example to see four mechanics resolve into a single ordered plan. The contract checker stops at a plan. The village compiler takes the next step. Try [discovery and reuse](Discovery-and-reuse) to see seven requests checked against the village. [Build the village manifest](Reproducible-builds) from editable definitions and a deterministic lock. Use the [authoring protocol](Authoring-protocol) to inspect and propose edits through a local CLI or external agent. Run the [specialization matrix](Specialization) to see actual gameplay compiled for native Rust and Wasm. The first-party conversation UI and Frea SDK remain future work.

**Try a prediction.** A gate opens on the third rule of a seven-rule tick. Should the player be able to see it yet? [Trace a tick through both Rust APIs](https://github.com/bsgbryan/legion/blob/main/ARCHITECTURE.md) or [see what happens when we remove the repair shop](Specialization).

| Question | Design page |
| --- | --- |
| How does an agent decide whether to reuse or write code? | [Compositions](Compositions) |
| What belongs in the game, compiler or host? | [Architecture and tradeoffs](Architecture) |
| How can a tick span several scheduler turns? | [23 · Portable core](Portable-core) |
| How does a readable game description become executable? | [Authoring tools, trust and builds](Build-pipeline) |
| What must agree exactly, including after a restore? | [Determinism and saves](Determinism) |
| Which calls and errors cross the boundary? | [Typed host contract](Host-ABI) |
| How do Frea and HOS use the same rules? | [Host integration](Hosts) |
| What would demonstrate that it works? | [Island experiment and phase gates](Validation) |
| Who made the decisions and what terms apply? | [History and provenance](Provenance) |

The [HOS companion page](https://github.com/bsgbryan/hos/wiki/Legion-and-HOS) covers the kernel side.
