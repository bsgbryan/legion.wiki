<!-- SPDX-License-Identifier: MIT OR Apache-2.0 -->

# Design history and terms

[Home](Home) · [Repository decision record](https://github.com/bsgbryan/legion/blob/main/PROVENANCE.md)

Bryan Maynard directed Legion as a personal project. He explicitly approved MIT OR Apache-2.0 for Legion to the extent he holds rights. MayB Games has no ownership. The core adapts HOS ECS sources introduced at `d7acf10`, extracted from `f531ccc`. Preserve upstream terms and notices. Frea’s existing TypeScript ECS credits Maxwell Forbes; it is not incorporated here. No affiliation with the unrelated Rust ECS of the same name.

ChatGPT and its coding agents wrote these original documentation extensions from Bryan’s decisions, the implementation and the HOS design discussion: `Home.md`, `Architecture.md`, `Portable-core.md`, `Build-pipeline.md`, `Determinism.md`, `Locked-door.md`, `Host-ABI.md`, `Hosts.md`, `Validation.md` and `Provenance.md`. Examples are explanatory, not new contracts. Those pages precede the Composition authoring decisions below.

## Composition authoring decisions

Bryan Maynard chose Compositions, local creation with promotion proposals, risk-based approval, natural language with editable definitions and a future visual option, and provider-independent tools before a first-party AI interface. ChatGPT extended the existing Legion documentation from wiki `8f697db` in `Home.md`, `Architecture.md`, `Build-pipeline.md`, `Locked-door.md`, `Hosts.md`, `Validation.md` and `Provenance.md`, adding `Compositions.md` as a worked authoring guide. These are original explanations of that discussion under the existing Legion documentation terms, not imported implementations, software contracts or new grants. Catalog and manifest design still requires consultation with Bryan.
