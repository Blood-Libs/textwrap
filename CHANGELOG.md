# Changelog

All notable changes to `textwrap` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-30

### Added
- Initial pure-Blood (`caps: []`, `0 unsafe`, `0 external deps`) `textwrap` library targeting Blood `v0.0.26` (native LLVM, Blood BIR VM, and freestanding `wasm32-unknown-unknown`).
- **Unicode Display Width & ANSI Preservation (`width.blood`):**
  - `display_width` and `display_width_range` with printable ASCII fast path (`0x20..=0x7E` -> `+1` without UTF-8 decoding), zero heap allocations (`@budget(max_heap_allocs: 0)` verified), CSI (`\x1b[...m`) and OSC 8 hyperlink (`\x1b]8;;...\x1b\\` / `\x07`) skipping, and self-contained combining/CJK/Fullwidth/Emoji range tables.
  - Zero-copy `Word`, `WordSpan`, `LineRange`, `Fragment` trait, `Word.break_apart_into`, and `break_words`.
- **Word Separators (`word_separators.blood`):**
  - `WordSeparator.AsciiSpace`, `WordSeparator.UnicodeBreakProperties` (UAX #14 essential rules with ANSI escape preservation and non-breaking glue/joiner handling), and `WordSeparator.Custom(fn(str) -> Vec<WordSpan>)`.
- **Word Splitters (`word_splitters.blood`):**
  - `WordSplitter.NoHyphenation`, `WordSplitter.HyphenSplitter`, `WordSplitter.EnUsHyphenation` (embedded Franklin Liang 1983 / TeX pattern engine + `liang_hyphenate`), and `WordSplitter.Custom(fn(str) -> Vec<u64>)`.
- **Wrapping Algorithms (`wrap_algorithms.blood`):**
  - `WrapAlgorithm.FirstFit` (`wrap_first_fit` + zero-`Word`-alloc ASCII fast path `wrap_first_fit_ascii`).
  - `WrapAlgorithm.OptimalFit(Penalties)` implementing Knuth-Plass balanced wrapping in strict **O(n)** linear time via Wilber (1988) + SMAWK (1987), with `OverflowError` protection and differential verification against an O(n²) DP oracle.
  - `WrapAlgorithm.Custom(fn([Word], [u64]) -> Vec<LineRange>)`.
- **Full High-Level API (`lib.blood`, `indentation.blood`, `refill.blood`, `columns.blood`):**
  - `LineEnding` (`LF`, `CRLF`), `Options` with fluent `.with_*` builders, `wrap`, `wrap_with`, `wrap_into`, `fill`, `fill_with`, `fill_inplace`, `indent`, `dedent`, `unfill`, `refill`, `refill_with`, `columns_inner_width`, `wrap_columns`, and `wrap_columns_with`.
- **Comprehensive Test Suite:**
  - 42 test definitions across `core_width_tests.blood`, `wrap_algorithms_tests.blood`, `wrap_fill_tests.blood`, and `property_tests.blood`, porting upstream conformance and issue regression tests plus `std.Tape` property tests (SMAWK vs O(n²) DP oracle, ASCII fast-path parity, indent/dedent roundtrips, zero-alloc budget check, and mixed Unicode+ANSI fuzzing).
