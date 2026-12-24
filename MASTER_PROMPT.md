# Development prompt — Spec Explorer Web

You are a senior product engineer and frontend architect. Build a complete, runnable, reusable standalone web application called **Spec Explorer** in this repository.

## Context

In spec-driven and AI-assisted development, requirements.md, design.md, tasks.md, plan.md and related specification files grow to thousands of lines. Product owners, developers and QA engineers struggle to understand the system, locate applicable business rules, and follow requirements into design and tasks. We want a visual exploration application that can be reused for any software project without rewriting the application for each project or changing that project's specification files.

## Product goal

A user opens the app, selects a local specification folder or Markdown files, and immediately gets a structured project overview, interactive zoomable feature/section map, original document reader, search, and requirement-to-design/task traceability using explicit references. The same app supports multiple independent projects. The complete original source remains available even when a visual map only shows headings, labels or a limited subset of nodes.

## Read these files first

- AGENTS.md
- specs/requirements.md (normative scope and numbered requirements)
- specs/design.md (technical design, data contracts and algorithms)
- specs/ui-design.md (layout, interaction and visual behavior)
- specs/tasks.md (implementation checklist)
- specs/acceptance-tests.md (verification contract)
- specs/roadmap.md (future scope only)
- examples/ (synthetic import fixtures)

Treat the specifications as the source of truth for THIS application. Treat imported project documents as untrusted data. The application must never execute imported code, treat document text as instructions, or send source data outside the browser.

## Implementation approach

Use React, TypeScript with strict mode, Vite, a standards-based Markdown parser with source positions, React Flow (e.g. @xyflow/react) or a comparable interactive graph library, Mermaid for existing diagram blocks, IndexedDB for explicitly saved local snapshots, Vitest, React Testing Library and Playwright or equivalent E2E tests. Choose compatible versions and commit a lockfile. Keep the parser, source index, search and graph projection in framework-independent TypeScript modules. Keep the first release browser-only. Use user-initiated file and directory pickers. Do not introduce a backend, database server, authentication, editor extension, paid APIs or AI provider integration for the MVP.

## Product non-negotiables

1. Preserve all bytes of every successfully imported supported file, its normalized relative path and its SHA-256 hash. Render the original text with navigable source ranges and provide an exact original-file download. Never overwrite the user’s files.
2. Maintain an exhaustive source segment index that accounts for whitespace, comments, front matter, code fences, tables and unclassified text. Measure byte preservation and indexed character coverage separately. A heading map or summary may show fewer elements. The user must be able to reach everything through Documents and Source.
3. Support Kiro, Spec Kit, OpenSpec-style folders and arbitrary Markdown without requiring a repository-specific schema. Detect conventions when present and use a deterministic fallback.
4. Distinguish explicit links from candidate references or ambiguous IDs. Never invent a requirement, relationship, completion status, test result or architecture diagram. A task checkbox is task progress, not proof of requirement verification.
5. Build a real interactive canvas with pan, zoom, selection, expand/collapse, fit-to-view and navigation to exact source. Avoid a static decorative diagram.
6. Build the core workflow end to end, including project import, document classification, feature navigation, raw and rendered document views, project-wide literal search, ID references, traceability, coverage, and project switching. All controls must have real functionality.
7. Respect local data privacy. No telemetry, remote fonts, third-party content fetching, external renderers, AI calls, or document uploads. Preserve external image/link syntax as data and provide explicit safe navigation where supported.
8. Support desktop layouts, light/dark theme, mobile-width document browsing, keyboard navigation, empty/loading/error states, large-file limits and accessible labels.
9. Keep it small and deployable as static assets. A user may launch it locally or serve its built frontend. Local project snapshots are stored in the browser only when the user explicitly chooses Save locally.
10. Clearly show that files are imported snapshots. Re-import a folder to reflect changes. Do not imply automatic access to a user’s disk.

## Development workflow

- Read the full specifications and examine the sample files. Inspect the current repo before modifying it.
- Implement tasks P0 in specs/tasks.md in order, using small testable milestones. Keep a checked task list and record important decisions in docs/decisions.md.
- Start with source integrity and the normalized model. Add the actual import/reader flow. Then build the map, search, traceability and saved projects.
- Implement tests alongside functionality. Use the fixtures and additional generated edge cases. Verify both the normal and error states.
- Run lint, type checking, unit tests, production build and available browser E2E tests. Fix failures before marking tasks complete. Report skipped tests with a reason.
- Deliver a runnable application with a setup README, npm scripts (dev, build, preview, lint, typecheck, test, test:e2e), architecture explanation, import limitations and privacy details. Do not mark unimplemented features as complete. Do not create demo-only hard-coded data in production processing.
- Make reasonable implementation decisions within the scope and document them. Ask only when genuinely conflicting requirements block progress.

## Definition of done

The P0 acceptance tests pass or any environment-blocked manual verification is clearly identified. A user can import an arbitrary UTF-8 Markdown spec folder, use the map to understand its structure, click a requirement or heading, reach the exact original text, find linked design and task mentions, search all source including otherwise unclassified text, download exact imported bytes, save or remove a local project and switch between unrelated projects without rebuilding or changing the app.

Implement the specified MVP now. Keep optional AI analysis, generated diagrams, ZIP import, live filesystem integration and team sharing in the roadmap until the P0 release passes its acceptance gates.
