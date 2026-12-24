# Product requirements — Spec Explorer Web

## 1. Vision and scope

**Goal:** Help people understand long spec-driven development documents quickly while being able to recover every original word, table, code block, comment and diagram declaration.

**Product form:** A standalone browser application. One app accepts different projects and builds a fresh local index from each imported snapshot. It has no dependency on the target project's language or framework and is not an IDE extension.

**Target users**
- Product owner / BA: explore the product modules and review business requirements.
- Developer / architect: locate relevant design and constraints for a feature or change.
- QA: find acceptance criteria and related tasks/tests, and identify unlinked items.
- Technical lead: review the source coverage and ambiguous or unresolved references.

**Primary workflow:** Open folder → confirm discovered files → inspect Overview → navigate Map → open source → inspect related references → search → optionally save locally → switch project or re-import.

### Success criteria
- A person can reach any included file in no more than a project selection, a document selection and a source view action.
- A user can go from a shared requirement ID to the related design and task mentions without manually searching multiple files.
- On the test fixtures, every byte of each accepted file can be downloaded unchanged and every decoded character is accounted for in the segment index.
- One built copy of the application can open at least two unrelated projects with isolated results.
- User-selected content never leaves the browser during the MVP workflow.

All numbered requirements below are P0 unless explicitly marked otherwise. A statement using “must” is testable. Examples in this brief are illustrative.

## 2. Project import and management

### REQ-IMP-001 — Open folder or files
Provide **Open folder** (directory-capable file input) and **Open files** (multi-select). Accept case-insensitive .md, .markdown, .txt, .mmd, .json, .yaml and .yml extensions as UTF-8 text. Markdown and plain text are the primary formats. JSON/YAML are browsable text in this version; schema interpretation is deferred. Ignore common dependency/build folders and .git, but allow .kiro, .specify and openspec. In folder mode, preserve relative paths including nested folders. File-mode imports preserve supplied names; duplicate paths must be resolved by the user or the import must be rejected with guidance to use folder mode.

### REQ-IMP-002 — Discovery and review
Before committing an import, present candidate path, extension/type, byte size and detected category. Allow selection and deselection of candidates and name the project. Default to conventional spec files (requirements, design, tasks, spec, plan, proposal, architecture, constitution) and supported text under recognizable spec/doc folders; if none match, select other supported candidates. A filter changes visibility, not the actual selection. Report ignored files and exclusions with reasons and a count. Never silently omit a selected file. Import must report partial failures and allow a retry. A zero-file import cannot create a project.

### REQ-IMP-003 — Format independence
Recognize Kiro (.kiro/specs/<feature>/), Spec Kit (specs/<feature>/ or .specify conventions), OpenSpec (openspec/specs/<feature>/, openspec/changes/<change>/) and generic files. Support mixed conventions in one project. Classify roles (requirement, design, task, other) and feature groups using deterministic path/name rules with a visible fallback. Unknown files and folders remain browsable. Do not require stable IDs or a special template to open a project.

### REQ-IMP-004 — Snapshot and refresh
Display the snapshot name, import date and local-save status. **Re-import snapshot** opens a fresh user-selected folder or file list; show added, changed, removed and unchanged paths relative to the prior snapshot. Confirm replacement and commit atomically. If a file is deselected or skipped on re-import, show that it will no longer be in the new snapshot. A canceled or failed refresh retains the old snapshot and its view. The app cannot directly read subsequent disk changes without a new selection.

### REQ-PRJ-001 — Multiple projects
Users can open a second project, switch between projects, rename a project, remove a project from the current session and optionally save it to the browser. Use independent project IDs and per-project indices. Same filenames and requirement IDs in different projects must never produce cross-project links. Removing a project deletes only its selected local snapshot/data, never source files. Require confirmation for deleting a saved project.

### REQ-PRJ-002 — Local persistence
Default to an in-memory session. **Save locally** explicitly stores source bytes and project metadata in IndexedDB for later reload. Provide Save / Stop saving and Remove saved copy behavior with clear status. After save, re-import produces a new in-memory revision; persisted revision changes only after another explicit save. Show saved revision/time and unsaved status; on storage failure keep the in-memory snapshot and report the error. Provide a clear-all-saved-projects control with confirmation. Explain that browser storage can be cleared or evicted and is not a backup.

