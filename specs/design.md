# Technical design

## 1. Architecture

Browser SPA, one build reused across all projects. Recommended stack: React, strict TypeScript, Vite, react-markdown/remark with source positions, React Flow, a deterministic hierarchical layout (start with Dagre or an equivalent small library), locally bundled Mermaid, IndexedDB via idb or Dexie, Vitest, React Testing Library, Playwright. Use a tested compatible dependency set and lockfile. CSS variables and ordinary component CSS are sufficient. Zustand or React reducers may manage state. No remote services needed.

```mermaid
flowchart TD
  Pick["User-selected files"] --> Import["Import adapter"]
  Import --> Source["Original source store"]
  Source --> Parse["Core parsers and format adapters"]
  Parse --> Index["Project-local index"]
  Index --> Reader["Reader and search"]
  Index --> Canvas["Map and traceability"]
  Source --> Save["Optional IndexedDB"]
  Save --> Source
```

The source store preserves bytes and text. Parsed objects are derived, replaceable and versioned. React selects a projection from the index and navigates back to the source store. The index can be rebuilt from the source bytes if schema or algorithms change. Input filenames and content never become executable HTML, CSS, URLs or code.

### Suggested repository structure

```text
src/
  app/                  # app shell, routes, project/view state
  core/
    source/             # UTF-8, hashing, source offsets, coverage
    parsing/            # Markdown AST, fallback, segment partition
    formats/            # Kiro, Spec Kit, OpenSpec, generic adapters
    references/         # ID extraction, local links, diagnostics
    search/             # literal search, filters, results
    graph/              # projection, stable IDs, hierarchy
    progress/           # explicit task checklist status
    types/
  browser/
    importer/           # directory and multiple file inputs
    persistence/        # IndexedDB snapshots
    download/           # typed Blob downloads
    workers/            # parsing/indexing worker boundary
  features/
    projects/
    overview/
    explorer/
    documents/
    traceability/
    coverage/
  components/
  styles/
  main.tsx
test/                   # core unit + adapter integration tests
e2e/                    # user journeys and fixtures
specs/                  # app specification
examples/               # import fixtures
docs/decisions.md
```

Core modules take plain objects and typed arrays. They must not import React, DOM, IndexedDB or network clients. Inject a hashing provider if useful for tests. Browser adapters handle the file API, Web Crypto, worker messages and persistence. Avoid unnecessary abstractions for P0.

## 2. Model and source coordinates

Use normalized relative paths with forward slashes and no leading slash. Keep case sensitivity and avoid normalization that merges distinct filenames. Assign unique UUID project IDs, and unique revision IDs for immutable snapshots. Scope every derived stable identifier to project/revision and file path, using structured keys or a collision-safe encoding. Do not concatenate ambiguous user strings without escaping.

Indicative TypeScript contract (adjust representation without changing behavior):

```ts
type SourceRange = {
  fileId: string;
  start: number;         // half-open UTF-16 offsets into decodedText
  end: number;
};
type FileRole = 'requirements'|'design'|'tasks'|'tests'|'other';
type SourceFile = {
  fileId: string;
  path: string;
  bytes: Uint8Array;
  decodedText: string;
  sha256: string;
  size: number;
  role: FileRole;
  featureKey: string;
  format: 'kiro'|'spec-kit'|'openspec'|'generic';
  lineOffsets: number[];
};
type SourceSegment = {
  segmentId: string;
  kind: 'heading'|'paragraph'|'list'|'table'|'code'|'diagram'|
        'front-matter'|'comment'|'whitespace'|'raw'|'text';
  range: SourceRange;
};
type Section = {
  sectionId: string;
  title: string;
  range: SourceRange;     // heading through just before next sibling/ancestor
  headingRange: SourceRange;
  parentId?: string;
  children: string[];
};
type IDOccurrence = {
  occurrenceId: string;
  canonicalId: string;
  displayedId: string;
  kind: 'requirement-declaration'|'other-declaration'|'mention';
  range: SourceRange;
  featureKey: string;
  role: FileRole;
};
type Relation = {
  relationId: string;
  from: SourceRange;      // reference evidence
  to?: SourceRange;
  kind: 'id-reference'|'markdown-link';
  status: 'resolved'|'ambiguous'|'unresolved';
  candidates?: SourceRange[];
};
type TaskItem = {
  range: SourceRange;
  checked: boolean;
  text: string;
};
type Snapshot = {
  projectId: string;
  revisionId: string;
  name: string;
  importedAt: string;
  files: SourceFile[];
  importIssues: ImportIssue[];
  indexVersion: number;
};
type ImportIssue = {
  path: string;
  status: 'excluded'|'skipped'|'failed'|'unsupported';
  reason: string;
};
```

