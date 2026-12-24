# Implementation tasks

P0 is the MVP. Complete the vertical workflow with real imported data. The task checklist below is intentionally unchecked until implementation and verification. Time estimates are rough for a solo developer using coding assistance and may vary with browser and parser complexity.

## Phase 1 — Foundation and source integrity (2–3 days)

- [ ] TASK-001 Create the Vite React TypeScript application and package scripts (NFR-DEV-001). Configure strict types, lint, unit/E2E tools, static build, local assets and test fixtures.
- [ ] TASK-002 Define pure core source and snapshot types plus source-coordinate functions (REQ-SRC-001). Validate paths, UTF-8, captured bytes, hash and safe downloads. Preserve BOM/CRLF.
- [ ] TASK-003 Implement format/role classification, Markdown AST parsing, hierarchy and complete partition with raw fallback (REQ-IMP-003, REQ-SRC-002). Add unit tests for generic docs, code/comment/front matter, tables, no headings, empty file, malformed file and offsets.
- [ ] TASK-004 Compute source coverage and verify original byte hash (REQ-SRC-003). Test exact round trip and partition invariants.
- [ ] TASK-005 Implement browser importer for folder and multiple files, import review, exclusions, limits, progress, cancel and failed/partial import states (REQ-IMP-001, REQ-IMP-002, NFR-PERF-001, NFR-REL-001). Worker/chunk boundary and generation token.

**Gate A:** Import fixtures from real file inputs and validate every accepted file's bytes and source segment partition; invalid inputs produce explicit diagnostics without altering previous projects.

## Phase 2 — Project workspace and source browser (2–3 days)

- [ ] TASK-006 Build shell, project picker, project switcher and responsive navigation (REQ-PRJ-001, NFR-UX-001).
- [ ] TASK-007 Build Overview with real derived features/files and initial counts (REQ-VIS-001); finish trace/task metrics once the respective indices exist.
- [ ] TASK-008 Implement document list, outline, Source mode, source range navigation, line jumping, copy and exact original downloads (REQ-VIS-003, REQ-SRC-001).
- [ ] TASK-009 Implement safe rendered Markdown, GFM, existing Mermaid rendering plus source fallback and safe reference behavior (REQ-VIS-003, REQ-VIS-004, NFR-SEC-001).
- [ ] TASK-010 Build Source coverage view, import diagnostics, verify-originals action and unclassified source navigation (REQ-SRC-003).

**Gate B:** On both demo projects, browse every accepted document and navigate to exact ranges. Demonstrate comments, code fences, table, Mermaid error fallback, and download bytes. No remote document requests.

## Phase 3 — Visual exploration and full-text search (2–3 days)

- [ ] TASK-011 Implement hierarchy projection, stable IDs, graph layout, bounded expansion and hidden-node diagnostics (REQ-VIS-002, REQ-VIS-005).
- [ ] TASK-012 Build interactive map with zoom/pan, fit/reset, expand/collapse, accessible outline, breadcrumbs and contextual inspector; link selection to the actual source reader (REQ-VIS-002, REQ-VIS-005).
- [ ] TASK-013 Implement project-local literal full-text search, filters, safe excerpts, stable offsets, result paging, debounce and stale-result protection (REQ-SRCH-001). Wire UI and keyboard controls.

**Gate C:** Select a feature, expand to a heading, open its original source, search unclassified text and jump to a source hidden by graph-node limits. Test keyboard and narrow layout.

## Phase 4 — Traceability and checklists (2–3 days)

- [ ] TASK-014 Implement documented declaration and active mention patterns, collision detection, local link/anchor resolver and explicit evidence (REQ-TRC-001). Cover ambiguous IDs across files/features and excluded code/comment occurrences.
- [ ] TASK-015 Implement traceability matrix, evidence drawer, missing/ambiguous/unresolved diagnostics and optional visible-reference edge toggle, using the same source navigator (REQ-TRC-002).
- [ ] TASK-016 Extract GFM task lists and progress, excluding code examples; finish counts on Overview and label task progress independently (REQ-TRC-003, REQ-VIS-001).

**Gate D:** REQ-EA-012 opens correct design and task source. Duplicate declarations produce an ambiguous diagnostic unless explicitly disambiguated. Missing references remain visible. No completion claims derived from links.

## Phase 5 — Persistence, refresh and release (2–3 days)

- [ ] TASK-017 Implement opt-in IndexedDB saves, reload/re-index, rename, project removal, clear-saved and quota failure handling (REQ-PRJ-001, REQ-PRJ-002).
- [ ] TASK-018 Implement re-import diff and atomic replacement with cancellation, added/removed/changed/unchanged counts and saved-revision status (REQ-IMP-004).
- [ ] TASK-019 Validate isolation, safe rendering and no remote network use across all workflow screens (NFR-PRIV-001, NFR-SEC-001, NFR-REL-001). Fix any security or data integrity issue.
- [ ] TASK-020 Validate scale using synthetic fixtures, responsive behavior and accessibility; record measured results and known limits (NFR-PERF-001, NFR-UX-001).
- [ ] TASK-021 Run complete test suite, lint, typecheck, production build and preview. Write README with exact commands, supported syntax, privacy/limits, import examples and test outcomes (NFR-DEV-001). Finish traceability check.

**Gate E:** Complete end-to-end flow for two projects, including save/reload, snapshot updates, source byte download, search and references, plus negative security/error tests. No unresolved P0 failure should be represented as completed.

## Suggested release checkpoints

| Release | Deliverable |
|---|---|
| 0.1 | Import, exact source, source coverage, document browser |
| 0.2 | Map and search |
| 0.3 | Traceability and progress |
| 1.0 | Saved projects, refresh and tested MVP |

Approximate total: 10–15 focused development days for all P0 requirements; prototype views may appear sooner. The roadmap is separate from this checklist.
