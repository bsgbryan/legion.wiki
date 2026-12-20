<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Legion: one game, two hosts

Welcome to the legion wiki!

**Phase 23: [portable core v0.1.0](https://github.com/bsgbryan/legion/tree/58e3a396032e735eb9a30bcf1e20c832aaa27181).** Phases 24–28 are proposals. The catalog and manifest require a design discussion with Bryan before work proceeds. Legion is Bryan Maynard’s plan for a Rust simulation shared by HOS on Raspberry Pi and Frea in the browser. The starting point is the ECS in HOS v0.32.0. There is no released game compiler or TypeScript SDK.

Start with [a locked door](Locked-door). If the browser draws twice while the Pi draws once, should the player get two attempts to open it? No. Only a completed simulation tick can change the answer.

| Question | Design page |
| --- | --- |
| What belongs in the game, compiler or host? | [Architecture and tradeoffs](Architecture) |
| How can a tick span several scheduler turns? | [23 · Portable core](Portable-core) |
| How does a readable game description become executable? | [24–25 · Manifest, catalog and compilation](Build-pipeline) |
| What must agree exactly, including after a restore? | [Determinism and saves](Determinism) |
| Which calls and errors cross the boundary? | [Typed host contract](Host-ABI) |
| How do Frea and HOS use the same rules? | [26–27 · Host integration](Hosts) |
| What would demonstrate that it works? | [28 · Shared game and phase gates](Validation) |
| Who made the decisions and what terms apply? | [History and provenance](Provenance) |

The [HOS companion page](https://github.com/bsgbryan/hos/wiki/Legion-and-HOS) covers the kernel side.
