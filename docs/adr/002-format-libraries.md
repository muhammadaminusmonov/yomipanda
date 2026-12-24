# ADR-002: Libraries for each file format

Date: 2026-12-15 · Status: **Accepted** — hayro chosen by the owner 2026-12-24 (replaced MuPDF the same day)

All libraries must be compatible with GPL-3.0 (see the [license](../../LICENSE)).

| Format | Library | License | Note |
|---|---|---|---|
| CBZ (zip) | `zip` crate | MIT | |
| CBR (rar) | libarchive | BSD | Reads RAR4/RAR5. **Not** unrar: its license forbids reuse and is GPL-incompatible |
| CB7 (7z) | libarchive or `sevenz-rust` | BSD / Apache-2.0 | |
| Images in comics (JPEG, PNG, WebP, AVIF) | `image` crate + platform decoders | MIT/Apache | Prefer the OS decoder where it is faster |
| EPUB | own parser on `zip` + `quick-xml`; layout by native web view or own engine | MIT | Layout choice to be made in a later ADR |
| FB2 | own parser on `quick-xml` | MIT | Simple XML format |
| TXT | own, with encoding detection (`chardetng`, `encoding_rs`) | MIT/Apache | Russian/Uzbek legacy encodings matter |
| DjVu | DjVuLibre | GPL-2.0+ | Compatible with GPL-3.0 |
| MOBI/AZW3 (DRM-free) | own reader or `mobi` crate | MIT | DRM-protected files are refused, never cracked |
| PDF | **hayro** (pure Rust) | MIT / Apache-2.0 | See below |

## PDF engine — hayro (decided)

**Decision (owner, 2026-12-24): [hayro](https://github.com/LaurenzV/hayro)**, a PDF
renderer written in pure Rust (MIT/Apache-2.0, no unsafe code).

Why:
- Pure Rust, so a broken or malicious PDF can't cause the memory bugs a C engine can.
- No license catch: Yomipanda stays plain GPL-3.0 (MuPDF would have made builds AGPL).
- No C library to cross-compile for every platform; simpler builds.
- The owner wants to back a young project: we report problems and send fixes upstream
  on GitHub instead of working around them silently.

Known risk: its author says it renders almost any PDF but is still working on
robustness, speed, and API stability.

How we contain the risk:
- The PDF engine sits behind one Rust trait in `core/`; nothing else depends on hayro.
- hayro must pass the PDF part of the sample-file set and the speed target in
  [PRD](../PRD.md) R5 (page turn under 100 ms on the weakest test device).
- Any failure becomes a GitHub issue or pull request to hayro, linked from our task.
- **Fallback:** if a failure blocks a release and can't be fixed upstream in time,
  switch to PDFium (BSD, no license change) behind the same trait. MuPDF stays a last
  resort because of AGPL.

| | hayro | PDFium (fallback) | MuPDF (last resort) |
|---|---|---|---|
| Language | Rust | C++ | C |
| License | MIT/Apache-2.0 | BSD | AGPL-3.0 |
| Maturity | Young, actively developed | Mature (Chrome) | Mature |
