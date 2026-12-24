<p align="center">
  <a href="https://forceply.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/forceply-dark.webp">
      <img src="https://raw.githubusercontent.com/forceply/.github/main/profile/assets/forceply-light.webp" width="112" alt="ForcePly">
    </picture>
  </a>
</p>

<h1 align="center">Powering chess.</h1>

<p align="center">
  Open-source building blocks for chess software: fast rules engines, accessible boards, native database readers and interoperable data APIs.
</p>

<p align="center">
  <a href="https://forceply.com"><strong>Website</strong></a> ·
  <a href="https://forceply.com/playground">Playground</a> ·
  <a href="https://forceply.com/developers">Developer recipes</a> ·
  <a href="https://forceply.com/benchmarks">Benchmarks</a>
</p>

## Build with ForcePly

| Library | What it provides | Get started |
| :-- | :-- | :-- |
| [**GigaChess**](https://github.com/forceply/gigachess) | Pure TypeScript chess rules, legal moves, game processing and binary replay. | [npm](https://www.npmjs.com/package/gigachess) |
| [**GigaChess Rust**](https://github.com/forceply/gigachess-rs) | Native Rust chess rules, bitboards, Chess960 and position/replay primitives. | [crates.io](https://crates.io/crates/gigachess) · [docs.rs](https://docs.rs/gigachess) |
| [**GigaBoard**](https://github.com/forceply/gigaboard) | Accessible React chessboard with keyboard and screen-reader support, animation and server rendering. | [npm](https://www.npmjs.com/package/gigaboard) · [Try it](https://forceply.com/playground) |
| [**ChessDB**](https://github.com/forceply/chessdb) | Storage-independent Rust chess database contracts, typed queries, execution helpers and driver conformance. | [crates.io](https://crates.io/crates/chessdb) · [docs.rs](https://docs.rs/chessdb) |
| [**CBVault**](https://github.com/itshak/cbvault) | Native read-only Rust library and CLI for ChessBase databases, opening books, archives, search and PGN export. | [crates.io](https://crates.io/crates/cbvault) · [docs.rs](https://docs.rs/cbvault) |

Each listed library is independently usable and MIT-licensed. See its repository for the exact license, supported features and release notes.

## One ecosystem, independent libraries

GigaChess for TypeScript and Rust share the **Board96** position representation and **moves2** move encoding. GigaBoard builds on the TypeScript rules engine; ChessDB uses the Rust foundation; CBVault implements native chess data access through ChessDB contracts. Use a single library or combine them where it makes sense.

[Explore the architecture →](https://forceply.com/ecosystem)

## Contribute

Bug reports, reproducible benchmarks, accessibility feedback, documentation improvements and pull requests are welcome in the relevant library repository. We value correctness, transparent performance evidence, practical interoperability and accessible chess experiences.

CBVault is an independent project, not affiliated with ChessBase.

<p align="center"><a href="https://forceply.com">forceply.com</a></p>
