---
id: TASK-1
title: 'Owner decisions: minimum supported phones and PDF engine'
status: Done
assignee: []
created_date: '2026-12-15T17:45:55Z'
updated_date: '2026-12-24T11:28:00Z'
labels:
  - decision
dependencies: []
priority: high
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Two open questions block the core. 1) Oldest phones: Android 5+ only (recommended) or also a 2010-era Lite app. 2) PDF engine: MuPDF (AGPL) or PDFium (BSD). See docs/PRD.md Open questions, docs/adr/001 and 002.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 Owner has chosen minimum Android version
- [x] #2 Owner has chosen PDF engine
- [x] #3 ADR-001 and ADR-002 status updated to Accepted
<!-- AC:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
Owner decided 2026-12-24: supported if the Rust core runs on it, which means Android 5.0 (API 21)+; PDF engine MuPDF. Android UI switched from Compose to classic Views to keep Android 5 (new AndroidX defaults to API 23). Recorded in docs/PRD.md, ADR-001, ADR-002, HLD.

Same day: owner switched PDF engine from MuPDF to hayro, to support the young project and contribute upstream. PDFium is the fallback. ADR-002 updated.
<!-- SECTION:NOTES:END -->
