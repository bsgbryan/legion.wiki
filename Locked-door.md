<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Worked example: one press, one decision

[Home](Home) · [Build pipeline](Build-pipeline) · [Host contract](Host-ABI)

**Illustrative fixture, not accepted syntax or a running game.** Moving into a locked door with a key consumes it and unlocks the door; entering takes a subsequent press. Without a key the player stays put. These rules make an accidental second input visible.

```text
world: hallway, tick rate: 50 Hz, seed: 7
components: Position(cell), Inventory(keys), Door(locked)
resources: collision map hallway-v1
systems: Intent → ResolveDoor → CommitMove → ExtractView
initial: player 4 at cell 2, keys 0; door 9 at cell 3, locked
```

An author might simply ask for a locked door that takes a key. The [Composition](Compositions) proposal should clarify whether unlocking and walking through take one press or two. The planner must check that the map exists, that player and door both fit, and that the door test sees the intended move before the position changes. It must not infer this ordering just because two systems write a movement request. `ExtractView` reads committed state only.

## Trace from a checkpoint after tick 99

| Boundary | Private work | Externally observable result |
| --- | --- | --- |
| Input 100 | Latch Right once; compute candidate cell 3. | Still showing tick 99. |
| Yield | Save the cursor before resolving the door. | Pending; no event and no second sample. |
| Resume | Read door 9 and inventory 4. Reject the move. | Commit tick 100: cell 2, zero keys, locked; event 0 is `Blocked(4,9)`. |
| Two draws | No simulation calls required. | Draw the same pose twice; play the lock cue once. |
| Input 101: neutral | No move requested. | Commit tick 101: unchanged pose, empty event list. |

At 50 Hz these two ticks represent 40 ms even if drawing stalls. HOS can draw a tile and Frea can animate a shake. Neither shake amplitude nor audio availability belongs in the checkpoint.

## Try to break the rule

- Restore the same tick-99 checkpoint on the other host. Use a one-unit work budget instead of a full turn. Compare state and events at 100 **and** 101; a final position comparison alone misses a duplicated cue.
- Change the initial inventory to one key in a different fixture. Expect `Unlocked(4,9)` at 100, zero keys and cell 2. A second Right at 101 can now enter cell 3. This is not replay drift.
- Remove the map reference at build time. Expect a resource diagnostic at the declaration, not an empty map on one host. Submit tick 100 twice at runtime. Expect a sequence error, not another attempt.

See [what to serialize](Determinism) and [how to test the shared game](Validation).
