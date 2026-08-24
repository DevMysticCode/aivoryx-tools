# Aivoryx Tools

Free, fast, SEO-first browser tools under `aivoryx.com`. Phase 1 covers **image tools** and **PDF tools**, built to run entirely client-side so there is **zero marginal cost per use**.

## Core principles (non-negotiable)

1. **Zero-cost by default.** Every tool in this repo must run 100% client-side (browser WASM/ONNX). No file is uploaded to a server unless the feature is explicitly flagged as Phase 3 (paid-compute tier, e.g. PDF→Word).
2. **SEO-first.** Every tool ships as its own indexable page with unique content, correct metadata, and schema markup. See `SEO_STRATEGY.md`.
3. **Lite & fast.** Minimal JS shipped per page, no heavy frameworks on the critical path, Core Web Vitals targets are hard requirements, not nice-to-haves. See `ARCHITECTURE.md` → Performance Budget.
4. **No dark patterns.** No forced signups, no artificial free-tier caps, no ads blocking the tool itself.

## Where to look

| File | Purpose |
|---|---|
| `CLAUDE.md` | Instructions Claude Code reads automatically every session |
| `AGENTS.md` | Same rules, generic format for other AI coding tools |
| `ARCHITECTURE.md` | System design, data flow, folder structure, Mermaid diagrams |
| `SEO_STRATEGY.md` | URL structure, page templates, programmatic SEO rules |
| `DECISIONS.md` | Running log of why things are built the way they are |
| `ROADMAP.md` | Phase breakdown and page-by-page build list |

## Quick start

```bash
npm install
npm run dev       # local dev server
npm run build     # static production build
npm run preview   # preview the production build locally
```

## Tech stack (summary — full rationale in ARCHITECTURE.md)

- **Framework:** Astro (islands architecture — ships ~0 JS by default, interactive components only where needed)
- **Interactive islands:** Preact (small footprint) for tool widgets
- **Styling:** Tailwind (utility-only, no component library bloat)
- **Image processing:** jSquash (WASM: MozJPEG, OxiPNG, WebP, AVIF) in a Web Worker
- **Background removal:** ONNX Runtime Web + WebGPU (RMBG/IS-Net class model), int8-quantized, cached in IndexedDB
- **PDF processing:** pdf-lib.js (merge/split/rotate/compress/watermark/unlock) + pdf.js (preview/render)
- **Hosting:** static export, deployed to existing hosting (works on any static host)
