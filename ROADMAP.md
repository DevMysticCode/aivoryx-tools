# Roadmap

Build order. Each phase should be fully shippable before moving to the next — resist scope creep across phases.

## Phase 0 — Foundation (before any tool)

- [ ] Astro project scaffold, Tailwind, base layout with meta/schema helper
- [ ] Shared components: dropzone, before/after slider, progress indicator, download button
- [ ] Web Worker infrastructure (generic message-passing wrapper, reusable across tools)
- [ ] Sitemap auto-generation wired into build
- [ ] Analytics (privacy-respecting, no third-party tracking scripts that hurt the performance budget)
- [ ] Deploy pipeline to existing hosting, confirm static export works end-to-end

## Phase 1 — Image tools

**Core tools:**
- [ ] `/image-tools/compress-image` (jSquash: MozJPEG + OxiPNG + WebP + AVIF, batch support, live before/after)
- [ ] `/image-tools/remove-background` (ONNX Runtime Web + WebGPU, erase/restore refinement)
- [ ] `/image-tools/resize-image`
- [ ] `/image-tools/heic-to-jpg`
- [ ] `/image-tools/png-to-webp` (and inverse: `/webp-to-png`)

**Programmatic SEO variants (built on top of `compress-image` — no new logic):**
- [ ] `/image-tools/compress-image-to-100kb`
- [ ] `/image-tools/compress-image-to-50kb`
- [ ] `/image-tools/compress-image-to-20kb`
- [ ] `/image-tools/compress-image-to-200kb`

## Phase 2 — PDF tools (client-side only)

**Core tools (pdf-lib.js):**
- [ ] `/pdf-tools/merge-pdf`
- [ ] `/pdf-tools/split-pdf`
- [ ] `/pdf-tools/compress-pdf`
- [ ] `/pdf-tools/watermark-pdf`
- [ ] `/pdf-tools/unlock-pdf`
- [ ] `/pdf-tools/jpg-to-pdf`
- [ ] `/pdf-tools/rotate-pdf`

**Programmatic SEO variants:**
- [ ] `/pdf-tools/compress-pdf-to-100kb`
- [ ] `/pdf-tools/compress-pdf-to-1mb`
- [ ] `/pdf-tools/compress-pdf-for-email`

## Phase 3 — Deferred (requires server compute, revisit after traffic data)

- [ ] `/pdf-tools/pdf-to-word`
- [ ] `/pdf-tools/word-to-pdf`
- [ ] OCR (searchable PDF from scanned document)

Do not start Phase 3 scaffolding until Phase 1/2 are live and the cost model is validated with real usage.

## Cross-cutting, ongoing (not phase-gated)

- [ ] Cross-linking between all tools + existing subdomain tools (footer nav)
- [ ] FAQ blocks and unique copy for every page (see `SEO_STRATEGY.md` checklist)
- [ ] Lighthouse check on every PR before merge
- [ ] `ARCHITECTURE.md` diagrams kept current as structure evolves
