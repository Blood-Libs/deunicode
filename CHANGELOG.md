# Changelog

All notable changes to `deunicode` (`Blood-Libs/deunicode`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Compact Hybrid O(1) Tables (`tables.blood`):** Full `deunicode 1.6.2` dataset
  (79,830 mapped scalars across `U+0000..=U+222DD`) encoded as a 56,405-byte pure-ASCII
  `MAPPING` pool plus 709 deduplicated 128-entry pointer blocks (272,257 bytes) with a
  direct zero-indirection prefix for `U+0000..=U+04FF` and a 2,168-byte second-stage
  index (`30.6%` smaller raw than flat pointers; 100% bit-for-bit verified across all
  1,114,112 Unicode code points).
- **Core Value Types (`types.blood`):** Zero-allocation `DeunicodeError`,
  `DeunicodeErrorKind`, `CharMapping` (`len`, `is_empty`, `byte`, `first_byte`,
  `last_byte`, `eq_bytes`, `copy_into`, `to_str`), `DeunicodeCow` (`Unchanged`, `Owned`),
  `AsciiChunk`, and `AsciiCharsIter`.
- **SIMD Zero-Alloc Transliteration Engine (`deunicode.blood`):** Fused `u8x32`/`u8x16`
  SIMD scan-and-copy for `< 0x7F` ASCII prefixes, `u8x16` interior printable-ASCII run
  copy, strict RFC 3629 UTF-8 validation, zero-backtrack `pending_space` trimming state
  machine, `deunicode_into`, `deunicode_with_tofu_into`, `deunicode_with_tofu_range_into`,
  `deunicode_len`, `deunicode_with_tofu_len`, `deunicode_char`, `deunicode_char_bytes`,
  `deunicode_char_into`, `deunicode_scalar`, `deunicode_with_tofu_cow`, `deunicode`,
  `deunicode_with_tofu`, `to_ascii_lossy`, and `is_pure_ascii`.
- **URL/Filename Slugging (`slug.blood`):** `slugify`, `slugify_into`,
  `slugify_range_into`, and `slugify_len` with 100% bit-for-bit parity against
  `slug 0.1.6`.
- **Verification Suite:** 60 tests across `deunicode_tests.blood` and
  `budget_property_tests.blood` covering upstream `deunicode 1.6.2` and `slug 0.1.6`
  examples, 5 `@budget(max_heap_allocs: 0)` proofs, 6 `std.Tape` property tests, and
  3 zero-trap fuzz suites.
