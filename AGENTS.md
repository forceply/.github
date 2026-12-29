# ForcePly shared architecture guidance

For all ForcePly projects, consult the applicable [ecosystem architecture decisions](docs/adr/README.md). These apply in addition to each project's own AGENTS.md, OpenSpec, provenance, CI and release policies. In particular, [ADR-001](docs/adr/001-single-pgn-implementation.md) governs all PGN interchange and its boundary with native binary formats. This is the canonical shared policy; each project's relevant implementation change should link to it.

[ADR-006](docs/adr/006-native-upstream-first-and-versioning.md) requires owned-dependency defects to be fixed and qualified upstream, then consumed as published fixes. Do not retain downstream patches, duplicated logic or workarounds for a ForcePly-maintained library.

[ADR-007](docs/adr/007-independent-ecosystem-qualification.md) defines [PlyLab](https://github.com/forceply/plylab) as independent public shared integration, lawful fixture and comparative performance infrastructure. Keep owning tests upstream, use exact released/candidate artifact evidence, report unqualified scope and retain raw comparable results. Do not introduce production dependencies or downstream patches to satisfy lab checks.

[ADR-008](docs/adr/008-contributor-attribution.md) makes contributor attribution mandatory: preserve genuine Git authors/co-author trailers, give specific verified public credit in relevant changelogs and release notes, and retain external-source copyright/license/provenance notices. Do not fabricate authorship, expose private identities, rewrite public history merely for credit, or treat recognition as permission to contact or grant access.
