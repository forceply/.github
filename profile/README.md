<p align="center">
  <a href="https://forceply.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/forceply-wordmark-dark.webp">
      <img src="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/forceply-wordmark-light.webp" width="560" alt="ForcePly">
    </picture>
  </a>
</p>

<h1 align="center">Powering chess.</h1>

<p align="center"><strong>Open-source chess infrastructure for developers.</strong><br>
Fast chess engines · Accessible interfaces · Native database access · Interoperable data</p>

<p align="center">
  <a href="https://forceply.com"><strong>Website</strong></a> ·
  <a href="https://forceply.com/playground">Interactive board</a> ·
  <a href="https://forceply.com/developers">Developer recipes</a> ·
  <a href="https://forceply.com/benchmarks">Verified benchmarks</a>
</p>

---

## Build with ForcePly

Independent MIT-licensed libraries. Use just the one you need, or combine them through shared chess representations and versioned contracts. Versions below are published packages, not unreleased candidates.

### Chess engines & interfaces

| Library | What it provides | Published |
| :-- | :-- | :-- |
| <img src="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/gigachess.webp" width="36" height="36" alt=""> **[GigaChess&nbsp;JS](https://github.com/forceply/gigachess)** | Pure TypeScript chess rules, compact replay, Chess960, compatibility APIs. Zero runtime dependencies. [Project](https://forceply.com/libraries/gigachess) | [npm 0.10.1](https://www.npmjs.com/package/gigachess/v/0.10.1) |
| <img src="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/gigachess.webp" width="36" height="36" alt=""> **[GigaChess&nbsp;Rust](https://github.com/forceply/gigachess-rs)** | Native bitboards, move generation, Chess960 and checked binary replay. [Project](https://forceply.com/libraries/gigachess-rs) | [crate 0.6.1](https://crates.io/crates/gigachess/0.6.1) |
| <img src="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/gigaboard.webp" width="36" height="36" alt=""> **[GigaBoard](https://github.com/forceply/gigaboard)** | Accessible React chessboard with keyboard navigation, screen-reader announcements and native GigaChess integration. [Project](https://forceply.com/libraries/gigaboard) | [npm 1.10.3](https://www.npmjs.com/package/gigaboard/v/1.10.3) |

### Game data & storage

| Library | What it provides | Published |
| :-- | :-- | :-- |
| <img src="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/cbvault.webp" width="36" height="36" alt=""> **[CBVault](https://github.com/forceply/cbvault)** | Read-only ChessBase CBH/2CBH databases in Rust, Node.js and browser workers, native CTG/archive support, typed search and checked PGN export. [Project](https://forceply.com/libraries/cbvault) | [crate 0.10.0](https://crates.io/crates/cbvault/0.10.0) · [npm 0.10.0](https://www.npmjs.com/package/cbvault/v/0.10.0) |
| <img src="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/pgnvault.webp" width="36" height="36" alt=""> **[PgnVault](https://github.com/forceply/pgnvault)** | Checked PGN replay, faithful annotated export, compressed streaming, optional searchable PGN database and local WebAssembly. [Project](https://forceply.com/libraries/pgnvault) | [crate 0.4.1](https://crates.io/crates/pgnvault/0.4.1) · [npm 0.4.2](https://www.npmjs.com/package/pgnvault/v/0.4.2) |
| <img src="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/plybyte.webp" width="36" height="36" alt=""> **[PlyByte](https://github.com/forceply/plybyte)** | Transactional native chess storage, three profiles, exact search, fast counted pages and typed ChessDB/PGN interchange; no CBVault dependency. [Project](https://forceply.com/libraries/plybyte) | [crate 0.4.0](https://crates.io/crates/plybyte/0.4.0) |
| <img src="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/chessdb.webp" width="36" height="36" alt=""> **[ChessDB](https://github.com/forceply/chessdb)** | Storage-independent Rust contracts, typed queries, shared execution, prepared opening exploration and driver conformance. [Project](https://forceply.com/libraries/chessdb) | [crate 0.5.0](https://crates.io/crates/chessdb/0.5.0) |
| <img src="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/scidvault.webp" width="36" height="36" alt=""> **[ScidVault](https://github.com/forceply/scidvault)** | Direct SI3/SI4/SI5 reading, exact decoded mainline-length queries, prepared opening exploration and staged SI4 export. [Project](https://forceply.com/libraries/scidvault) | [crate 0.3.1](https://crates.io/crates/scidvault/0.3.1) |

### Tournament data

| Library | What it provides | Published |
| :-- | :-- | :-- |
| <img src="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/plyresults.webp" width="36" height="36" alt=""> **[PlyResults](https://github.com/forceply/plyresults)** | Typed standings, starting lists, pairings and schedules from official Chess-results exports. Source room-table derivation remains experimental. [Project](https://forceply.com/libraries/plyresults) | [crate 0.2.1](https://crates.io/crates/plyresults/0.2.1) · [npm 0.2.1](https://www.npmjs.com/package/plyresults/v/0.2.1) |

## Designed to work together

**Board96** and **moves2** are shared compact position and move representations used by the Rust and TypeScript GigaChess libraries. GigaBoard uses GigaChess for interactive chess. ChessDB defines native logical records and query contracts; CBVault, ScidVault, PgnVault and PlyByte handle different storage formats without forcing a conversion or a single database backend. PgnVault Core can also be used independently.

[Explore the ecosystem](https://forceply.com/ecosystem) · [Exact version compatibility](https://forceply.com/developers#compatibility)

## Performance you can reproduce

We compare equivalent operations and complete workflows, publish the actual package versions, output parity, timing methodology and limitations, and retain slower results as well as wins.

- [GigaChess&nbsp;JS](https://forceply.com/benchmarks/gigachess): native and compatibility API measurements against chess.js and chessops.
- [GigaChess&nbsp;Rust](https://forceply.com/benchmarks/gigachess-rs): checked replay of one million real games against Shakmaty.
- [PgnVault](https://forceply.com/benchmarks/pgnvault): real million-game legal replay against pgn-reader + Shakmaty, plus exact native import and export workloads.
- [PlyLab](https://github.com/forceply/plylab): public independent correctness, interoperability and reproducible competitive performance infrastructure. An engineering laboratory under development, not a runtime dependency or a flagship product.

[All benchmark evidence](https://forceply.com/benchmarks)

## Applications

These are separate open-source applications, not the MIT library packages above:

- [NVChess](https://github.com/forceply/nvchess) — accessible, keyboard-first live chess broadcasts and analysis; GPL-3.0-or-later application code. Production and beta development are distinct.
- [PlyBridge](https://github.com/forceply/plybridge) — local-first conversion, inspection, verification and reproducible comparison of chess databases; GPL-3.0-or-later developer preview, not a stable release.

## Build with us

We welcome focused bug reports, reproducible benchmark cases, accessibility feedback, integration examples and pull requests in the owning project. We believe fast software should be usable by everyone, and independent developers should be able to build on documented, portable, open foundations.

CBVault is an independent project, not affiliated with ChessBase.

<p align="center"><a href="https://forceply.com"><strong>forceply.com</strong></a> · <a href="https://github.com/orgs/forceply/repositories">All public repositories</a></p>
