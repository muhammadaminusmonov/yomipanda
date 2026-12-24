# ADR-001: Native screens per platform, one shared core in Rust

Date: 2026-12-15 · Status: **Accepted** (minimum versions accepted by the owner 2026-12-24)

## Context

The owner wants the app as native as possible on every platform, because smoothness is
the product. Writing format handling five times would multiply bugs and work.

## Decision

1. **Screens are native per platform** (Kotlin with classic Android Views, Swift/SwiftUI, WinUI 3, GTK4).
   No cross-platform UI toolkit (Flutter, React Native, Electron).
2. **One shared core** for formats, rendering, library, and positions.
3. **The core is written in Rust**, wrapping proven C/C++ format libraries where they exist.
   - Every file a user opens is untrusted input. Rust prevents most of the memory bugs that
     turn a broken or malicious file into a crash or a security hole.
   - [UniFFI](https://github.com/mozilla/uniffi-rs) generates Kotlin and Swift bindings,
     so the Android and Apple apps don't need hand-written glue. Windows and Linux use a
     plain C interface.

## Minimum platform versions — Accepted

**Owner's rule:** a device is supported if the Rust core runs on it.

Rust supports every API level the latest LTS Android NDK supports
([Rust platform docs](https://doc.rust-lang.org/rustc/platform-support/android.html)).
Current NDKs (r26 and newer) support Android 5.0 (API 21) as their lowest version.

| Platform | Minimum | Why |
|---|---|---|
| Android | 5.0 (API 21, 2014) | Lowest version the Rust core can run on |
| iPhone/iPad | iOS 15 | What current Apple tools and SwiftUI realistically support |
| Mac | macOS 12 | Same |
| Windows | 10 (1809+) | WinUI 3 requirement |
| Linux | Distros with GTK 4 | — |

**Android screens use classic Android Views, not Jetpack Compose.** New AndroidX
libraries, Compose among them, now default to Android 6.0 (API 23) as their lowest
version. That would drop Android 5 phones the Rust core can serve. Classic Views are also
lighter on memory and start faster on weak phones. Any AndroidX library we add must
support API 21, or we use the plain Android API instead.

**2010-era phones are not supported:** neither Rust nor current Apple tools can target
them. There is no "Lite" app.

## Consequences

- Four UI codebases to maintain; the core keeps them thin.
- Contributors need Rust plus one platform language.
