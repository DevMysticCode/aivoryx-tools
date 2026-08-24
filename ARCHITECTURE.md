# Architecture

This is the source of truth for how the system fits together. Update the diagrams whenever the structure changes — a stale diagram is worse than no diagram, because it actively misleads.

## 1. Site structure

Subdirectories, not subdomains, for the new tools (see `DECISIONS.md` #1) — consolidates SEO authority under the root domain. Each leaf under `/image-tools/` and `/pdf-tools/` is its own indexable, statically-generated page.

```mermaid
graph TD
    A["aivoryx.com"] --> B["/image-tools/"]
    A --> C["/pdf-tools/"]
    A --> D["Existing subdomain tools\n(jsonbeautifier.aivoryx.com, etc.)"]

    B --> B1["/compress-image"]
    B --> B2["/compress-image-to-100kb"]
    B --> B3["/compress-image-to-50kb"]
    B --> B4["/heic-to-jpg"]
    B --> B5["/png-to-webp"]
    B --> B6["/remove-background"]
    B --> B7["/resize-image"]
    B --> B8["...more programmatic pages"]

    C --> C1["/merge-pdf"]
    C --> C2["/split-pdf"]
    C --> C3["/compress-pdf"]
    C --> C4["/compress-pdf-to-100kb"]
    C --> C5["/watermark-pdf"]
    C --> C6["/unlock-pdf"]
    C --> C7["/jpg-to-pdf"]
    C --> C8["/pdf-to-word — Phase 3, server-backed"]
```

## 2. Processing flow — Phase 1/2 (client-side, zero cost)

This is the flow for every tool in scope right now. No network round trip for the file itself; the file never leaves the browser.

```mermaid
sequenceDiagram
    participant U as User (Browser main thread)
    participant W as Web Worker
    participant C as WASM Codec / ONNX Model

    U->>U: File dropped, held in memory (never uploaded)
    U->>W: postMessage(file buffer)
    W->>C: decode / encode / run inference
    C-->>W: processed buffer
    W-->>U: postMessage(result)
    U->>U: Render before/after preview, enable download

    Note over U,C: Zero network requests during processing.<br/>Zero marginal server cost regardless of volume.
```

## 3. Processing flow — Phase 3 (deferred: PDF ↔ Word, OCR)

Out of scope until explicitly greenlit. Documented here so the eventual integration point is clear and doesn't get bolted on ad hoc.

```mermaid
sequenceDiagram
    participant U as User Browser
    participant S as Serverless container (scale-to-zero)

    U->>S: Upload file (only for conversion features)
    S->>S: Convert (e.g. LibreOffice headless)
    S-->>U: Return converted file
    S->>S: Delete source + output immediately

    Note over U,S: Only PDF↔Word/OCR ever touch a server.<br/>Everything else stays on the client-side path above.
```

## 4. Folder structure

```
aivoryx-tools/
├── src/
│   ├── layouts/              # shared page shell, meta tag injection, schema.org helper
│   ├── components/           # shared UI primitives (button, dropzone, slider, before/after view)
│   ├── tools/
│   │   ├── image-compressor/
│   │   │   ├── logic.ts      # pure compression logic — testable outside the browser
│   │   │   ├── worker.ts     # Web Worker entry point
│   │   │   ├── Widget.tsx    # Preact island — the interactive UI
│   │   │   └── pages/        # one Astro page per SEO variant, imports Widget + logic
│   │   │       ├── index.astro              # /compress-image
│   │   │       ├── to-100kb.astro           # /compress-image-to-100kb
│   │   │       └── to-50kb.astro            # /compress-image-to-50kb
│   │   ├── background-remover/
│   │   │   ├── logic.ts
│   │   │   ├── worker.ts
│   │   │   ├── model/         # ONNX model loading + caching (IndexedDB)
│   │   │   └── Widget.tsx
│   │   └── pdf-merge/  ... (same pattern for every PDF tool)
│   └── content/               # per-page copy (intro text, FAQ blocks) kept separate from logic
├── public/
├── ARCHITECTURE.md
├── CLAUDE.md
├── AGENTS.md
├── SEO_STRATEGY.md
├── DECISIONS.md
└── ROADMAP.md
```

**Key rule:** a "programmatic SEO variant" page (e.g. `to-100kb.astro`) never contains its own processing logic — it imports the shared `logic.ts`/`Widget.tsx` and pre-configures a prop (e.g. `targetSizeKb={100}`). This keeps every variant page cheap to add and impossible to drift out of sync with the core tool.

## 5. Performance budget (hard targets, not aspirational)

| Metric | Target | Why |
|---|---|---|
| JS shipped per page (initial) | < 50KB gzipped, excluding lazy-loaded WASM/ONNX | Astro islands ship ~0 JS by default; only the active tool's island loads |
| WASM/ONNX payload | Lazy-loaded only after file drop, not on page load | Keeps first paint fast even though codecs/models are large |
| LCP | < 1.5s | Core Web Vitals ranking factor |
| INP | < 200ms | Core Web Vitals ranking factor |
| CLS | ~0 | Reserve space for dropzone/preview before content loads |
| Fonts | Self-hosted, subsetted, no render-blocking | Avoid third-party font request waterfall |
| Third-party scripts | None on tool pages (no ad tech, no heavy analytics) | Every KB is a tax on the metric you're competing on |

## 6. Why Astro over Next.js/React SPA

Most of the site is static, SEO-critical content (dozens of programmatic pages) plus a handful of interactive widgets. Astro's island architecture ships zero JS for the static parts and hydrates only the tool widget itself — this is a better fit than a full SPA framework where every page pays a JS bundle tax it doesn't need. Full rationale and alternatives considered logged in `DECISIONS.md` #3.
