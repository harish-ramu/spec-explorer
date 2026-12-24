# Post-MVP roadmap

These are ideas to validate only after the standalone P0 application is useful. They require separate requirements and acceptance criteria. Nothing here is a dependency of P0.

| Priority | Capability | Purpose |
|---|---|---|
| P1 | ZIP import and snapshot export | Easier client sharing and backups; enforce entry count, expanded bytes, path safety and decompression limits. |
| P1 | Local reference assets | Include local images/diagrams as explicitly imported bytes; safe MIME checking and rendering. Support SVG only with a vetted sanitization strategy. |
| P1 | Browser-supported folder handles | User-approved re-read where supported, alongside existing portable folder picker; show access and permission state. |
| P1 | Semantic version/diff | Compare saved revisions, changed requirements and their explicitly linked design/test evidence. Keep historical sources separately versioned. |
| P1 | Structured format adapters | Recognize commonly used ID styles, EARS, acceptance scenarios, OpenAPI, ADRs and task conventions with explicit coverage notes. |
| P1 | Shareable static reports | Generate user-initiated self-contained reports with clear source scope and privacy confirmation. |
| P2 | AI-assisted extraction and Q&A | Opt-in provider/local model; explicit source consent, citations, unresolved status, provenance and human review. Keep exact source and deterministic search available. |
| P2 | AI-proposed workflow/architecture graphs | Proposed interpretations from source with cited ranges, reviewable edits and clear confidence/uncertainty; never replace original diagrams. |
| P2 | Requirement impact analysis | Follow explicit dependencies or reviewed relations; label candidates. Do not claim verified impact without evidence. |
| P2 | CLI / local helper / MCP | Optional git/workspace integration and coding-agent retrieval of exact source ranges plus applicable global constraints. |
| P3 | Team review, permissions and hosting | Separate backend/security architecture only after demand validation. |

Potential product investigation: import three unrelated real specification sets, ask a new developer and product owner to complete a timed comprehension and source-retrieval task, compare to reading original Markdown, and observe whether anyone misses requirements. Validate before investing in cloud collaboration or monetization.
