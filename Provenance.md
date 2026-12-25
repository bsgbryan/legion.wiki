<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Design history and terms

[Home](Home) · [Repository decision record](https://github.com/bsgbryan/legion/blob/main/PROVENANCE.md)

Bryan Maynard directed Legion as a personal project. He explicitly approved MIT OR Apache-2.0 for Legion to the extent he holds rights. MayB Games has no ownership. The core adapts HOS ECS sources introduced at `d7acf10`, extracted from `f531ccc`. Preserve upstream terms and notices. Frea’s existing TypeScript ECS credits Maxwell Forbes; it is not incorporated here. No affiliation with the unrelated Rust ECS of the same name.

ChatGPT and its coding agents wrote these original documentation extensions from Bryan’s decisions, the implementation and the HOS design discussion: `Home.md`, `Architecture.md`, `Portable-core.md`, `Build-pipeline.md`, `Determinism.md`, `Locked-door.md`, `Host-ABI.md`, `Hosts.md`, `Validation.md` and `Provenance.md`. Examples are explanatory, not new contracts. Those pages precede the Composition authoring decisions below.

## Composition authoring decisions

Bryan Maynard chose Compositions, local creation with promotion proposals, risk-based approval, natural language with editable definitions and a future visual option, and provider-independent tools before a first-party AI interface. ChatGPT extended the existing Legion documentation from wiki `8f697db` in `Home.md`, `Architecture.md`, `Build-pipeline.md`, `Locked-door.md`, `Hosts.md`, `Validation.md` and `Provenance.md`, adding `Compositions.md` as a worked authoring guide. These are original explanations of that discussion under the existing Legion documentation terms, not imported implementations, software contracts or new grants. Catalog and manifest design still requires consultation with Bryan.

## Phase 24 · Composition semantics

Bryan Maynard chose recursive Compositions with explicit bindings instead of inheritance, native and declarative behavior, explicit failure contracts, separate definitions, variants and instances, and reuse from properties to simulations. ChatGPT extended the existing documentation at wiki `4a94817` under the recorded Legion terms in `Home.md`, `Architecture.md`, `Build-pipeline.md`, `Compositions.md`, `Portable-core.md`, `Validation.md` and `Provenance.md`, adding `Composition-contracts.md` to explain the 0.2.0 Rust tooling, examples and measured tests. Original explanations based on those decisions and the Legion workspace; no outside material or new grant. The catalog and manifest remain undecided.

## Phase 25 · Discovery and reuse

Bryan Maynard approved Composition-first discovery, hybrid interpretation with deterministic checks, capability matching, bounded cooperative planning, authorized scopes, derived indexes and incremental cost ranking. ChatGPT extends the existing wiki from `2b7c17d` under its recorded Legion terms in `Home.md`, `Architecture.md`, `Build-pipeline.md`, `Compositions.md`, `Composition-contracts.md`, `Validation.md` and `Provenance.md`, adding `Discovery-and-reuse.md`. Original descriptions of Legion 0.3.0, the village contracts and test results, not outside material or a new grant. Persistent identity and manifest design remain undecided.

## Phase 26 · Reproducible builds

Bryan Maynard approved modular sources, logical identities, stable sorted dependency locks, canonical target-neutral requirements, sectioned encoding, safe decoding, separate diagnostic and target plans, and explicit content boundaries. ChatGPT extends the existing Legion documentation from wiki `c9e4a37` in `Home.md`, `Architecture.md`, `Build-pipeline.md`, `Composition-contracts.md`, `Discovery-and-reuse.md`, `Validation.md` and `Provenance.md`, adding `Reproducible-builds.md`. Original explanations of Legion 0.4.0 and measured fixtures under the existing grant; no imported materials or new permissions.

## Phase 27 · Authoring protocol

Bryan Maynard approved provider-independent authoring, independent approval for mutations and separate consent for personal editor setup. ChatGPT extends the existing Legion wiki at `9a7d2f3` under the recorded MIT OR Apache-2.0 grant to the extent held. `Home.md`, `Architecture.md`, `Build-pipeline.md`, `Compositions.md`, `Reproducible-builds.md`, `Validation.md`, this `Provenance.md` and new `Authoring-protocol.md` explain Legion 0.5.0, its local CLI, MCP subset, validation and remaining boundaries. Original documentation based on Legion source, tests and Bryan’s decisions; no outside code, new grants or personal editor configuration.

## Phase 28 · Village specialization

Bryan Maynard approved the eleven ahead-of-time specialization deliverables. ChatGPT extends the existing Legion documentation at wiki `5edc8d9` under the recorded MIT OR Apache-2.0 approval to the extent held. `Home.md`, `Architecture.md`, `Build-pipeline.md`, `Authoring-protocol.md`, `Validation.md`, this `Provenance.md` and new `Specialization.md` describe the closed village backend, actual artifact checks, LAP additions and remaining host work. Original explanations based on the approved direction, Legion source and local measurements. No imported implementation, external assets or new grants.

## Illustrated runtime tour

At Bryan Maynard’s request, ChatGPT extends the existing wiki documentation from `0ab6fcc` in `Home.md`, `Portable-core.md`, `Specialization.md` and `Provenance.md`. Original teaching examples and diagrams based on the Legion core and specialization tests. This is documentation under the recorded terms, not a new grant, new gameplay or approval of the future host ABI.

## Worlds without players

Bryan Maynard approved independent worlds, composable participation, model-free autonomy and the island integration goal. ChatGPT extended the existing wiki from `3aca528` in `Home.md`, `Architecture.md`, `Hosts.md`, `Build-pipeline.md`, `Validation.md` and `Provenance.md` with original examples, diagrams and proposed checks. Existing documentation terms above apply. No outside implementation, new grant, shipped world contract or approval to run a model.

## Phase 29 · The Ferry contract

Bryan Maynard approved the world contract plan. ChatGPT extended existing wiki guidance from `01190be` in `Build-pipeline.md`, `Validation.md`, `Host-ABI.md` and `Provenance.md` to direct readers to the design and separate expected traces from measurements. Original documentation under the existing terms, no third-party material, production ABI or new grant.

## Phase 29 · Headless Ferry evidence

Bryan Maynard approved the headless Ferry deliverables. ChatGPT extended existing wiki documentation from `931ffae` in `Home.md`, `Architecture.md`, `Portable-core.md`, `Build-pipeline.md`, `Validation.md`, `Host-ABI.md`, `Determinism.md` and `Provenance.md`. Original explanations of the Legion 0.7.0 fixture, measured checks and limits under the existing terms. No imported implementation, grant change or publication approval.

## A Life of Her Own · 0.8.0

Bryan Maynard approved the headless river experiment and evidence-driven decisions, including prototypes. ChatGPT extended Home.md, Validation.md, Determinism.md, Build-pipeline.md and Provenance.md from 579bbba with original guidance on the existing Legion demonstration and tests. Existing wiki terms, no imported content, new grant or publication authorization.

## Something Worth Seeing · 0.9.0

Bryan Maynard approved the headless account, inquiry and verification experiment. ChatGPT extended Home.md, Build-pipeline.md, Validation.md and Provenance.md from 54bacd1 using original instructions and the observed Legion story example. Existing wiki terms; no imported material, game release or publication approval.

## The Empty Place on the Dock · 0.10.0

From ccae451, Mira (ChatGPT) extended Home.md, Build-pipeline.md, Validation.md and Provenance.md using the approved headless experiment, source 53c63bb and native/Wasm results. Original guidance under existing wiki terms; no imported material, new licensing boundary or publication approval.

## What Did You Have in Mind? · 0.11.0

From dff834f, Mira (ChatGPT) extended Home.md, Authoring-protocol.md, Build-pipeline.md, Validation.md and Provenance.md for Bryan Maynard’s approved hosted design investigation, based on dbd1551. Original instructions under existing wiki terms. No private request, agent trial, external source, new grant or publication permission.

At 3d4bb6d Mira (ChatGPT) extended Authoring-protocol.md and Provenance.md for Bryan Maynard’s approved clarification and discovery guidance. Original hypothetical party and visitor log examples under existing wiki terms; no trial data, implementation or new grant.

At c647cd3 Mira (ChatGPT) extended Home.md and Provenance.md with Bryan Maynard’s runtime vision under existing wiki terms. No new grant or implementation.

At dae9bc5 Mira (ChatGPT) extended Validation.md and Provenance.md to distinguish Bryan Maynard’s authoring effectiveness goal from automated software checks. Original guidance, existing terms, no experiment results.
