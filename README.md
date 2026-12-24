# Spec Explorer — standalone web application

Development specification, version 1.0 (proposed)

## Purpose

Develop a reusable, local-first application for understanding extensive software requirements, design and implementation documents. It reads existing project files and presents them as a navigable visual workspace, with a full source reader and cross-document references. The source files retain their original content. Projects can be switched within a single application.

This pack is a development brief and acceptance contract. It does not contain an implemented application. The sample OneRaksh-style files are fictional examples for testing the viewer. They are not business requirements for a real emergency access product.

## How to use with Codex or Claude Code

1. Extract this package into a new, empty repository (for example, `spec-explorer-web`).
2. Open the repository in your coding agent.
3. Paste the full contents of `MASTER_PROMPT.md` into the agent. The agent can read the companion files using the relative paths below.
4. Implement the MVP tasks in `specs/tasks.md`. Keep the `specs/` folder and `examples/` fixtures under version control.
5. Start the app using the commands the agent implements in the application README, then import `examples/guardian-demo` or `examples/generic-demo` using **Open folder**.

## Contents

| File | Purpose |
|---|---|
| MASTER_PROMPT.md | Ready-to-paste coding-agent prompt |
| AGENTS.md | Persistent development instructions |
| specs/requirements.md | Functional, non-functional and out-of-scope requirements |
| specs/design.md | Architecture, TypeScript contracts, parsing, storage and link algorithms |
| specs/ui-design.md | Screen layouts, user journeys, responsive and interaction design |
| specs/tasks.md | Prioritized implementation tasks with acceptance gates |
| specs/acceptance-tests.md | Test cases, traceability and demo checks |
| specs/roadmap.md | Optional post-MVP capabilities |
| examples/guardian-demo | Kiro-style specifications and tricky source cases |
| examples/generic-demo | Plain Markdown sample demonstrating format independence |

## Selected architecture

React + TypeScript + Vite, a Markdown parser, React Flow for a zoomable canvas, Mermaid for pre-existing diagrams and IndexedDB for optional local project snapshots. The browser reads user-selected folder/file inputs and performs analysis locally. No VS Code extension, login, server API, cloud database, or paid LLM is required for the MVP. There is no live filesystem watcher in this browser-only version. Reload a folder snapshot explicitly after its source files change.

Suggested dev environment: Node.js 22 or 24 LTS, npm, modern Chrome or Edge as the primary target, plus a file-picker fallback for other modern desktop browsers. Use a compatible dependency set and commit the lockfile.

## Specification precedence

requirements.md defines what is required, design.md and ui-design.md define how, and acceptance-tests.md verifies the observable behavior. tasks.md defines delivery sequence. Roadmap items are not MVP commitments. When a genuine conflict affects behavior, document it and resolve it in the spec before implementation. The source-preservation and privacy invariants must remain intact.
