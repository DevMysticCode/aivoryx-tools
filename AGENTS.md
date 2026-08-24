# AGENTS.md

Generic agent-instruction file for tools that read `AGENTS.md` instead of `CLAUDE.md` (Cursor, GitHub Copilot, Codex CLI, etc). Content mirrors `CLAUDE.md` — if you're an AI agent and both files exist, treat them as equivalent; don't apply conflicting rules.

## Project

Free client-side image and PDF tools served as static pages under `aivoryx.com/image-tools/*` and `aivoryx.com/pdf-tools/*`.

## Absolute constraints

1. All image/PDF processing runs **in the browser** (WASM or ONNX via WebGPU/WASM backend). No file upload to any server for Phase 1/2 tools.
2. No paid or metered third-party API calls anywhere in Phase 1/2 scope.
3. No new page ships without: unique intro copy, meta title/description, `SoftwareApplication` schema, sitemap entry.
4. No account walls, no artificial usage caps, no ads inside the tool UI.
5. All heavy computation (codec encode/decode, ML inference) runs in a Web Worker.

## Workflow expectations

- Propose a plan (files touched, data flow, bundle-size impact) before implementing anything that isn't a trivial fix.
- Keep changes scoped to one tool/page per task.
- Update `ARCHITECTURE.md` diagrams when the structure changes — they must stay accurate.
- Log non-trivial technical decisions in `DECISIONS.md`, including the reasoning, not just the outcome.

## Reference docs

`ARCHITECTURE.md` (system design + diagrams) · `SEO_STRATEGY.md` (page/content rules) · `ROADMAP.md` (build order) · `DECISIONS.md` (rationale log)