## 3. Source integrity and parsing

### REQ-SRC-001 — Immutable original file
Preserve the exact input bytes, original relative path, content size, SHA-256 digest and decoded text. Recognize UTF-8 with or without BOM; reject unsupported encodings explicitly. Keep line endings and BOM in the byte download. Do not normalize or reserialize original content. Provide an **Original source** reader, line numbers, source-range highlighting, literal-text copy and **Download original**. All accepted file bytes remain available until the project is removed.

### REQ-SRC-002 — Exhaustive indexing
For each decoded file, index an ordered, non-overlapping partition of text into source segments with half-open character offsets. Include headings, paragraphs, list items or other recognized blocks plus whitespace, comments, front matter, fences, tables and all residual text. Every decoded UTF-16 code unit must belong to one segment. Unknown syntax remains in raw/residual sections. Associate segment positions with a file and 1-based line locations. Adapter failure cannot remove the file: use a generic raw partition and report the error.

### REQ-SRC-003 — Source coverage
Show imported, indexed, failed, skipped and unclassified file/segment counts. Report byte integrity (accepted files whose downloaded bytes match the recorded hash) and segment coverage (covered code units / total decoded code units) separately. Empty accepted files are marked “Empty, preserved”; zero accepted files show no coverage value. A 100% source coverage metric is never presented as proof of semantic interpretation, mapped requirements or implementation completion. Every visualization node must have a source range or be labeled as a derived grouping.

## 4. Visual exploration

### REQ-VIS-001 — Overview
Show feature groups, documents, detected requirement IDs, checked/total task items, shared/ambiguous references and coverage warnings for the active project. Clearly distinguish document and detected-ID counts from actual requirements completeness. Stat cards navigate to relevant views and filters. Display project-level files such as constitution and shared constraints.

### REQ-VIS-002 — Hierarchical map
Provide a zoomable/pannable interactive diagram. Overview shows project root and feature groups. Expanding a feature reveals documents grouped by role; expanding a document reveals top-level sections; further expansion reveals child headings. Source selection opens the exact document section. Provide collapse, zoom buttons, fit, reset and an accessible parallel outline. Use progressive expansion instead of loading a giant graph. Provide visual type distinctions and labeled hierarchy vs reference edges. Display the detail panel for any selected node, including original source location or grouping label. Unlinked or unstructured documents are accessible as document nodes.

### REQ-VIS-003 — Document reader
Provide a hierarchical outline and a document browser with **Rendered** and **Source** modes. Render Markdown safely (including lists, tables, code and links). Never execute HTML or code. The source mode must reach every character, including content not visible in rendered mode. Other supported formats display plain text with source locations; standalone .mmd may also be rendered as a Mermaid diagram. Allow reading the full document and jumping to any line. Preserve the selection when switching modes. Display raw text if parsing or rendering fails.

### REQ-VIS-004 — Existing diagrams
Detect Mermaid fences and standalone .mmd. Render the supplied Mermaid syntax on demand with strict security and a local renderer. Provide the original syntax and a clear fallback on errors or unsupported diagrams. Never infer workflows automatically in P0. Images and external resources in imported Markdown are represented by their original references/alt text and must not trigger automatic loading. Raw source remains available.

### REQ-VIS-005 — Usability at scale
Initially show at most an overview of the project and its groups. Cap visible graph nodes at a documented configurable limit (default 200); show a clear count of hidden nodes and provide outline/search access. Keep hierarchy navigation and source reading independent of graph limits. Lazy-render source blocks and diagrams where appropriate. Clicking a search result or reference must open the source even if its graph node is hidden.

## 5. Search and traceability

### REQ-SRCH-001 — Local full-text search
Search all decoded text in the selected project, case-insensitive literal search by default. Include comments, code and unclassified text. Display file, section, line and a safe highlighted excerpt; click to navigate. Filter by feature, document role and file path. Show result counts and paginate results (100 per page). Allow clearing filters and search using keyboard controls (Ctrl/Cmd+K when appropriate). Do not limit indexing to displayed UI nodes.

