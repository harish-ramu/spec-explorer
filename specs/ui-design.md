# UI/UX design

## 1. Visual identity

Working title **Spec Explorer**. A calm, professional developer workspace that also feels readable for product and QA stakeholders. Provide light and dark themes with locally bundled assets or system fonts. Suggested light theme: application background #F8FAFC, panel #FFFFFF, text #0F172A, secondary text #475569, dividers #E2E8F0 and primary accent #2563EB. Dark theme: #0F172A background, #182235 panel, #E5E7EB text, #94A3B8 secondary text, #334155 dividers, #60A5FA accent. Provide contrast-checked semantic colors and labels for Requirements, Design, Tasks, Other, Warning and Error. Use typography hierarchy with 13–14 px body and 16–20 px headings; monospace for paths, IDs and raw source. Compact spacing, 8px rhythm, minimal shadows. Avoid decorative or overflowing cards. Icons must have accessible labels.

## 2. Information architecture

Global top bar: product name, current project dropdown, snapshot status, theme toggle and Open project. Main left sidebar: Overview, Map, Documents, Traceability, Source coverage. Search opens from top bar or Ctrl/Cmd+K. A saved-project library and settings can live in the project menu instead of extra top-level destinations.

### Desktop proportions
- Global header: 56–64px.
- Navigation rail/outline: ~240–280px, collapsible.
- Main canvas or document reader: flexible.
- Right contextual inspector: ~340–420px, resizable or toggleable. Must not squeeze canvas below workable width; on narrow desktop use a drawer.
- Main scrolling regions isolated. Graph zoom and pans stay inside the canvas.

### Mobile-width fallback
At ~390px use top bar + navigation menu, a document/outline tab and full-screen detail panel. Present graph as a separately panning view with an accessible outline alternative. Drawer content must fit viewport. Long code/table lines may scroll within the block; the page should not require horizontal scrolling.

## 3. Screen contracts

### Screen A — Project picker / empty state

Purpose: understand what to open. Title “Explore your project specifications”. Primary **Open folder**, secondary **Open files**, and optionally **Try sample project** (only if the included synthetic examples are bundled and the action performs a real sample import). Show “Files are read locally in this browser. Nothing is uploaded.” Display saved projects as a compact list with name, file count, and last saved date. If the browser cannot choose a directory, explain multi-file fallback. Do not put a misleading fake upload progress UI.

Import dialog steps:
1. Choose folder/files.
2. Review candidate paths, types, selected count and bytes; name project; select/deselect and filter.
3. Index with progress and Cancel; show warnings or skipped entries before confirming a partial result. No failed files may vanish silently.
4. Open Overview on success.

### Screen B — Overview

Header: project name, snapshot time, format mix, Save locally or Saved/Unsaved indicator, Re-import.

Compact metrics: Imported documents, Feature groups, Detected requirement IDs, Task checklist progress, Source coverage. Each card navigates to matching view. Show empty/no-data states for unavailable metrics.

Feature groups in a grid or list with requirement/design/task document counts, detected IDs, available task checklist and warning indicators. Global/shared documents have their own group. Click a feature to open its map. Show recent import diagnostics, ambiguous reference count, unclassified segment count and “Open full documents”. No fake health score.

### Screen C — Interactive map (primary product view)

```
+----------------------------------------------------------------+
| Spec Explorer  [Project v]  [Search]  [Re-import] [Save locally]|
+--------------------+------------------------------+------------+
| Overview           | Project › Emergency Access   | Inspector  |
| > Map              | [Fit] [-] [+] [Reset]         | REQ-EA-012 |
| Documents          |                              | Source path|
| Traceability       |    Emergency Access           | Evidence   |
| Source coverage    |      /      |      \\          | Related    |
|                    | Requirements Design Tasks    | [View full]|
| Outline            |     |        |               | [Raw source]|
| v Emergency Access | Waiting   Access service     |            |
|   > requirements   | period                        |            |
|   > design         |                              |            |
|   > tasks          |   interactive canvas          |            |
+--------------------+------------------------------+------------+
```

Initial fit to project root and features. Tree nodes with file type icons, meaningful labels and counts. Expand/collapse affordance is separate from selecting. Click a node to open the inspector; click its Source action to open the full source reader at exact offset. Clear selected state with Escape. Breadcrumbs allow moving up. Fit, reset, zoom, pan, “expand one level”, “collapse all” and reference overlay (if implemented) act on the current projection. Hidden node count appears when capped. Keyboard accessible outline presents the same content even if the graph library cannot navigate every node with a keyboard. No graph edge that falsely suggests a runtime workflow. Use dashed edges with a legend for resolved references if toggled.

