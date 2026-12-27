# ADR-001 — PgnVault owns PGN interchange across ForcePly

- **Status:** Accepted ecosystem architecture decision
- **Date:** 2026-12-27
- **Scope:** Every ForcePly library, application, integration, CLI and tool that reads, writes, validates, traverses or queries PGN.

## Context

Maintaining multiple implementations of the same interchange syntax creates inconsistent parsing, annotation fidelity, validation, serialization, resource handling and performance. PgnVault is our standalone MIT PGN infrastructure. It must remain independent of each database's physical storage implementation.

## Decision

1. PgnVault SHALL be the sole shared implementation of PGN lexical analysis, structural partitioning, SAN/PGN interpretation and validation, streaming and resident traversal, annotation and variation attachment, and PGN serialization including canonical, compatibility-style and lossless byte-passthrough profiles. PgnVault's driver is the shared implementation for PGN-backed database queries, indexing, edits and persistence.
2. Each physical-format driver SHALL exclusively own decoding/encoding its own native database representation, indexes, storage, and native query execution. The boundary between drivers and PgnVault is the independently defined ChessDB logical records, typed events and shared GigaChess Board96/moves2 primitives. Drivers may translate format-specific facts into that model; PgnVault SHALL NOT acquire physical ChessBase, SCID, PlyByte or application-specific binary format knowledge or depend on those drivers.
3. Applications SHALL use the appropriate PgnVault interface for PGN import, export, clipboard, database opening, rendering/reading PGN, tooling and PGN-backed searches. Application-level orchestration, UI, source selection, typed logical mapping and other non-PGN storage remain application responsibilities. Do not introduce another production PGN parser or emitter, including hidden fallback implementations, solely for convenience or performance.
4. Missing representational, validation, streaming, durability or performance primitives SHALL be addressed in PgnVault (or the appropriate shared foundational library) through a tested upstream change. Include independent semantic and byte-fidelity tests where promised, typed failures, provenance, resource bounds and paired equal-workload performance. Do not silently lose information to force adoption.
5. Existing qualified duplicate implementations may temporarily remain only as explicitly documented transition blockers with an upstream gap, owner, and removal condition. A downstream migration requires independently qualified published dependencies, full logical/diagnostic parity and measured resource/performance controls. Delete obsolete production code after acceptance; do not retain a legacy compatibility parser indefinitely. An application or library can use another independent executable or parser as a test oracle; never make an oracle a production fallback.
6. This decision does not replace project-specific licensing/clean-room, validation or release rules. No package release or consumer migration is automatically authorized by this ADR.

## Enforcement and review

- Every PGN-related OpenSpec proposal SHALL reference this ADR, list affected PGN entry points, identify the shared API used, and classify any temporary exceptions with a concrete upstream work item.
- Repository AGENTS.md/engineering guidance SHALL direct agents to this shared ADR when working on PGN. Add that reference at the next relevant project change; agents without network access can use an admitted local copy or owner-provided exact revision.
- Reviewers SHALL audit dependency/source graphs and runtime call paths for duplicate PGN parsing or writing, including CLI and application-specific routes. Tests must demonstrate the actual entry point uses the shared implementation and preserves all supported logical facts.
- New independent format drivers may use their own efficient binary decoding, native queries and storage. That is not an exception to the PGN interchange rule.

## Consequence

A single shared, independently improved PGN pipeline benefits the entire ecosystem. Consumers can evolve independently while relying on one reusable interchange implementation and one logical chess model.