Represent ID equality in the active snapshot only. A logical requirement declaration has a unique row keyed by file and offset even when a textual ID collides. Derived counts and graph nodes are projections. Do not write these into source files.

## 3. Import flow and privacy

1. User selects files via input (multiple, or directory-capable input). Browser obtains File objects only as a result of user interaction. Strip the single selected top-level directory prefix where the picker supplies one; preserve nested paths. File-only mode uses each file's name. Never pretend to know an inaccessible absolute filesystem path.
2. Validate paths. Reject absolute, leading slash, drive prefixes, NUL, traversal components (..), empty ambiguous names and path collisions. Preserve Unicode display and case. Reject duplicates, including when normalization creates a collision. Do not traverse the user filesystem beyond selected File objects.
3. Apply exclusions: exact path segments .git, node_modules, dist, build, target, coverage, .next, .venv, vendor; show counts/reasons. Supported files are limited to those in requirements.md. Allow .kiro/.specify. Discovery must not silently skip text selected by the user. Show preselection reasons, not only an opaque filter.
4. Review selected candidates; enforce byte and file limits. Report paths selected but over limit. Process in bounded batches with progress; do not allocate buffers for every file at once. Allow cancel via import generation token or AbortSignal and discard incomplete staging. Use fatal UTF-8 decoding and hash byte arrays using Web Crypto SHA-256. Validate MIME by extension and decoding, not an executable type.
5. Keep exact bytes immutable. The decoded text may contain U+FEFF BOM (use decoder ignoreBOM option or explicitly account for BOM in source). For AST parsing, if a parser strips BOM, map offsets back to decodedText. Keep CRLF, tabs, trailing spaces, combining characters and final newlines. Never use rendered Markdown as the saved/downloaded source.
6. Run classification, parsing/indexing, references and task extraction off the critical rendering path. Commit only a complete staging result, including failure diagnostics. If no file accepted, keep previous project unchanged. Partial imports must be expressly acknowledged before commit.
7. Display actual snapshot counts and warnings. In refresh, compare relative paths and hash bytes to report added/changed/removed/unchanged; show skipped/deselected paths as removed where appropriate. Retain original project ID and assign new revision ID on commit.

### Browser persistence and lifecycle

- Use IndexedDB tables for project metadata and snapshot/file records. Store byte arrays or ArrayBuffers plus path and hash; derived data may be cached keyed by indexVersion. Keep no source content in URL params, localStorage, analytics or remote services.
- On Save locally, use a single transaction to persist new metadata and files, then remove obsolete saved revision records atomically. Capture storage errors/quota; preserve memory snapshot and old saved revision on failure.
- Load saved bytes, rehash and re-index as needed. Warn on hash mismatch, unreadable records or schema failures. Do not claim integrity for corrupted data.
- Stop saving removes the persisted copy and keeps current memory state. Remove project clears in-memory state and its stored records after confirmation if applicable. Clear all saved copies only on a separate confirmed action. Explain that browser persistence is origin-specific and may be evicted.
- Re-import does not write to disk or auto-update saved revision. “Saved earlier revision” and “Unsaved changes” are distinct indicators.
- Use a project/revision generation token for all worker results, render requests, searches and saves so stale results cannot overwrite a newer selection.
- Keep UI theme preference locally without recording source content. No third-party requests during project processing.

## 4. Parsing and classification

### Format adapter rules

Adapters produce metadata and recognizable extraction hints. All formats share the same raw source and parser.

| Convention | Feature key | Role rules |
|---|---|---|
| .kiro/specs/<feature>/... | Kiro + feature folder | requirements.md, design.md, tasks.md |
| openspec/specs/<feature>/... | OpenSpec spec + feature | spec.md etc. |
| openspec/changes/<change>/... | OpenSpec change + change folder | proposal.md, design.md, tasks.md; nested spec.md as requirements |
| specs/<feature>/... | Spec Kit-style + feature | spec.md / requirements.md, plan.md / design.md, tasks.md |
| .specify/... or steering/shared files | Global/shared | constitution/steering other; classify name if applicable |
| other paths | Normalized parent directory or General at root | Infer role by exact basename, e.g. requirements/spec, design/plan/architecture, tasks, tests/test-cases; otherwise other |

Precedence: more specific OpenSpec/Kiro patterns first, then specs/, shared/global, then generic. Classify mixed projects per file. Do not hide documents if an adapter is unknown or fails. For generic root-only documents use General so the project is readable without extra configuration. UI displays folder/feature names separately from keys. Treat role as a heuristic; display detected role.

### Document hierarchy and partition

