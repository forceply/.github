# ADR-001 — PgnVault owns PGN interchange across ForcePly

- **Status:** Accepted ecosystem architecture decision
- **Date:** 2026-12-27
- **Scope:** PGN document interchange and PGN-backed storage in compatible ForcePly consumers; explicit runtime and foundational-layer boundaries apply.

## Context

Maintaining multiple implementations of the same interchange syntax creates inconsistent parsing, annotation fidelity, validation, serialization, resource handling and performance. PgnVault is our standalone MIT PGN infrastructure. It must remain independent of each database's physical storage implementation.

## Decision

1. PgnVault SHALL be the sole shared document-level PGN implementation in native Rust consumers: structural partitioning, lexical interpretation of PGN documents, streaming/resident traversal, tag/comment/annotation/variation attachment, validation and serialization, including canonical, compatibility-style and byte-passthrough profiles. PgnVault's driver is the shared implementation for PGN-backed database queries, indexing, edits and persistence. GigaChess owns chess-rule computation, FEN/SAN/UCI and moves2 conversion/replay; lightweight movetext-to-move-stream and move-stream-to-SAN helpers may remain there. They are foundational primitives, not competing full database or document drivers. Never introduce a reverse dependency from GigaChess to PgnVault, or create a dependency cycle.
2. Each physical-format driver SHALL exclusively own decoding/encoding its own native database representation, indexes, storage, and native query execution. The boundary between drivers and PgnVault is the independently defined ChessDB logical records, typed events and shared GigaChess Board96/moves2 primitives. Drivers may translate format-specific facts into that model; PgnVault SHALL NOT acquire physical ChessBase, SCID, PlyByte or application-specific binary format knowledge or depend on those drivers.
3. Applications with a compatible native PGN runtime SHALL use the appropriate PgnVault interface for PGN import, export, clipboard, database opening, rendering/reading PGN, tooling and PGN-backed searches. Application-level orchestration, UI, source selection, typed logical mapping and other non-PGN storage remain application responsibilities. Do not introduce another production PGN document parser or emitter in the same compatible runtime merely for convenience or performance. Pure JavaScript/TypeScript consumers may use the existing GigaChess JS PGN/tree APIs (parsePgn, makePgn, pgnImport/pgnExport); they are useful independently shipped browser-native functionality. Do not force WASM, Rust, network calls, or removal of those APIs to enforce this ADR. A future separate pure-TS PgnVault module or optional WASM interface may be evaluated only through a separately approved proposal proving dependency direction, API value, semantic parity, distribution size and performance. A shared specification and cross-language golden fixtures are preferred across runtimes; identical implementation language is not a goal.
4. Missing representational, validation, streaming, durability or performance primitives SHALL be addressed in PgnVault (or the appropriate shared foundational library) through a tested upstream change. Include independent semantic and byte-fidelity tests where promised, typed failures, provenance, resource bounds and paired equal-workload performance. Do not silently lose information to force adoption.
5. Within a compatible runtime, existing qualified duplicate document implementations may temporarily remain only as explicitly documented transition blockers with an upstream gap, owner, and removal condition. A downstream migration requires independently qualified published dependencies, full logical/diagnostic parity and measured resource/performance controls. Delete obsolete production code after acceptance; do not retain a legacy compatibility parser indefinitely. An application or library can use another independent executable or parser as a test oracle; never make an oracle a production fallback.
6. This decision does not replace project-specific licensing/clean-room, validation or release rules. No package release or consumer migration is automatically authorized by this ADR.

## Enforcement and review

- Every PGN-related OpenSpec proposal SHALL reference this ADR, list affected PGN entry points, identify the shared API used, and classify compatible-runtime temporary exceptions with a concrete upstream work item. Foundational primitives and standalone pure-TS PGN APIs are admitted boundaries, not automatic removal tasks.
- Repository AGENTS.md/engineering guidance SHALL direct agents to this shared ADR when working on PGN. Add that reference at the next relevant project change; agents without network access can use an admitted local copy or owner-provided exact revision.
- Reviewers SHALL audit dependency/source graphs and runtime call paths for duplicate PGN parsing or writing, including CLI and application-specific routes. Tests must demonstrate the relevant entry point uses the applicable shared document implementation and preserves all supported logical facts; separately verify there are no cycles or forced runtime dependencies.
- New independent format drivers may use their own efficient binary decoding, native queries and storage. That is not an exception to the PGN interchange rule.

## Consequence

An acyclic, layered architecture shares the qualified PGN document implementation where compatible, preserves the value of platform-native libraries, and aligns semantic contracts across languages without forcing a particular runtime.
