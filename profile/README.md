<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-strscan/brand/main/social/go-ruby-strscan.png" alt="go-ruby-strscan" width="640"></p>

<h1 align="center">go-ruby-strscan</h1>
<p align="center"><strong>Ruby's StringScanner in pure Go — MRI-compatible, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-strscan.github.io">Website</a> ·
  📚 <a href="https://go-ruby-strscan.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-strscan.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-strscan/strscan/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-strscan is a pure-Go (no cgo) reimplementation of Ruby's **StringScanner** (the `strscan` library) — a cursor over a string that advances by matching patterns at the current position. It implements the full method surface: `scan` / `scan_until` / `skip`, `match?` / `check` / `check_until`, `peek` / `getch`, the `pos` / `charpos` cursors, capture access (`[]` / `captures`) and `unscan` — matching reference Ruby byte-for-byte. Its pattern matching is backed by [go-ruby-regexp](https://github.com/go-ruby-regexp), the sibling pure-Go Onigmo. It was **extracted from rbgo's prelude/internals into a reusable standalone library**: no dependency on the Ruby runtime, the dependency runs the other way. It is the StringScanner backend for [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby), bound by `rbgo` as a native module just like go-ruby-regexp and go-ruby-erb — differential-tested against MRI, 100% coverage, CI green across 6 arches and 3 OSes.

## Repositories

| Repo | What it is |
|------|------------|
| [**strscan**](https://github.com/go-ruby-strscan/strscan) | the library: Ruby's StringScanner in pure Go |
| [**docs**](https://github.com/go-ruby-strscan/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-strscan.github.io/docs/) |
| [**go-ruby-strscan.github.io**](https://github.com/go-ruby-strscan/go-ruby-strscan.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-strscan/brand) | logos and brand assets |

## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by
  default.
- **Extracted from rbgo, reusable by anyone.** A standalone library lifted from
  rbgo's prelude/internals; `rbgo` binds it as a native module, the same pattern
  as go-ruby-regexp and go-ruby-erb.
- **MRI byte-exact.** Output matches reference Ruby exactly, validated by a
  differential oracle against the `ruby` binary.
- **Standalone & reusable.** No dependency on the Ruby runtime; the dependency
  runs the other way.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Complete — MRI byte-exact.** Faithful port of MRI's `strscan.c`: the full method surface — **`scan` / `scan_until` / `skip`**, **`match?` / `check` / `check_until`**, **`peek` / `getch`**, **`pos` / `charpos`**, **captures (`[]` / `captures`)** and **`unscan`** — with pattern matching backed by **go-ruby-regexp**. Validated by a **differential oracle** against the system `ruby` — scan results compared byte-for-byte — at 100% coverage, `gofmt` + `go vet` clean, CI green across the six 64-bit Go targets and three OSes.
Differential-tested against MRI at 100% coverage, `gofmt` + `go vet` clean, CI
green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le,
s390x) and three operating systems. It is bound into the
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem
as a native module.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