Inspector contents:
- Group node: group name, files and counts.
- File/section node: path, role, exact range, original excerpt, open-full-source action.
- Requirement occurrence: source declaration/mention, exact evidence, linked items, ambiguous/unresolved state.
- Generic/unclassified section: full text/source entry and parser note if appropriate.
- Each excerpt is clearly partial with an open-original action.

### Screen D — Documents

Left panel: feature → document → outline headings. Main header: path, role, range/line indicator, toggle Rendered / Source, Download original, Copy selected text. Rendered view has readable typography, tables with dedicated overflow, code blocks and safe inline links. Source view is monospace with selectable original text, line numbers, jump-to-line input and citation range highlight. Whole document remains accessible; virtualize large documents without preventing copy/download. A raw source range is identified as an exact location. On a rendered diagram block, “Render diagram” → local visualization or error with code fallback. Image references are represented by alt/path text in P0.

When selected from trace/search, open correct file directly and reveal source highlight; the right inspector shows related IDs and links. Unknown sections and comments visible through Source. Switching reader mode keeps the same file and section.

### Screen E — Traceability

Header and compact legend: “Detected references; implementation and tests are not verified.” Filters: feature, declaration ID, evidence state (linked/missing/ambiguous/unresolved), and role.

| Requirement | Source | Design | Tasks | Tests | Reference state |
|---|---|---|---|---|---|
| REQ-EA-012 | requirements.md:L8 | 1 mention | 2 mentions | None detected | Linked evidence |
| REQ-EA-013 | requirements.md:L15 | None detected | None detected | None detected | Missing links |

Cells show links/mention counts. Clicking opens a side drawer with each path/line and source excerpt. Separate diagnostics tab for orphan mentions, duplicate declarations and unresolved local anchors. No green “Passed” or “Implemented” status without actual evidence. Distinguish unknown reference coverage and absent tests.

### Screen F — Source coverage

Explain two independent metrics: preserved original bytes (hash verification) and indexed decoded-text coverage. Show selected files, imported, skipped, failed, ignored; total bytes; verified-by-hash count; source coverage % or empty-state text; unclassified/raw segment count. Provide file audit table with path, byte size, hash status, segment count, coverage, role and warning. Click a raw/unclassified segment to open source. Provide a “Verify originals” action that rechecks stored bytes against import hashes. Distinguish excluded files from imported content. “100% indexed” means content remains locatable, never that all requirements are correct.

### Screen G — Search

Accessible search overlay or full-page result list. Input placeholder “Search files, business rules, or IDs…”. Show filters, match count, pagination, active project name. One result per matching line with path, section, line and safely highlighted excerpt. Select by keyboard or click to reveal original source. Empty, pending, no matches and indexing errors have clear messages. Escape closes or returns to previous view.

## 4. User flows and states

- Switch project: dropdown lists current memory projects and saved projects. Save status is always project specific. Unsaved data may be lost on browser close; show this beside the status. Selecting another project cancels stale worker/search updates.
- Re-import: review added/changed/removed files and selected skips before confirmation. Changes receive new revision; old saved revision remains until Save locally. Cancel restores previous view.
- Save/remove: show local-only storage warning and clear success/failure. Confirm removal of saved snapshot. View remains usable if save fails.
- Loading: progress indicator with phase and selected file counts for indexing. Disable only conflicting controls. Cancellation is real.
- Failure: file-level message with corrective action, retained raw view where possible. Never block navigation over an unrenderable diagram.
- Accessibility: all buttons, tabs, inputs and dialogs have meaningful names, visible focus and Escape/focus-return. Labels duplicate color encodings. Source navigation scrolls and focuses reader heading without trapping the user.

## 5. Demo walkthrough

Use examples/guardian-demo with the sample Kiro-style folder tree. A user should see Authentication and Emergency Access, follow REQ-EA-012 from a requirement declaration to design and tasks, search for an HTML comment in Source, display the existing Mermaid flow, and discover an ambiguous or missing reference. Switch to examples/generic-demo and see different files completely isolated. These examples are test data only; no hard-coded OneRaksh concepts in the implementation.
