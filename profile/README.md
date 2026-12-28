<p align="center">
  <a href="https://forceply.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/forceply-wordmark-dark.webp">
      <img src="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/forceply-wordmark-light.webp" width="560" alt="ForcePly">
    </picture>
  </a>
</p>

<h1 align="center">Powering chess.</h1>

<p align="center">
  Open-source building blocks for chess software: fast rules engines, accessible boards, native database readers, transactional storage, tournament information and interoperable data APIs.
</p>

<p align="center">
  <a href="https://forceply.com"><strong>Website</strong></a> ·
  <a href="https://forceply.com/playground">Playground</a> ·
  <a href="https://forceply.com/developers">Developer recipes</a> ·
  <a href="https://forceply.com/benchmarks">Benchmarks</a>
</p>

## Build with ForcePly

### Chess Engines & Rules

| Library | What it provides | Explore |
| :-- | :-- | :-- |
| [**GigaChess (JS/TS)**](https://github.com/forceply/gigachess) | Pure TypeScript rules, legal moves, game processing and binary replay. | [Project](https://forceply.com/libraries/gigachess) · [npm](https://www.npmjs.com/package/gigachess) |
| [**GigaChess Rust**](https://github.com/forceply/gigachess-rs) | Native rules, bitboards, Chess960 and compact replay primitives. | [Project](https://forceply.com/libraries/gigachess-rs) · [crates.io](https://crates.io/crates/gigachess) |

### Chess Interfaces

| Library | What it provides | Explore |
| :-- | :-- | :-- |
| [**GigaBoard**](https://github.com/forceply/gigaboard) | Accessible React chessboard, animation and server rendering. | [Project](https://forceply.com/libraries/gigaboard) · [npm](https://www.npmjs.com/package/gigaboard) |

### Chess Databases

| Library | What it provides | Explore |
| :-- | :-- | :-- |
| [**ChessDB**](https://github.com/forceply/chessdb) | Shared Rust database contracts, typed queries and execution primitives. | [Project](https://forceply.com/libraries/chessdb) · [crates.io](https://crates.io/crates/chessdb) |
| [**CBVault**](https://github.com/itshak/cbvault) | Native read-only ChessBase databases, opening books and archives. | [Project](https://forceply.com/libraries/cbvault) · [crates.io](https://crates.io/crates/cbvault) |
| [**ScidVault**](https://github.com/forceply/scidvault) | Native SCID v3/v4/v5 reading, query execution and staged SI4 export. | [Project](https://forceply.com/libraries/scidvault) · [crates.io](https://crates.io/crates/scidvault) |
| [**PgnVault**](https://github.com/forceply/pgnvault) | Fast, lossless PGN processing; streaming, legal replay and editable PGN databases. | [Project](https://forceply.com/libraries/pgnvault) · [crates.io](https://crates.io/crates/pgnvault) |
| [**PlyByte**](https://github.com/forceply/plybyte) | Transactional native chess storage, three profiles, exact search and opening exploration. | [Project](https://forceply.com/libraries/plybyte) · [crates.io](https://crates.io/crates/plybyte) |

### Data Integration

| Library | What it provides | Explore |
| :-- | :-- | :-- |
| [**PlyResults**](https://github.com/forceply/plyresults) | Typed tournament standings, starting lists, pairings and schedules from official Chess-results exports. | [Project](https://forceply.com/libraries/plyresults) · [crates.io](https://crates.io/crates/plyresults/0.1.0) · [npm](https://www.npmjs.com/package/plyresults/v/0.1.0) |

Nine published libraries, all MIT-licensed. Use one library or combine them. See the individual projects for release versions, API coverage and performance evidence. PlyResults 0.1.0 is available now; its live-room derivation is still in development.

## One ecosystem, independent libraries

GigaChess for TypeScript and Rust share the **Board96** position representation and **moves2** encoding. GigaBoard builds on the TypeScript engine. ChessDB uses the Rust foundation; CBVault, PgnVault and ScidVault implement native access to distinct game formats through versioned ChessDB contracts. PgnVault Core can also be used by itself. PlyByte provides transactional .pbyte storage with shared ChessDB queries and PgnVault interchange. PlyResults provides independent tournament information that can be presented alongside any of these game formats.

[Explore the architecture](https://forceply.com/ecosystem) · [Check version compatibility](https://forceply.com/developers#compatibility) · [Try the interactive board](https://forceply.com/playground)

## Contribute

Bug reports, reproducible benchmarks, accessibility feedback, documentation improvements and pull requests are welcome in the relevant library repository. We value correctness, transparent performance evidence, practical interoperability and accessible chess experiences.

CBVault is an independent project, not affiliated with ChessBase.

<p align="center"><a href="https://forceply.com">forceply.com</a></p>
