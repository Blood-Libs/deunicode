# NOTICE

`deunicode` (`Blood-Libs/deunicode`) is a pure Blood `v0.0.26` Unicode-to-ASCII
transliteration and URL slug library with 100% bit-for-bit transliteration table
parity against `deunicode 1.6.2` and URL slugging parity against `slug 0.1.6`.

## Upstream Data & References

### 1. `deunicode` `1.6.2` (Transliteration Dataset & Semantics)
- **Project:** `kornelski/deunicode` (crate `deunicode` `1.6.2`, 92.4M+ downloads on crates.io)
- **Repository:** <https://github.com/kornelski/deunicode>
- **Crates.io `deunicode 1.6.2` VCS SHA (`.cargo_vcs_info.json`):** `cfb8552fbbdf6d1f3f996ee4f2e78ec5e482bcef`
- **Original Authors / Copyright:**
  - Copyright (c) 2015, Amit Chowdhury (`<amitc97@gmail.com>`)
  - Copyright (c) 2018-2021, Kornel Lesinski (`<kornel@geekhood.net>`)
  - Copyright (c) 2020-2021, Hunter WB (`<hunterwb.com>`)
- **License:** BSD-3-Clause (reproduced in full below)
- **Underlying Unicode Mapping Sources Credited by Upstream:**
  - Perl [`Text::Unidecode`](http://search.cpan.org/~sburke/Text-Unidecode-1.30/lib/Text/Unidecode.pm) by Sean M. Burke (2001)
  - [Unicodey](https://unicodey.com) by Cal Henderson
  - [gh emoji](https://lib.rs/gh-emoji)
  - [any_ascii](https://anyascii.com/)

The compact O(1) lookup tables in `tables.blood` (`MAPPING`, `PTR_IDX`, `PTR_DATA`)
are derived directly from the `deunicode 1.6.2` dataset (`src/mapping.txt` and
`src/pointers.bin`), deduplicated into 709 unique 128-entry pointer blocks with a
direct zero-indirection prefix for `U+0000..=U+04FF`, and exhaustively verified
bit-for-bit across all 1,114,112 Unicode code points.

### 2. `slug` `0.1.6` (URL/Filename Slug Semantics)
- **Project:** `Stebalien/slug-rs` (crate `slug` `0.1.6`, 51.8M+ downloads on crates.io)
- **Repository:** <https://github.com/Stebalien/slug-rs>
- **Original Author:** Steven Allen
- **Original License:** MIT OR Apache-2.0
- **Semantics Implemented (`slug.blood`):** `slugify` / `slugify_into` / `slugify_len`
  transliterating non-ASCII scalars via `deunicode_char` (`None -> "-"`), lowercasing
  ASCII letters, collapsing runs of non-alphanumeric bytes into single `'-'`, and
  trimming leading and trailing `'-'`.

## Full BSD 3-Clause License Text (Upstream `deunicode 1.6.2`)

```text
Copyright (c) 2015, Amit Chowdhury
Copyright (c) 2018-2021, Kornel Lesinski
Copyright (c) 2020-2021, Hunter WB <hunterwb.com>

Redistribution and use in source and binary forms, with or without modification,
are permitted provided that the following conditions are met:

 * Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.
 * Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.
 * The names of this software's contributors may not be used to endorse or
   promote products derived from this software without specific prior written
   permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
(INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON
ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
