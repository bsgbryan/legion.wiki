<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Typed host contract and diagnostics

[Home](Home) · [Host adapters](Hosts) · [Failure tests](Validation)

**Historical interface sketch.** The [Phase 29 headless contract](https://github.com/bsgbryan/legion/blob/main/WORLD.md) comes first. A player batch and camera frame below illustrate one possible game, not requirements for a sealed world. Names, signatures, widths and error tags illustrate a reviewable contract, not shipped exports or a frozen wire format. The native adapter and TypeScript SDK should provide the same semantics without sharing Rust object layouts. Frea treats each session as a black box.

## Values, not entity access

```text
Session      = opaque generation-checked handle
Tick         = u64
Span         = { offset: u32, bytes: u32 }                 // Wasm32 exchange memory
Requirements = { abi: u32, game: GameId, schema: u32, features: Flags,
                 stateBytes: u32, alignment: u32, inputMax: u32, outputMax: u32 }
Action       = { player: u16, code: u16, value: i32 }
Input        = { tick: Tick, actions: List<Action> }
Progress     = Pending { tick: Tick } | Complete { tick: Tick, sequence: u64 }
Frame        = { tick: Tick, sequence: u64, camera: Camera,
                 sprites: List<Sprite>, ui: List<Change>, cues: List<Cue> }
Fault        = { tag: Code, operation: Op, tick: Optional<Tick>, detail: Detail }
Result<T>    = Ok(T) | Err(Fault)
```

Lists mean bounded, counted records, not Rust vectors across the ABI. Define per-record schema, stride, endian order, discriminants and maximum counts before freezing a version. On Wasm, lower records to validated spans and scalar status values. Represent 64-bit ticks exactly in TypeScript with `bigint` or checked high/low words, not lossy `number` conversions. Native code can use checked slices and typed borrows instead of simulated Wasm pointers.

## Candidate operations

| Typed operation | State and ownership rule |
| --- | --- |
| `requirements(abi: u32) → Result<Requirements>` | Before allocation, check version, game identity, required features and target limits. Reject unknown mandatory features. |
| `init(config: Config, seed: u64, storage: Storage) → Result<Session>` | Validate resources, grants, aligned capacity and exclusivity. Return a fresh session only on success. |
| `submit(s: Session, input: Input) → Result<Unit>` | At a boundary accept exactly the next tick. Validate the whole batch before latching a private copy. |
| `step(s: Session, budget: u32) → Result<Progress>` | Require positive bounded work and latched input. On pending call step again, not submit. Completion commits exactly one tick. |
| `output(s: Session, sequence: u64) → Result<FrameView>` | Borrow only a completed packet. A read does not consume events or advance time. Reject expired sequences. |
| `stats(s: Session) → Result<Stats>` | Read counters for work, bytes and high-water marks. No rule may depend on them. |
| `snapshot(s: Session, dst: Span) → Result<ByteCount>` | Optional, at a boundary. Report required size without a partial save. |
| `restore(s: Session, src: Span) → Result<Unit>` | Optional, at a boundary. Validate then replace atomically; invalidate prior output on success. |
| `reset(s: Session, seed: u64) → Result<Unit>` | Reinitialize from validated configuration, clear queues and begin a new output epoch. |
| `dispose(s: Session) → Result<Unit>` | End ownership once work and borrows are quiescent. Invalidate the handle and reject stale reuse. |

Do not allow reentrant mutation. Treat a frame as valid only until the next mutating call or memory change; copy what must outlive that interval. Reacquire typed views after memory growth. Check region ownership, offset alignment, checked count × stride and length ≤ memory size − offset after checking the offset itself. Reject prohibited overlap with state or other buffers. Validate SDK inputs at runtime too: static types do not protect a Wasm export from malformed bytes.

## Diagnostics should identify the next action

| Example tag | Include | Recovery |
| --- | --- | --- |
| `ABI_MISMATCH` | Supported and requested version, missing feature | Select compatible artifacts before init. |
| `BAD_SPAN` | Operation, region, offset, length and limit | Correct the buffer, no mutation. |
| `WRONG_TICK` | Expected 101, received 100, session phase | Do not replay accepted input. Resume pending work or submit the expected batch. |
| `OUTPUT_TOO_SMALL` | Required and supplied bytes | Resize within policy and retry the read, not the tick. |
| `INCOMPATIBLE_SAVE` | Game or schema mismatch | Keep playing the unchanged world. |
| `CAPACITY_EXHAUSTED` | Store or queue, tick, limit, requested count | If private mutation has begun, stop publication and recover from a safe checkpoint in a fresh session. |

Use stable machine-readable tags plus human context. A normal yield is not an error. A trapped module is not an ordinary validation failure: abandon its views and instance rather than assuming state remains usable. Test a valid operation after each recoverable rejection. For build-time source spans and cycle paths see [compiler diagnostics](Build-pipeline).
