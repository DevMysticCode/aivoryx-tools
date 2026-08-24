# Decisions Log

One entry per non-trivial technical or product decision. Keep entries short: what was decided, why, what the alternative was. This exists so nobody — human or AI — has to reverse-engineer "why is it built this way" six months from now.

---

### 1. Subdirectory URL structure, not new subdomains

**Decision:** New tools live at `aivoryx.com/image-tools/*` and `aivoryx.com/pdf-tools/*`, not `image.aivoryx.com` / `pdftools.aivoryx.com`.

**Why:** Google treats subdomains as semi-independent for authority purposes — link equity doesn't automatically transfer. For a domain still building authority, consolidating under the root gets every backlink working for every page. Google has stated ranking impact is neutral either way, so this isn't about direct ranking penalty — it's about authority consolidation speed.

**Alternative considered:** Match the existing pattern (`jsonbeautifier.aivoryx.com` etc.) with new subdomains. Rejected for new tools going forward, but existing subdomain tools are not being migrated — not worth the disruption.

---

### 2. 100% client-side processing for Phase 1/2

**Decision:** Image compression, background removal, and all core PDF operations (merge/split/rotate/compress/watermark/unlock) run entirely in-browser via WASM/ONNX. No server involved.

**Why:** Zero marginal cost regardless of traffic volume — directly required by the project's cost constraint. Also a genuine UX/privacy advantage over competitors (remove.bg, iLovePDF) who upload every file to a server.

**Alternative considered:** Server-side processing with a generous free tier. Rejected — reintroduces the cost-scaling problem this whole approach exists to avoid.

---

### 3. Astro over Next.js/React SPA

**Decision:** Build on Astro with Preact islands for interactive tool widgets.

**Why:** The site is mostly static, SEO-critical pages (dozens of programmatic variants) with interactivity isolated to individual tool widgets. Astro ships ~0 JS by default and hydrates only what's interactive, which directly serves the performance budget in `ARCHITECTURE.md`. A full SPA framework would ship a JS bundle tax on every page regardless of whether that page needs it.

**Alternative considered:** Next.js (static export). Viable, but heavier JS baseline per page for no functional gain here.

---

### 4. Background removal via client-side ONNX model, not remove.bg-style API

**Decision:** Use an open matting model (RMBG/IS-Net class) exported to ONNX, run via ONNX Runtime Web with WebGPU backend, quantized and cached in IndexedDB.

**Why:** Keeps the feature at zero marginal cost and enables unlimited free full-resolution exports — a direct differentiator against remove.bg's credit-based, resolution-limited free tier.

**Trade-off accepted:** Slightly lower edge-detail accuracy (hair/fur) than remove.bg's server-grade model. Mitigated with a manual erase/restore refinement tool in the UI.

---

### 5. PDF ↔ Word conversion and OCR deferred to Phase 3

**Decision:** Not building these now. Everything else ships first.

**Why:** These are the only features that structurally require a server (LibreOffice headless or equivalent). Deferring keeps Phase 1/2 launch at true zero cost. Revisit once there's traffic data to justify the (small, scale-to-zero) compute spend.

---

<!-- Add new entries above this line, most recent last. -->
