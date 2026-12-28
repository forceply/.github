# ADR-006 — Upstream-first fixes and clean dependency boundaries

- **Status:** Accepted ecosystem architecture decision
- **Date:** 2026-12-28
- **Scope:** All ForcePly-maintained libraries, applications, and consumers of those libraries.

## Context

Vertical integration allows us to correct shared behavior in the library that owns it. Local patches and copied implementations create divergent contracts, scattered regression tests and recurring maintenance costs. Clean architecture is a requirement, not a convenience.

## Decision

1. **Fix defects at their owning layer.** A bug, missing primitive, interoperability issue or performance deficiency in a ForcePly-maintained dependency SHALL be corrected in that dependency. Add regression coverage where the contract is owned, independently verify the fix, qualify and publish it through normal release governance, and consume the corrected published version downstream.
2. **No downstream patches or workarounds for owned libraries.** Do not vendor changes, fork a maintained internal dependency, introduce persistent Cargo/npm patches or Git/path pins into published consumers, reproduce missing logic, post-process incorrect library output, or substitute a competing implementation to conceal an upstream defect. Pause the dependent release when a required upstream fix is not published. Isolated prepublication test overrides are allowed only to qualify the upstream fix and must be removed before the downstream candidate is admitted.
3. **Respect genuine ownership boundaries.** Downstream libraries and applications own their own storage, UI, orchestration, platform adapters, typed policy and business logic. That legitimate adaptation is not duplication of dependency-owned behavior. Keep the dependency graph acyclic and independently usable; do not force an irrelevant dependency just to satisfy this ADR. When changing an external dependency we do not maintain, seek an upstream fix or an equivalent qualified replacement first. Any unavoidable temporary external mitigation needs an explicit tracked exception, risk assessment, owner acceptance and removal condition.
4. **Correctness first, performance at the correct layer.** Preserve documented semantic, resource, concurrency, durability and error contracts. Performance opportunities should likewise be implemented in the owning shared library when broadly useful; native optimizations that belong to the consumer's own storage or runtime remain in that layer. Test equal work and retain evidence.
5. **Version deliberately.** Compatible fixes use a patch release. Before 1.0, a deliberate incompatible API or physical layout change uses a new minor version with explicit version validation, documented migration or refusal; after 1.0 follow the established versioning contract. Never silently reinterpret or destroy published user data. Unpublished experimental baggage need not be preserved. Direct dependencies, nominal identities, checked registry digests and exact package metadata must agree.

## Enforcement

- Every relevant defect/remediation OpenSpec or engineering ticket records the owning component, upstream regression test, release identity, downstream pin and consumer verification. Do not close the consumer issue until the published fix is integrated and the real entry point passes.
- Reviewers check source and dependency graphs, including optional features and import/export routes, to ensure no permanent downstream patch or duplicated implementation remains.
- Test against the verified published upstream package, exact checksum and clean external consumers; run proportionate cross-platform and equal-workload qualification. Immutable history and test-only comparison code are not production workarounds.
- Use OpenSpec for material semantic, architectural or API changes and ADRs for durable decisions. Small patch fixes need concise tracked intent and regression evidence. This ADR does not itself authorize release, external publication, or unrelated dependency migrations.

## Example

PGN collection serialization, including record separation, belongs to PgnVault. If a downstream consumer discovers that PGN output does not interoperate with another reader, correct PgnVault, verify multi-record output with independent readers, release the corrected version and upgrade consumers. Do not append a compensating separator in each database driver.
