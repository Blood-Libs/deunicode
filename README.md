# `deunicode` — Pure Blood Zero-Alloc Unicode-to-ASCII Transliteration & Slug Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/deunicode/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/deunicode/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/deunicode@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/deunicode/](https://blood-libs.github.io/deunicode/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.478 ms | 0.858 ms | **Blood 1.79× faster** |
| WASM32 `Oz` gz | 165.8 KiB | 168.4 KiB | -2% |
| Native ELF / RSS | 471.5 KiB / 2228 KiB | 765.5 KiB / 2484 KiB | -38% ELF |
| LLVM Tests | 60/60 passed (0.99s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

High-performance, zero-allocation **Unicode-to-pure-ASCII transliteration and URL slug
library** in pure **Blood `v0.0.26`**, with **100% bit-for-bit parity** against
[`kornelski/deunicode`](https://github.com/kornelski/deunicode) (`1.6.2`, 92.4M+
downloads, `BSD-3-Clause`) across all **1,114,112 Unicode code points** (79,830 mapped
scalars across `U+0000..=U+222DD`: Latin, Cyrillic, Greek, Arabic, Hebrew, Thai,
Devanagari, CJK, Hangul, symbols, and SMP emoji) plus full parity against
[`slug`](https://github.com/Stebalien/slug-rs) (`0.1.6`, 51.8M+ downloads).

## Capabilities & Scope

- **Compact Hybrid O(1) Tables (`tables.blood`):**
  - 330.8 KiB total raw data (30.6% smaller than flat 476.4 KiB tables, and smaller
    gzipped too):
    - `MAPPING` (56,405 bytes): packed pure-ASCII transliteration pool.
    - `PTR_DATA` (272,257 bytes): 709 deduplicated 128-entry × 3-byte blocks (`+1` pad
      byte for branchless `std.bytes.load_u32_le`). Blocks `0..10` (`U+0000..=U+04FF`:
      ASCII, Latin-1, Latin Extended-A/B, IPA, Combining Marks, Greek, Cyrillic) sit
      contiguously at offset 0 for single-load zero-indirection O(1) lookup.
    - `PTR_IDX` (2,168 bytes): `u16` LE block index for `U+0500..=U+222DD` with `0xFFFF`
      fast-reject for all-unmapped blocks.
- **SIMD-Accelerated Zero-Alloc Engine (`deunicode.blood`):**
  - Fused `std.simd.u8x32` + `std.simd.u8x16` scan-and-store for leading `< 0x7F` ASCII
    prefixes and `u8x16` bulk copy for interior printable-ASCII runs (`0x20..=0x7E`).
  - Zero-backtrack `pending_space` state machine matching `deunicode 1.6.2`'s
    trailing-space trimming rule bit-for-bit without overflowing exact-sized buffers.
  - Strict RFC 3629 UTF-8 validation on `[u8]` entry points (`DeunicodeErrorKind.InvalidUtf8`).
  - Zero-alloc hot paths (`@budget(max_heap_allocs: 0)`): `deunicode_into`,
    `deunicode_with_tofu_into`, `deunicode_with_tofu_range_into`, `deunicode_len`,
    `deunicode_with_tofu_len`, `deunicode_char_bytes`, `deunicode_char_into`,
    `AsciiCharsIter`, `is_pure_ascii`, and unchanged `deunicode_with_tofu_cow`.
  - Ergonomic owned API: `deunicode`, `deunicode_with_tofu`, `deunicode_with_tofu_cow`,
    `deunicode_char`, `deunicode_scalar`, `to_ascii_lossy`.
- **URL/Filename Slugging (`slug.blood`):**
  - `slugify_into`, `slugify_range_into`, `slugify_len` (`@budget(max_heap_allocs: 0)`),
    and `slugify(s: str) -> str` with 256-byte ASCII LUT and zero-backtrack `pending_dash`
    state machine matching `slug 0.1.6` bit-for-bit.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation (`@budget(max_heap_allocs: 0)`):** all `*_into`, `*_len`,
  single-char `CharMapping`, `AsciiCharsIter`, `is_pure_ascii`, and ASCII-unchanged
  `deunicode_with_tofu_cow` paths are verified under `@budget(max_heap_allocs: 0)` in
  the Blood BIR VM.
- **Thoroughly verified:** 60 tests across `deunicode_tests.blood` and
  `budget_property_tests.blood` covering upstream `deunicode 1.6.2` and `slug 0.1.6`
  suites (including Zalgo combining marks, trailing-space rules, control/DEL handling,
  SMP emojis, PUA/unmapped tofu, and RFC 3629 UTF-8 rejection), 5 zero-alloc `@budget`
  proofs, 6 `std.Tape` property tests (ASCII output, idempotence, slug laws, full
  scalar consistency), and 3 zero-trap fuzz suites.

## Installation

Add `deunicode` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "deunicode", git: "https://github.com/Blood-Libs/deunicode", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Owned String Transliteration & Slugging

```blood
assert deunicode.deunicode("Æneid") == "AEneid"
assert deunicode.deunicode("São Paulo — Crème brûlée") == "Sao Paulo -- Creme brulee"
assert deunicode.deunicode("北亰") == "Bei Jing"
assert deunicode.deunicode("🦄☣") == "unicorn biohazard"
assert deunicode.deunicode_with_tofu("a\u{E000}b", "?") == "a?b"

assert deunicode.slugify("Café com Pão — São Paulo 2026!") == "cafe-com-pao-sao-paulo-2026"
assert deunicode.slugify("My Test String!!!1!1") == "my-test-string-1-1"
```

### Zero-Alloc Buffer & Single-Character Lookup

```blood
let buf: [u8; 128] = [0u8; 128]
let n: u64 = deunicode.deunicode_into("Привет, мир! 東京", mut buf)?
assert std.bytes.eq(buf[0u64..n], "Privet, mir! Dong Jing")

let sn: u64 = deunicode.slugify_into("東京タワー 🗼", mut buf)?
assert std.bytes.eq(buf[0u64..sn], "dong-jing-tawa-tokyo-tower")

assert deunicode.deunicode_char(0x00C6u32) == .Some("AE")
assert deunicode.deunicode_char(0x5317u32) == .Some("Bei ")
assert deunicode.is_pure_ascii("hello world")
```

## Parity & Coverage vs Upstream `deunicode 1.6.2` & `slug 0.1.6`

| Capability | Upstream `deunicode 1.6.2` / `slug 0.1.6` | `deunicode` `v0.1.0` |
|---|---|---|
| Full 79,830-scalar table (`U+0000..=U+222DD`) | Yes (476.4 KiB raw) | Yes (100% bit-exact, 330.8 KiB raw) |
| `deunicode`, `deunicode_with_tofu`, `to_ascii_lossy` | Yes | Yes |
| `deunicode_with_tofu_cow` (zero-alloc ASCII fast path) | Yes (`Cow<str>`) | Yes (`DeunicodeCow` + SIMD `< 0x7F`) |
| `deunicode_char` & zero-alloc char descriptor | Yes (`Option<&'static str>`) | Yes (`deunicode_char`, `deunicode_char_bytes`, `deunicode_char_into`) |
| `AsciiCharsIter` (trailing-space trimming cursor) | Yes | Yes (`AsciiCharsIter`, zero-alloc `Copy`) |
| Zero-alloc buffer API (`deunicode_into`, `*_len`) | Via `AsciiCharsIter` loop | Built-in SIMD `deunicode_into` / `deunicode_with_tofu_into` |
| `slugify` / `slugify_into` (`slug 0.1.6` parity) | Separate crate `slug 0.1.6` | Built-in (`slug.blood`, `@budget(max_heap_allocs: 0)`) |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `deunicode` 1.6.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`8847669801948371081`), ABBA interleaving, and `5×` liveness gates. Full harness and all 280 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 278-deunicode Benchmark Workload (Multilingual Unicode-to-ASCII Transliteration)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.478 ms/call | 0.858 ms/call | **Blood 1.79× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2228 KiB | 2484 KiB | -10% |
| **Native ELF binary** (stripped release) | 471.5 KiB | 765.5 KiB | -38% |
| **Release build time** (cold) | 2.2s | 2.1s | 1.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.570 ms/call | 1.465 ms/call | **Blood 2.57× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 331.5 KiB / **166.0 KiB** | 486.2 KiB / 169.4 KiB | -2% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 328.6 KiB / **165.8 KiB** | 474.2 KiB / 168.4 KiB | -2% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=60 executed=60 passed=60 failed=0 skipped=0 refused=0` (0.99s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.79× faster natively** (`0.478 ms` vs `0.858 ms`) and **Blood is 2.57× faster in WASM32** (-2% `Oz` gz), with `0 unsafe`, `caps: []`, -38% native ELF, and -10% Peak RSS.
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

## Credits & License

- Licensed under the **BSD 3-Clause License** (see [`LICENSE`](LICENSE)).
- Upstream attributions (`deunicode 1.6.2`, `Text::Unidecode`, `slug 0.1.6`) and full
  license notices are documented in [`NOTICE.md`](NOTICE.md).
