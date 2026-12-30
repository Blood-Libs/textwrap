# Third-Party Notices and Attribution

This package (`textwrap`) is an independent, clean-room implementation of word wrapping,
Knuth-Plass / SMAWK optimal-fit line breaking, Unicode display width & ANSI escape handling,
UAX #14 line breaking, Liang/TeX hyphenation, indentation, paragraph refilling, and multi-column
formatting written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external
dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding
`wasm32-unknown-unknown`).

## Upstream Reference Studied

### `mgeisler/textwrap`
- **Repository:** <https://github.com/mgeisler/textwrap>
- **Commit studied:** `07fdbbb92103a22c48a61be271dca36c739fdde3`
- **Original License:** MIT
- **Original Copyright:** Copyright (c) 2016 Martin Geisler

The public API surface (`wrap`, `fill`, `fill_inplace`, `indent`, `dedent`, `unfill`, `refill`,
`wrap_columns`, `Options`, `LineEnding`, `WordSeparator`, `WordSplitter`, `WrapAlgorithm`,
`Penalties`, `Fragment`, `Word`, `display_width`), ANSI CSI/OSC 8 escape handling, penalty
defaults, and unit/regression test cases were studied from `mgeisler/textwrap` and
re-implemented idiomatically in pure Blood.

## Algorithms & Specifications Implemented Clean-Room

- **Knuth & Plass (1981)** — *Breaking Paragraphs into Lines*, Software: Practice and Experience,
  11(11):1119–1184.
- **Aggarwal, Klawe, Moran, Shor & Wilber (1987)** — *Geometric applications of a matrix-searching
  algorithm* (SMAWK), Algorithmica 2:195–208.
- **Robert Wilber (1988)** — *The concave least-weight subsequence problem revisited*, Journal of
  Algorithms 9(3):418–425 (linear-time online column-minima reduction).
- **Franklin Mark Liang (1983)** — *Word Hy-phen-a-tion by Com-put-er*, Stanford PhD thesis
  (TeX pattern-based hyphenation).
- **Unicode Standard Annex #11** (East Asian Width), **UAX #14** (Unicode Line Breaking Algorithm),
  and **UTS #51** (Unicode Emoji Presentation).
- **ECMA-48 / ANSI CSI** and **OSC 8** terminal hyperlink escape sequence handling.
