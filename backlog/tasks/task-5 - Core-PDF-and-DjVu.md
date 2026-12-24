---
id: TASK-5
title: 'Core: PDF and DjVu'
status: To Do
assignee: []
created_date: '2026-12-15T17:45:56Z'
updated_date: '2026-12-24T11:28:00Z'
labels:
  - core
dependencies: []
ordinal: 5000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Render PDF with hayro (pure Rust) behind a PdfEngine trait; DjVu with DjVuLibre. Every hayro problem found becomes an upstream GitHub issue or pull request linked here. Fallback: PDFium behind the same trait. See docs/adr/002-format-libraries.md.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 All PDF/DjVu samples render; 500 MB PDF opens without loading it whole
- [ ] #2 hayro meets the PRD R5 speed target on the weakest test device
- [ ] #3 Every hayro failure is reported upstream and linked in this task
<!-- AC:END -->
