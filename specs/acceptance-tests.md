# Acceptance and verification contract

Tests below specify observable behavior. Use Vitest for pure algorithms, integration tests for browser adapters/UI components and Playwright for user journeys. Manual checks may supplement automated tests for actual folder pickers and accessibility. Demo files are synthetic; generate additional temporary fixtures in tests. Verify production build as well as development mode. IDs below are stable.

## 1. Import, project and persistence

| Test ID | Requirements | Scenario and expected result |
|---|---|---|
| TC-001 | REQ-IMP-001, REQ-IMP-002 | Open guardian-demo folder. Review shows supported candidates, relative paths, sizes and categories. Select all supported files; snapshot contains exactly those successfully decoded. Import reports excluded/unsupported counts. Open .kiro files successfully. |
| TC-002 | REQ-IMP-001, REQ-IMP-002, NFR-SEC-001 | Multi-file input with duplicate basename, traversal/absolute path rejected at adapter boundary, invalid UTF-8 and oversized file report exact reason. A canceled or zero-success import leaves prior snapshot unchanged. Confirm any partial result before commit. |
| TC-003 | REQ-IMP-003 | Import Kiro and generic demo separately. Check feature group/role behavior. Add test fixtures using Spec Kit and OpenSpec paths. All supported files shown and mixed format classification deterministic. |
| TC-004 | REQ-PRJ-001, NFR-REL-001 | Open two projects both containing REQ-EA-012 and requirements.md names; switch and rename. Search, map, evidence and counts never leak between project IDs. Removing one leaves the other intact. |
| TC-005 | REQ-PRJ-002 | New imported project is not persisted by default. Reload before saving and verify no source is restored. Re-import, explicitly save, reload and compare bytes/hash/paths. Stop saving and verify memory remains while stored data disappears. Confirm removal and clear-all behavior. |
| TC-006 | REQ-PRJ-002, NFR-REL-001 | Simulate quota/transaction failure during save. Old saved revision remains usable, memory snapshot retained and visible error. No partial saved revision reported as success. |
| TC-007 | REQ-IMP-004, REQ-PRJ-002 | Modify fixture copy: add/remove/modify one file and leave another unchanged. Re-import review reports each path correctly. Cancel retains old revision. Confirm replaces current memory revision atomically. Reload before Save restores previously saved revision; Save and reload preserves updated revision. |
| TC-008 | REQ-IMP-004, NFR-REL-001 | A re-import with deselected and failed paths shows removal consequences. Abort indexing and verify no stale commit. Switch projects during a slow search and verify stale results are discarded. |

## 2. Source integrity and parsing

| Test ID | Requirements | Scenario and expected result |
|---|---|---|
| TC-009 | REQ-SRC-001, REQ-SRC-003 | Import known bytes with BOM, CRLF, non-ASCII Unicode, lone CR, tabs, trailing spaces and final newline variations. SHA-256 and downloaded bytes equal fixture. Source ranges and 1-based line mapping target correct characters. |
| TC-010 | REQ-SRC-002 | Markdown with heading hierarchy, Setext heading, headings inside code fence, front matter, HTML comment, list nesting, table, blank regions and text outside recognized syntax. No fake fenced heading; partition slices concatenate exactly to decoded text with no overlaps or gaps. |
| TC-011 | REQ-SRC-002, REQ-VIS-003 | Force adapter/AST failure. File remains accepted and available via raw fallback. Document with no headings opens Entire document; empty file is “Empty, preserved” and downloadable. |
| TC-012 | REQ-SRC-003 | Coverage distinguishes accepted/failed/skipped, raw segment count and indexed code units. Empty denominator does not divide by zero. Verify originals rehashes stored bytes; deliberately corrupted bytes produce mismatch warning. Source coverage does not claim semantic completeness. |
| TC-013 | REQ-VIS-003, REQ-SRC-001 | Navigate from outline to heading, switch Rendered/Source, jump to a line, copy original selected text and download exact bytes. Comments/code/unknown content recoverable in Source. |
| TC-014 | REQ-VIS-004, NFR-SEC-001 | Render valid supplied Mermaid on demand, show exact fence text. Invalid syntax and unsafe directives yield safe source fallback; no document-derived scripts/network requests. |

## 3. UI, search and graph