- Parse Markdown using an AST with source positions and support for GFM tables and task lists. Parse only recognized Markdown/Markdown-like text; non-Markdown file text receives a raw partition. Handle Setext and ATX headings. Do not parse headings inside fences as actual sections. Nested/list/blockquote headings may remain source content with AST-derived position rather than top-level outline nodes.
- Build heading hierarchy with a stack. Pop while previous heading depth >= current depth. Parent is the nearest shallower section, or the file node. A section starts at its heading and ends before the next same-or-higher level heading, or EOF. Content before the first heading is a visible Preamble section when nonempty. Documents without headings get an Entire document entry.
- Source segments are a flat non-overlapping partition, separate from hierarchical overlapping section ranges. Prefer top-level AST block ranges (e.g. a containing list) to avoid double-counting nested AST nodes, with sub-block annotations for children. Classify Mermaid fenced blocks separately; use the existing fence info string. Recognize metadata/comment ranges where safely detectable, without executing or interpreting them.
- Convert AST positions to original UTF-16 offsets. Validate offsets against original string length; if a parser uses different coordinates, translate before storing. Invalid or absent positions fall back to raw.
- Sort candidate ranges, reject invalid or overlapping ranges (do not silently clip semantic content), and fill every uncovered interval with whitespace, comment, front matter or raw segments. If AST failed or partition invariant fails, fall back to one raw segment for the file and report diagnostics.
- Validate: first segment starts at 0, consecutive ranges touch exactly, final segment ends at decodedText.length, and concatenation of text slices equals decodedText. Empty text yields zero segments and is marked Empty, preserved. Segment label and visible excerpt must never replace the full slice.
- Build lineStarts for LF, CRLF and lone CR without converting source. Offsets are UTF-16 code units (JS string indexes), not byte counts or Unicode code points. Use binary search to map offset to 1-based line/column. End-exclusive ranges with line terminators must highlight only intended text. Keep exact byte integrity independent of positions.

### Source navigation

Selection contract: {projectId, revisionId, fileId, start, end}. Every result, graph node, trace cell and outline item navigates via the same action. Validate against current revision. Open the correct file, switch to Source mode for exact highlights, scroll to the start and focus the reader with a visible selection. Use stable route/view state if useful; no source text in URL. A derived group has no source range and shows its child files/sections.

### Coverage and integrity computation

- At import, record hash of original bytes. Keep a byte store and generate Blob downloads from those bytes, without text encoding. To verify, hash the actual bytes used for download and compare with recorded digest. UI may verify lazily via a “Verify originals” action; before verification display Stored / Not rechecked. Tests must compare input and download byte-for-byte. No claim of verified hash if not tested.
- Source coverage = sum of valid contiguous partition lengths / sum of decodedText lengths across accepted files. Invalid partitions do not count as covered until fallback validated. Empty files do not add a denominator; if every file is empty, show “All accepted files empty” instead of division by zero.
- Display separate raw/unclassified counts and imported-vs-selected/failed counts. Map count and semantic/trace coverage are unrelated metrics. A full source partition does not prove a correct semantic structure.

## 5. Explicit references and progress

### Requirement declarations and ID mentions

Use a case-insensitive bounded token pattern with recognized prefixes REQ, FR, NFR, AC, US, SC, DES, TASK, TC, followed by hyphen-separated identifier segments and a final numeric segment, optionally dotted numbers. Preserve exact token text/range, uppercase only for comparison. Exclude tokens embedded in longer word/underscore identifiers. Examples: REQ-001, REQ-EA-012, FR-002, TASK-3.2. Ignore ambiguous prose without a recognized ID for trace linking; it remains searchable.

A declaration is a recognized ID at the beginning of a Markdown heading (after Markdown formatting) or a list bullet in a requirements-role document, followed by separator/space/end. REQ/FR/NFR are requirement declarations; other prefixes are other declarations. In design/tasks/tests-role documents, REQ/FR/NFR tokens are mentions, not declarations. Explicit DES/TASK/TC declarations may be recorded for future trace paths. Repeated same-ID declarations in a requirements file are separate declarations and flagged as collisions. Code fences, inline code, comments and raw HTML are excluded from active declarations and ID-based links; source search still covers them.

For each eligible mention:
1. Find all eligible requirement declarations of that ID within current snapshot.
2. If exactly one exists across the project, resolve it.
3. If multiple exist, resolve only via an explicit local path/anchor that uniquely identifies a declaration and agrees with the textual ID. Otherwise flag Ambiguous and expose candidates. Do not guess by semantic similarity or nearest folder.
4. If no declaration exists, mark Unresolved and expose the mention.
5. The trace matrix groups evidence by declaration and origin role. For tests outside conventional test-role docs, classify via explicitly detected TC or acceptance-test headings only if source evidence supports it; otherwise keep as Other. A source reference is not a test execution result.

