<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Legion: one game, two hosts

“Give the player ten more points of maximum health when they touch a red crystal.” Should the crystal heal them too?

Start with **[Compositions: from a sentence to a game mechanic](Compositions)**. Follow one idea through clarification, reuse, tests and a change of mind. Then [try a locked door](Locked-door) to see why drawing twice must never collect an item or spend a key twice.

**Legion 0.6.0** combines the [portable ECS](Portable-core) with a separate Rust library for [Composition contracts](Composition-contracts). Try the village example to see four mechanics resolve into a single ordered plan. The tools validate descriptions; they do not generate a playable game. Try [discovery and reuse](Discovery-and-reuse) to see seven requests checked against the village. [Build the village manifest](Reproducible-builds) from editable definitions and a deterministic lock. Use the [authoring protocol](Authoring-protocol) to inspect and propose edits through a local CLI or external agent. Run the [specialization matrix](Specialization) to see actual gameplay compiled for native Rust and Wasm. The first-party conversation UI and Frea SDK remain future work.

| Question | Design page |
| --- | --- |
| How does an agent decide whether to reuse or write code? | [Compositions](Compositions) |
| What belongs in the game, compiler or host? | [Architecture and tradeoffs](Architecture) |
| How can a tick span several scheduler turns? | [23 · Portable core](Portable-core) |
| How does a readable game description become executable? | [Authoring tools, trust and builds](Build-pipeline) |
| What must agree exactly, including after a restore? | [Determinism and saves](Determinism) |
| Which calls and errors cross the boundary? | [Typed host contract](Host-ABI) |
| How do Frea and HOS use the same rules? | [Host integration](Hosts) |
| What would demonstrate that it works? | [Shared game and phase gates](Validation) |
| Who made the decisions and what terms apply? | [History and provenance](Provenance) |

The [HOS companion page](https://github.com/bsgbryan/hos/wiki/Legion-and-HOS) covers the kernel side.
