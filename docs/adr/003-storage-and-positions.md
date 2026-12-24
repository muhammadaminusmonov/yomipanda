# ADR-003: How the library, files, and reading positions are stored

Date: 2026-12-15 · Status: **Accepted**

## Rules

1. **Originals are read-only.** Yomipanda never writes to, moves, or deletes a user's file.
   (Deleting from the library removes only our record, unless the user explicitly asks to
   delete the file too.)
2. **Files are found by fingerprint, not by name.** Fingerprint = hash (BLAKE3) of the file
   size + first 64 KB + last 64 KB. Fast even for huge files; renaming or moving a file
   keeps its position and history. A full hash is computed in the background only to
   resolve rare collisions.
3. **One SQLite database per device**, in WAL mode with `synchronous=NORMAL`. A crash or
   power loss cannot corrupt it; at worst the last fraction of a second is lost.
4. **Position is saved on every page turn** (debounced to at most once per second while
   scrolling) and always when the app goes to the background.

## Position format

Stored per book, valid across devices and app versions:

- Page-based formats (PDF, DjVu, comics): page index + scroll offset within the page (0–1).
- Text formats (EPUB, FB2, TXT, MOBI): chapter index + character offset in that chapter,
  plus a short text snippet to re-find the spot if the layout changes.

## Tables (first version)

- `books` — fingerprint, title, author, format, cover thumbnail path, added date
- `locations` — fingerprint → last known file location(s) on this device
- `positions` — fingerprint → position, updated time
- `settings` — per-book reading mode (left-to-right, right-to-left, vertical) and zoom

## Files the app owns

- Cover thumbnails and page cache live in the app's cache folder, size-limited, safe to
  delete at any time (the OS may also clear them).
- **Export:** one file (zip of a JSON dump) with books, positions, and settings — never
  the books themselves. Import merges by fingerprint, keeping the newer position.

## Consequences

- Two different files with the same first/last 64 KB and size would collide; handled by
  the background full hash.
- Sync between devices later only needs to exchange the `positions` table.