Parse local Markdown links from the AST, resolve path relative to the source file directory, decode URL components safely, and match a file path inside the snapshot. Handle heading fragments using this P0 slug convention: lowercase the visible heading text, remove Unicode punctuation except ASCII hyphens and underscores, replace each whitespace character with a hyphen (preserve consecutive hyphens), then append -1, -2, etc. for repeated titles. For the demo heading “REQ-DUP-001 — Session visibility”, the slug is req-dup-001--session-visibility. Report any slug collision as ambiguous instead of choosing silently. If a fragment is unknown, ambiguous or contains unsupported anchor syntax, show unresolved with the file as a fallback link. Do not fetch external links or allow traversal outside snapshot. A valid local link may navigate to the file/heading even if it is not a requirement link.

### Checklist extraction

Use actual parsed GFM task nodes in tasks-role Markdown, including nested lists. Each checkbox is one explicit item with a source range. Record checked/unchecked from syntax. Do not count `[x]` within code fences or prose. Label counts as task checklist progress. Unrecognized optional-task conventions count only as explicit checkbox items, unless clearly distinguished and documented.

## 6. Search

Search the full decoded text for a literal case-insensitive substring by line, not rendered text or summarized sections. For P0 a bounded linear scan in a worker is acceptable. For case transformations that change length (Unicode), use a matching implementation that reports original character spans, rather than calculating offsets directly from a lowercased string of different length. Literal queries must not be treated as regex. Return one row per matching line with first match source range plus an optional count. Treat multi-line pasted queries predictably (e.g. reject with “Search a single line”); document behavior. Filter by path, role or feature, order by path/line, paginate 100 per page, show accurate total. Debounce inputs around 150ms, discard stale results and retain navigation for hidden graph nodes.

## 7. Graph model and UI state

Each node is a view of Project, Feature, File or Section. Edges initially show containment only. Selecting a node opens a detail panel with counts, labeled links, source range and relevant actions. Optionally toggle explicit reference edges for visible nodes only; provide a complete trace view regardless of graph visibility. Never manufacture semantic dependencies from coincidental headings. Show dashed/labeled reference edges distinct from solid containment.

Maintain expanded node IDs, selected source range, active project/revision, node positions, graph viewport and filter state separately. Deterministic layout, fit and keyboard controls. Use the expansion frontier and visible node cap; keep a count of hidden items and indicate how to navigate through outline/search. Use breadcrumbs from project to feature to file to section. Provide a parallel outline with keyboard-accessible expand/collapse and source navigation. On snapshot switch, restore compatible view settings or reset cleanly.

## 8. Rendering and security

Use Markdown rendering with raw HTML disabled, safe URL transformation and GFM. Prefer explicit components for code blocks, headings and tables. Render existing Mermaid fences on user request with strict security, sanitize output and prohibit clickable script callbacks, external fetch, document-level configuration overrides and remote icon/font loading. If safe rendering is unavailable for a diagram, show source and an error. Standalone .mmd uses the same renderer. No dynamic execution, iframe navigations or imported scripts. For image AST nodes, render alt text and original path as text. Do not load even local external-resource links automatically. Allow local document links to go through the snapshot resolver; external https/http links only upon clear user action, hardened with noopener/noreferrer. Reject unsafe schemes.

Render raw text using text nodes; avoid injecting user filenames or content into HTML/CSS. Use browser Blob URLs only for generated downloads, revoke them after use. Support DOM/browser CSP restrictions documented in deployment. Build static assets without runtime CDN dependencies. Restrict frame/connection policies in deployment where possible, and include a network-isolation test after app startup.

## 9. Error handling, tests and deployment

- Import failure: actionable path-specific messages, user-visible warnings, no lost current project.
- Parser/diagram failure: preserved raw source with error label. No unsupported parsing result described as verified.
- Search/graph failure: keep document browser working. Show retry.
- Storage failure: stay in memory, explain how to export original file(s) and retry save.
- Use a Web Worker for CPU-heavy parsing/search or an equivalently cancellable chunked implementation. Bound file count/size and rendering. Yield to UI, avoid stale state races. Measure against NFR-PERF-001.
- Build `dist/` with relative/static assets. Local run via npm run dev; preview production via npm run preview. Provide instructions for static HTTPS hosting or localhost. Secure contexts may be needed for hashing; do not promise that opening index.html directly works on all browsers.
- Tests are specified in acceptance-tests.md. Add fixtures for syntax variations and adverse conditions. No external service is needed to test the production workflow.
