# Yomipanda — High-Level Design

Status: approved shape, 2026-12-15. Details are decided in the [ADRs](adr/).

## Shape

```
 Android (Kotlin)   iPhone/iPad/Mac (Swift)   Windows (WinUI 3)   Linux (GTK4)
        \                    |                      |                 /
         \------------- thin native bindings per platform -----------/
                                   |
                         core/  (one shared library)
          format readers · page rendering · library database · positions
```

**Native screens, one shared core.** Everything the user touches (screens, gestures,
menus, system file pickers) is written natively for each platform so it feels at home and
stays fast. Everything that is the same everywhere — opening formats, rendering pages,
the library database, reading positions — is written once in `core/`, so a fix lands on
every platform at once. See [ADR-001](adr/001-native-ui-shared-core.md).

## Core responsibilities

- **Formats:** detect type by content (not extension); open, list chapters/pages, render a
  page to an image or lay out text. Libraries in [ADR-002](adr/002-format-libraries.md).
- **Library:** one SQLite database per device. See [ADR-003](adr/003-storage-and-positions.md).
- **Positions:** saved on every page turn; keyed by a content fingerprint of the file.
- **Speed rules:** never load a whole file into memory; decode only the visible page plus
  one ahead and one behind; cache rendered pages on disk with a size limit; do heavy work
  off the screen thread.

## Platform apps

| Platform | Language / UI | Talks to core via |
|---|---|---|
| Android | Kotlin, classic Android Views, Android 5.0+ | UniFFI (JNI) |
| iPhone, iPad, Mac | Swift, SwiftUI with UIKit/AppKit where needed | UniFFI (C interface) |
| Windows | C# WinUI 3 | C interface (P/Invoke) |
| Linux | GTK4 | C interface |

## Folder layout (planned)

```
core/      shared library + tests + sample files
android/   Android app
apple/     iPhone, iPad and Mac app
windows/   Windows app
linux/     Linux app
docs/      PRD, HLD, ADRs
backlog/   tasks
```

## Build order

Docs → core → Android → Apple → Windows → Linux. Sync, donations, and community come later.
