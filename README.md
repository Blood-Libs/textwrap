# `textwrap` (Pure Blood `v0.0.26`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/textwrap/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/textwrap/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/textwrap@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/textwrap/](https://blood-libs.github.io/textwrap/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.366 ms | 1.998 ms | **Blood 1.46× faster** |
| WASM32 `Oz` gz | 23.7 KiB | 25.3 KiB | -7% |
| Native ELF / RSS | 215.4 KiB / 1920 KiB | 344.7 KiB / 2112 KiB | -38% ELF |
| LLVM Tests | 42/42 passed (0.81s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Word wrapping, Knuth-Plass / SMAWK linear-time optimal-fit line breaking, Unicode/ANSI display
width calculation, UAX #14 line breaking, Liang/TeX English-US hyphenation, indentation,
paragraph refilling, and multi-column formatting — written in **100% pure Blood `v0.0.26`**.

- **`caps: []`** (zero host capabilities, zero I/O)
- **Zero `unsafe`**, **zero external dependencies** (only `std`)
- **Freestanding `wasm32-unknown-unknown`**, native LLVM, and Blood BIR VM compatible
- **Performance-first:**
  - Zero-copy `Word` tokens storing `(start, end, whitespace_len, penalty_len, width, ...)` byte offsets directly into the input `str` (no per-word `str` allocations)
  - Zero-heap-allocation `display_width` (`@budget(max_heap_allocs: 0)` verified) with printable ASCII fast path (`0x20..=0x7E -> +1` without UTF-8 decoding)
  - Strict **O(n)** Knuth-Plass optimal-fit via **Wilber (1988) + SMAWK (1987)**, differentially verified against an independent O(n²) DP oracle
  - Zero-`Word`-allocation greedy ASCII fast path (`wrap_first_fit_ascii`)

## Installation

Add `textwrap` to your Blood project:

```sh
blood pkg add github:Blood-Libs/textwrap@v0.1.0
```

## Quick Examples

### Optimal-Fit vs First-Fit Wrapping

```blood
namespace demo

pub fn example_wrap() {
    let text: str = "To be, or not to be: that is the question"

    // Default: Knuth-Plass / SMAWK linear-time OptimalFit
    let balanced: Vec<str> = textwrap.wrap(text, 10u64)
    // ["To be,", "or not to", "be: that", "is the", "question"]

    // Greedy O(n) FirstFit
    let greedy_opts: textwrap.Options = textwrap.Options.new(10u64)
        .with_wrap_algorithm(textwrap.WrapAlgorithm.FirstFit)
    let greedy: Vec<str> = textwrap.wrap_with(text, greedy_opts)
    // ["To be, or", "not to be:", "that is", "the", "question"]
}
```

### Indentation, Refilling, and Bullet Lists

```blood
namespace demo

pub fn example_indent_refill() {
    let opts: textwrap.Options = textwrap.Options.new(15u64)
        .with_initial_indent("- ")
        .with_subsequent_indent("  ")
    let bullet: str = textwrap.fill_with("Memory safety without garbage collection.", opts)
    // "- Memory safety\n  without\n  garbage\n  collection."

    let quote: str = "> Memory\n> safety without garbage\n> collection.\n"
    let reflowed: str = textwrap.refill(quote, 20u64)
    // "> Memory safety\n> without garbage\n> collection.\n"

    let indented: str = textwrap.indent("foo = 123\n\nprint(foo)\n", "# ")
    // "# foo = 123\n#\n# print(foo)\n"

    let clean: str = textwrap.dedent("    first\n      second\n    third")
    // "first\n  second\nthird"
}
```

### Unicode, Emojis, ANSI CSI Colors, OSC 8 Hyperlinks, and Hyphenation

```blood
namespace demo

pub fn example_unicode_ansi_hyphen() {
    // ANSI CSI colors and OSC 8 hyperlinks are ignored in width calculation
    assert textwrap.display_width("\u{1b}[31mCafé Rouge\u{1b}[0m") == 10u64
    assert textwrap.display_width("\u{1b}]8;;http://example.com\u{1b}\\This is a link\u{1b}]8;;\u{1b}\\") == 14u64
    assert textwrap.display_width("Cafe\u{0301} 你好 😂🔥") == 14u64

    // Embedded Liang/TeX English-US hyphenation
    let hy_opts: textwrap.Options = textwrap.Options.new(18u64)
        .with_word_splitter(textwrap.WordSplitter.EnUsHyphenation)
    let hy_lines: Vec<str> = textwrap.wrap_with("textwrap: a small library for wrapping text.", hy_opts)
    // ["textwrap: a small", "library for wrap-", "ping text."]

    // Multi-column CLI/TUI layout
    let cols: Vec<str> = textwrap.wrap_columns("Foo Bar Baz Quux", 4u64, 21u64, "|", "|", "|")
    // ["|Foo |Bar |Baz |Quux|"]
}
```

## Module Overview

| File | Responsibility |
|---|---|
| `width.blood` | Compact zero-width & double-width Unicode range tables, `char_display_width`, `skip_ansi_escape_sequence` (CSI + OSC 8 ST/BEL), `display_width` / `display_width_range` (ASCII fast path), zero-copy `Word` / `WordSpan` / `LineRange`, `Fragment` trait, `break_words`. |
| `word_separators.blood` | `WordSeparator` (`AsciiSpace`, UAX #14 `UnicodeBreakProperties` with ANSI preservation, `Custom(fn(str) -> Vec<WordSpan>)`). |
| `word_splitters.blood` | `WordSplitter` (`NoHyphenation`, `HyphenSplitter`, Liang/TeX `EnUsHyphenation`, `Custom(fn(str) -> Vec<u64>)`), `liang_hyphenate`, `split_words`. |
| `wrap_algorithms.blood` | `Penalties`, `OverflowError`, `WrapAlgorithm` (`FirstFit`, `OptimalFit(Penalties)`, `Custom`), `wrap_first_fit`, `wrap_first_fit_ascii`, and strict O(n) Wilber + SMAWK `wrap_optimal_fit`. |
| `lib.blood` | `LineEnding` (`LF`/`CRLF`), `Options` + fluent `.with_*` builders, `wrap`, `wrap_with`, `wrap_into`, `fill`, `fill_with`, `fill_inplace`, `non_empty_lines`. |
| `indentation.blood` | `indent`, `dedent`. |
| `refill.blood` | `unfill`, `refill`, `refill_with`. |
| `columns.blood` | `columns_inner_width`, `wrap_columns`, `wrap_columns_with`. |

## Parity vs Upstream (`mgeisler/textwrap` @ `07fdbbb9`)

| Upstream Feature | Status | Notes |
|---|---|---|
| `wrap` / `wrap_with` / `wrap_into` | Complete | Zero-copy word pipeline; short-line & ASCII FirstFit fast paths |
| `fill` / `fill_with` / `fill_inplace` | Complete | Exact LF/CRLF and whitespace semantics |
| `Options` + fluent builders | Complete | `Options.new(width)` + `.with_*` builders (`width`, `line_ending`, `initial_indent`, `subsequent_indent`, `break_words`, `wrap_algorithm`, `word_separator`, `word_splitter`, `preserve_trailing_space`) |
| `LineEnding` (`LF`, `CRLF`) & `non_empty_lines` | Complete | Exact upstream behavior |
| `WrapAlgorithm.OptimalFit(Penalties)` (SMAWK) | Complete | Full linear-time O(n) Wilber (1988) + SMAWK (1987) + `OverflowError`, verified against O(n²) DP oracle |
| `WrapAlgorithm.FirstFit` + `wrap_first_fit` + `wrap_first_fit_ascii` | Complete | Generic `Fragment` support + zero-`Word`-alloc ASCII fast path |
| `WrapAlgorithm.Custom` | Complete | `fn([Word], [u64]) -> Vec<LineRange>` |
| `core::display_width` + ANSI CSI & OSC 8 | Complete | ASCII fast path + self-contained combining/CJK/Fullwidth/Emoji tables, 0 heap allocs |
| `WordSeparator.AsciiSpace` | Complete | Raw byte scan |
| `WordSeparator.UnicodeBreakProperties` (UAX #14) | Complete (essential) | Covers LB4–LB31 for ASCII, punctuation, NBSP/NNBSP/WJ/BOM/non-breaking hyphen, CJK, Fullwidth, emojis, ZWJ, skin-tone modifiers, RI flag pairs, and ANSI escape preservation |
| `WordSeparator.Custom` | Complete | `fn(str) -> Vec<WordSpan>` |
| `WordSplitter.NoHyphenation` & `HyphenSplitter` | Complete | Alphanumeric-surrounded hyphen detection |
| `WordSplitter.EnUsHyphenation` & `liang_hyphenate` | Compact built-in | Genuine Liang (1983) / TeX pattern engine with curated compact en-US ruleset (`left_min=2`, `right_min=3`); callers can pass custom pattern slices to `liang_hyphenate` |
| `WordSplitter.Custom` | Complete | `fn(str) -> Vec<u64>` |
| `indent` / `dedent` | Complete | Full upstream + Python stdlib roundtrip & CRLF coverage |
| `unfill` / `refill` / `refill_with` | Complete | Automatic width, prefix, and LF/CRLF detection |
| `wrap_columns` / `wrap_columns_with` | Complete | Overflow-saturating gap math, emoji/wide-char padding |
| `termwidth` (`terminal_size` OS ioctl) | Omitted by design | Requires host TTY syscall; excluded to keep `caps: []` and freestanding WASM purity |
| `unicode-linebreak-complex` (Thai/Khmer/Lao/Myanmar dictionary ML) | Out of scope | Matches upstream default (`new_for_non_complex_scripts`) |

## Known Limitations

- `termwidth()` is intentionally not included in the pure `caps: []` core; callers on host platforms should query terminal width via their TTY layer and pass it to `Options.new(width)`.
- `WordSplitter.EnUsHyphenation` embeds a compact curated TeX `hyph-en-us` pattern table (~240 patterns) rather than the full ~4,400-pattern `hyph-en-us.tex` dictionary. For full dictionaries or additional languages, use `liang_hyphenate(word, patterns, left_min, right_min)` or `WordSplitter.Custom`.
- `WordSeparator.UnicodeBreakProperties` implements the essential UAX #14 rules (matching `mgeisler/textwrap` default non-complex scripts) without dictionary-based segmentation for Thai, Lao, Khmer, or Myanmar.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`16660216949536491743`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 43-textwrap Benchmark Workload (OptimalFit SMAWK + FirstFit + Unicode/ANSI Width + Dedent/Indent)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.366 ms/call | 1.998 ms/call | **Blood 1.46× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1920 KiB | 2112 KiB | -9% |
| **Native ELF binary** (stripped release) | 215.4 KiB | 344.7 KiB | -38% |
| **Release build time** (cold) | 1.8s | 2.4s | 1.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 3.006 ms/call | 2.757 ms/call | Rust 1.09× faster |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 71.8 KiB / **28.6 KiB** | 70.4 KiB / 28.0 KiB | +2% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 51.0 KiB / **23.7 KiB** | 56.5 KiB / 25.3 KiB | -7% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=42 executed=42 passed=42 failed=0 skipped=0 refused=0` (0.81s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.46× faster natively** (`1.366 ms` vs `1.998 ms`) and Rust leads **1.09×** in WASM32 (-7% `Oz` gz), with `0 unsafe`, `caps: []`, -38% native ELF, and -9% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **MIT License** (see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md)).
Inspired by Martin Geisler's [`mgeisler/textwrap`](https://github.com/mgeisler/textwrap).
