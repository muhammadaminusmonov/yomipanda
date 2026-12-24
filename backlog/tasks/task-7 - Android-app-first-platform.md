---
id: TASK-7
title: Android app (first platform)
status: To Do
assignee: []
created_date: '2026-12-15T17:45:56Z'
updated_date: '2026-12-24T11:08:53Z'
labels:
  - android
dependencies: []
ordinal: 7000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Kotlin + classic Android Views (minSdk 21, Android 5.0+) on top of core via UniFFI. No Jetpack Compose: new AndroidX defaults to API 23. See docs/HLD.md and docs/adr/001-native-ui-shared-core.md.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Page turn under 100 ms and cold start under 2 s on the weakest test device
- [ ] #2 Force-close mid-page, reopen, same spot
- [ ] #3 Original files byte-identical after reading
<!-- AC:END -->