| Test ID | Requirements | Scenario and expected result |
|---|---|---|
| TC-015 | REQ-VIS-001 | Overview values derive from active imported project. Feature/card selection navigates to corresponding view. Shared project docs visible. Empty metrics display meaningful state. |
| TC-016 | REQ-VIS-002 | Select root → expand feature → expand document → expand nested heading. Pan, zoom, fit/reset, collapse and inspect selected node work. Source action opens exact original range. Keyboard outline exposes equivalent content. |
| TC-017 | REQ-VIS-005 | Generate >200 graph nodes. Canvas cap and hidden count work; outline and search reach nodes not drawn. No files removed from coverage or reader because of graph cap. |
| TC-018 | REQ-SRCH-001 | Search 'guardian-audit-marker' from an HTML comment, literal '[x]' and Unicode case-sensitive-offset edge cases. Find exact source ranges, including hidden graph nodes. No query treated as regex. |
| TC-019 | REQ-SRCH-001 | Generate >100 matching lines. Verify accurate count, paging, filters by feature/path/role, clear filters, case-insensitive search and navigation from a later page. Empty/no-match state works and stale query results discarded. |
| TC-020 | NFR-UX-001 | Use primary flow without mouse via accessible outline; tab focus, Escape, dialogs and selection focus correct. Light/dark contrast check. Test 1440, 1024 and 390 widths, no required horizontal page scroll; canvas independently pans and raw text/code/table inside bounded regions. |

## 4. Reference and task evidence

| Test ID | Requirements | Scenario and expected result |
|---|---|---|
| TC-021 | REQ-TRC-001, REQ-TRC-002 | Guardian demo REQ-EA-012 declared once in requirements, mentioned in design and tasks. Open matrix design/task evidence and verify exact lines. Code/comment occurrences do not create active links. |
| TC-022 | REQ-TRC-001, REQ-TRC-002 | REQ-DUP-001 declared in two feature requirements. Unqualified mention is Ambiguous with distinct candidates. Local explicit Markdown link with agreed ID to unique target resolves. Duplicate declarations distinct. |
| TC-023 | REQ-TRC-001 | Orphan REQ-EA-999 displays Unresolved; invalid/unknown local anchor visible with fallback file if available. Supported local link navigates correctly. Absolute/traversal or unsafe scheme blocked. |
| TC-024 | REQ-TRC-002 | A requirement with no design/task/tests shows No detected link. Trace rows distinguish evidence and missing relationships. Reference-only and checked-task data never label requirement “Verified”, “Passed” or “Implemented”. |
| TC-025 | REQ-TRC-003, REQ-VIS-001 | Count real GFM checked/unchecked checkboxes, including nesting, exclude fenced/prose '[x]'. Task files with no list show no checklist detected. Counts match data/source ranges. |

## 5. Security, scale and delivery

| Test ID | Requirements | Scenario and expected result |
|---|---|---|
| TC-026 | NFR-PRIV-001, NFR-SEC-001 | Intercept browser network after static assets loaded. Import, index, read, render diagrams, search, save and switch projects. No external requests. Try Markdown remote image, script, onerror, javascript/data/file URL and Mermaid click/config injection. None executes or automatically navigates/fetches. Original inputs remain downloadable. |
| TC-027 | NFR-PERF-001 | Generate exactly 100 supported text files totaling 10 MiB with typical headings/lists/paragraphs and IDs. Record machine/browser and import time; target 10s. Record search response after debounce; target ≤300ms. Graph cap enforced. Test cancel and 1001 selected supported files, 2MiB+1 file and 30MiB+1 aggregate; actionable limit reporting. Document actual results. |
| TC-028 | NFR-REL-001 | Simulate render exception, worker error, storage failure and invalid input. Raw reader remains reachable where recoverable; state transitions clear; prior snapshot intact; no stale index mixing. |
| TC-029 | NFR-DEV-001 | Fresh repository install using lockfile; npm run lint, typecheck, test, test:e2e and build. Start static preview. README steps and supported/unsupported inputs accurate. All P0 requirements traced to tests. |

## 6. Concrete demo expectations

Guardian demo, after importing all supported files:
- Eight accepted files across authentication, emergency-access, and shared/global docs.
- REQ-EA-012 has one requirement declaration and explicit mentions in emergency-access design and tasks, no actual test run.
- REQ-EA-013 has no design/task reference.
- REQ-DUP-001 has one declaration in each feature. A plain mention stays ambiguous; the explicit link to a unique, matching heading can resolve.
- REQ-EA-999 is orphaned.
- `guardian-audit-marker` can be located in original source even if not visible in Rendered.
- Existing Mermaid flow and invalid diagram fallback exercise REQ-VIS-004.
- Emergency access tasks have two checked out of three parsed checkboxes; the fenced checkbox is excluded.
- Generic folder can be imported with no Kiro/Spec Kit naming conventions and contains another REQ-EA-012. No cross-project linking.

## 7. Definition of done

Run tests and record actual pass/fail, measured performance and environment limitations. Manual tests must have reproducible steps and observations. Verify all P0 requirements; if an environment blocks desktop browser automation, clearly report unverified cases and leave the corresponding verification task unchecked. Test fixtures and generated input must not be hard-coded into the production parsers.
