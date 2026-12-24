# Yomipanda — Product Requirements

Status: approved by the owner, 2026-12-15. Last open questions decided 2026-12-24.

## What it is

A free, open-source (GPL-3.0) reader for everything people read for fun: novels, light
novels, manga, manhwa, manhua, comics, and documents. One app opens them all, feels
instant, and never loses your place.

## Who it is for

Readers who keep their own files and want one app for all of them, including people on
cheap or old phones and slow connections.

## Must have (version 1)

| # | Requirement | How we check it |
|---|---|---|
| R1 | Opens EPUB, PDF, CBZ, CBR, CB7, FB2, DjVu, TXT, and DRM-free MOBI/AZW3 | Every file in the sample set opens; broken files show a clear message, never a crash |
| R2 | Remembers the exact reading position (page, or exact spot inside a chapter) | Force-close mid-page, reopen, land on the same spot |
| R3 | Position survives renaming or moving the file | Rename the file, reopen it, same spot |
| R4 | Never changes or deletes the user's original files | Files are byte-identical after reading |
| R5 | Smooth on weak hardware | Page turn under 100 ms, cold start under 2 s on the weakest test device |
| R6 | Reading modes for comics: page-by-page, right-to-left (manga), vertical scroll (manhwa/webtoon) | Manual check with sample files |
| R7 | Native app per platform: Android, iPhone/iPad, Mac, Windows, Linux | Each app passes the same checks |
| R8 | One-tap export and import of the library and reading positions | Export, wipe the app, import, everything is back |
| R9 | No ads, no paywalls, no tracking, works fully offline | No network calls in version 1 |

## Later (not in version 1)

- Sync of reading positions between devices
- Donate / support button (GitHub Sponsors)
- Community features (sharing what you read)
- A web version (the README lists it; it is not part of the native-first plan yet)

## Will not do

- Remove DRM or open DRM-protected books
- Sell or show ads, collect usage data

## Owner decisions (2026-12-24)

1. **Oldest phones supported:** a device is supported if Rust's shared core runs on it.
   That means Android 5.0 (2014) and newer. No separate "Lite" app. 2010-era phones are
   out. See [ADR-001](adr/001-native-ui-shared-core.md).
2. **PDF engine:** hayro (pure Rust, MIT/Apache-2.0). We report and fix its problems
   upstream on GitHub; PDFium is the fallback. See [ADR-002](adr/002-format-libraries.md).
