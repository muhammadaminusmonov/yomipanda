---
id: TASK-3
title: 'Core: library database, fingerprints, and positions'
status: To Do
assignee: []
created_date: '2026-12-15T17:45:56Z'
labels:
  - core
dependencies: []
priority: high
ordinal: 3000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Implement docs/adr/003-storage-and-positions.md: SQLite in WAL mode, BLAKE3 fingerprint, positions table, export/import.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Rename/move a file and its position is kept
- [ ] #2 Killing the process during a save never corrupts the database
- [ ] #3 Export then import into an empty library restores everything
<!-- AC:END -->
