# CLAUDE.md

This file is auto-loaded by Claude Code at the start of every session. Keep it short — bloated instruction files cause selective ignoring. Deep detail lives in the linked docs, not here.

## What this project is

Free browser-based image and PDF tools at `aivoryx.com/image-tools/*` and `aivoryx.com/pdf-tools/*`. Every tool must run client-side. Read `ARCHITECTURE.md` before touching processing logic and `SEO_STRATEGY.md` before creating or editing any page.

## Hard rules — do not violate without explicit user confirmation

- **No server calls for processing.** Image compression, background removal, and all listed PDF operations (merge/split/rotate/compress/watermark/unlock) must run in-browser. If a task seems to need a server call, stop and ask — don't silently add one.
- **No paid APIs, no per-request billing of any kind**, for anything in Phase 1/2 scope. PDF→Word/OCR are Phase 3 and out of scope until the user says otherwise.
- **Every new tool page needs**: unique H1/meta description/intro copy (not templated boilerplate), `SoftwareApplication` schema, and an entry in the sitemap. See `SEO_STRATEGY.md` checklist.
- **No forced accounts/email gates** for using a tool.
- **Heavy work (WASM decode/encode, ONNX inference) always runs in a Web Worker**, never on the main thread.

## Commands

```bash
npm run dev       # dev server
npm run build     # static build — run before every PR
npm run lint       # lint
npm run test       # unit tests (processing logic, not UI)
```

## Before implementing anything structural

State the plan first: which files you'll touch, what the data flow looks like, whether it changes bundle size on the shared/critical path. Wait for confirmation on anything that touches shared components, the build config, or adds a dependency. Small, scoped, single-purpose changes only — one tool or one page per task where possible.

## Repo conventions

- One directory per tool under `src/tools/<tool-name>/` — processing logic, UI island, and page template live together.
- Programmatic SEO variants (e.g. `compress-image-to-100kb`) are **pages that configure an existing tool**, not new processing logic. Never duplicate processing code for a variant page.
- Every dependency addition must be justified in `DECISIONS.md` with its cost to bundle size.
- After any structural change, update `ARCHITECTURE.md` (the diagrams are the source of truth for how pieces connect — if the diagram is wrong, the docs are wrong).

## Style

- TypeScript strict mode everywhere.
- No CSS-in-JS; Tailwind utility classes only, no new UI/component libraries without discussion.
- Prefer small, pure functions for processing logic so they're testable outside the browser (Node test runner with WASM shims where possible).

## Full detail lives here

- `ARCHITECTURE.md` — system design, data flow, performance budget
- `SEO_STRATEGY.md` — URL structure, page template, metadata rules
- `DECISIONS.md` — why things are built this way
- `ROADMAP.md` — what to build, in what order