### REQ-TRC-001 — IDs and explicit references
Detect candidate IDs such as REQ-001, REQ-EA-012, FR-001, NFR-002, AC-1, US-1, SC-001, DES-01, TASK-1 and TC-001. Recognize declarations only in supported declaration patterns (documented in design.md); otherwise classify token occurrences as mentions. Detect local Markdown file/heading links. Record exact source evidence for each occurrence. Link unambiguous explicit IDs/paths and show unresolved or ambiguous references instead of guessing. Duplicate declarations across features must not be silently merged. Code and comments remain searchable but do not create active requirement declarations/links.

### REQ-TRC-002 — Traceability matrix
Rows represent detected requirement declarations (including duplicate IDs as distinct rows); columns display requirement source, design evidence, task evidence, test evidence and status. Status values distinguish linked evidence, no detected link, unresolved and ambiguous. Source links open exact locations. A checkbox or test reference by itself cannot prove implementation or test execution. Do not use inferred completion percentages. Show standalone mentions and files with no detected requirement IDs in trace diagnostics.

### REQ-TRC-003 — Task progress
Detect explicit Markdown task-list items in task documents, including nested checkboxes. Display checked/total and source locations. Separate implementation checklist progress from requirement/test verification. If no checkboxes exist, show “No checklist detected” instead of 0% progress. Unknown optional conventions must be labeled if displayed, not counted as a verified test result.

## 6. Non-functional requirements

### NFR-PRIV-001 — Privacy and local processing
The source workflow makes no external network requests and no requests containing imported data. Loading bundled static app assets from the application origin is allowed. No telemetry, remote icons/fonts, automatic image fetch, server uploads, external AI, API keys or third-party graph rendering. Do not automatically open external links. User-initiated external navigation requires an explicit user click and safe URL handling. Local save is opt-in.

### NFR-SEC-001 — Untrusted input
Treat imported text, filenames, links and diagrams as untrusted. Render plain text or safe sanitized nodes, disable raw HTML, prohibit javascript/data/file URLs, reject absolute/traversal paths, and avoid active SVG/image content. Configure CSP in production hosting where applicable. Never execute code or instructions from a spec. Enforce import limits before allocating large buffers. Use a safe generated download filename, never an executable path.

### NFR-PERF-001 — Bounded workloads
Supported baseline: up to 1,000 accepted text files, 2 MiB each and 30 MiB total. Stop at limits with specific errors. MVP performance target on a representative desktop (8 GB RAM, modern Chromium): import/index a generated 100-file, 10 MiB fixture within 10 seconds and common search within 300 ms after debounce, measured on that device. Show progress and allow cancellation during large import/indexing. Keep graph node count bounded and avoid large synchronous rendering. Record measured results instead of claiming universal timings.

### NFR-UX-001 — Responsive accessibility
Desktop-first interface with keyboard-operable controls, focus indicators, labels, contrast, meaningful empty states, movable focus on source navigation and no color-only status indicators. Support 1440px and 1024px widths, and a stacked/tabbed reader/outline layout around 390px with no required horizontal page scrolling. Canvas may pan independently. The parallel outline is the accessible alternative to freeform graph navigation.

### NFR-REL-001 — Reliability
Import and storage operations have visible pending/success/error/canceled states. No failures should silently remove content or corrupt an already-open project. Clear stale search/selection results when switching snapshots. Test reload, storage failure, invalid file, cancellation, ambiguous IDs and rendering failure.

### NFR-DEV-001 — Maintainability
TypeScript strict mode, separate parser/adapters and UI, repeatable dependency install and production build. Provide unit, integration and E2E tests with traceability to this file. Document supported formats, limits, local save and refresh behavior. Deliver a local dev and static build workflow.

## 7. Explicitly out of scope for P0

- VS Code extension, desktop installer, filesystem watcher, Git integration
- ZIP/folder-package import/export, PDF/DOCX extraction, OCR and binary image rendering
- AI chat, automatic inferred relationships and generated business/architecture diagrams
- Editing source, code generation, code/test scanning or verified requirement coverage
- Shared cloud workspace, authentication, team collaboration and backend service

See roadmap.md for optional evolution.
