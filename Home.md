<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Legion: one game, two hosts

“Give the player ten more points of maximum health when they touch a red crystal.” Should the crystal heal them too?

Start with **[Compositions: from a sentence to a game mechanic](Compositions)**. Follow one idea through clarification, reuse, tests and a change of mind. Then [try a locked door](Locked-door) to see why drawing twice must never collect an item or spend a key twice.

**Today:** [Legion v0.1.0](https://github.com/bsgbryan/legion/tree/58e3a396032e735eb9a30bcf1e20c832aaa27181) provides the Phase 23 portable Rust ECS extracted from HOS. **Direction:** describe gameplay naturally, review editable Compositions, then compile Rust for HOS and Wasm for Frea. The authoring tools, catalog, manifest, game compiler and Frea SDK are not shipped.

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
