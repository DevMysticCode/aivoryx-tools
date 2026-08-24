# SEO Strategy

## URL structure

Subdirectories under the root domain: `aivoryx.com/image-tools/...` and `aivoryx.com/pdf-tools/...`. Rationale in `DECISIONS.md` #1 — Google treats subdomains as semi-independent for authority purposes; consolidating under the root domain lets every backlink and every bit of trust benefit every page, which matters most while the domain is still building authority.

Every URL is lowercase, hyphenated, and matches the literal search phrase where possible:

- `/image-tools/compress-image`
- `/image-tools/compress-image-to-100kb`
- `/image-tools/compress-image-to-50kb`
- `/image-tools/compress-image-to-20kb`
- `/image-tools/heic-to-jpg`
- `/image-tools/png-to-webp`
- `/image-tools/remove-background`
- `/image-tools/resize-image`
- `/pdf-tools/merge-pdf`
- `/pdf-tools/split-pdf`
- `/pdf-tools/compress-pdf`
- `/pdf-tools/compress-pdf-to-100kb`
- `/pdf-tools/compress-pdf-for-email`
- `/pdf-tools/watermark-pdf`
- `/pdf-tools/unlock-pdf`
- `/pdf-tools/jpg-to-pdf`

## Why exact-size pages work

Searches like "compress image to 100kb" or "compress pdf to 200kb" are high-intent, recurring, and tied to specific real-world constraints (government form portals, exam registration sites, job applications, email attachment limits). Competition for these exact phrases is lower than for generic "compress image," and the intent is unambiguous — a strong combination for a new site building authority.

## Programmatic page rules (non-negotiable — prevents doorway-page penalties)

Every SEO-variant page must have all of the following, not just a pre-set slider:

1. **Genuine functional difference** — the page actually configures the tool differently (e.g. target size pre-set to 100KB), not just a relabeled duplicate.
2. **Unique intro copy**, minimum ~150–250 words, written for that specific use case (e.g. the 100KB page mentions government form/exam portal use cases; the 20KB page mentions passport/ID photo use cases). Never spin the same paragraph with find-and-replace across pages — write each one for its actual audience.
3. **Unique meta title + meta description** per page, not a template with only the number swapped.
4. **`SoftwareApplication` schema.org markup**, `price: 0`, `applicationCategory` set correctly.
5. **A short FAQ block** targeting "People Also Ask"-style queries relevant to that specific page.
6. **Internal links**: every variant page links back to the main tool page and to 2–3 sibling variants ("Need a different size? Compress to 50KB / 20KB"). This keeps crawl depth shallow and distributes link equity.
7. **Canonical tag** pointing to itself (these are NOT duplicates of the main tool page — they're genuinely different pages per rule #1 — so no canonicalizing to the parent).
8. **Sitemap entry**, generated automatically at build time — never manually maintained.

## Page template checklist (use for every new page, SEO variant or core tool)

- [ ] Unique H1 matching primary search phrase
- [ ] Unique meta title (≤60 chars) and meta description (≤155 chars)
- [ ] Intro copy written for the specific use case, 150+ words
- [ ] `SoftwareApplication` schema present and valid (test in Rich Results Test)
- [ ] FAQ block with 3–5 relevant questions
- [ ] Internal links to parent tool + sibling variants
- [ ] Canonical tag set correctly
- [ ] Open Graph + Twitter card tags for social shares
- [ ] Alt text on any illustrative images
- [ ] Lighthouse: LCP < 1.5s, CLS ~0, INP < 200ms verified before merge
- [ ] Added to sitemap (should be automatic — verify it fired)

## Cross-linking with existing subdomain tools

Add a small "More tools" footer/nav block linking between `aivoryx.com`, the new subdirectory tools, and the existing subdomain tools (`jsonbeautifier.aivoryx.com`, etc.). This signals to Google that everything is part of the same site regardless of subdomain/subdirectory split, and it's genuinely useful for users.

## Starter keyword list to build pages against (expand via Ahrefs/GSC over time)

**Image:** compress image, compress jpg, compress png, image compressor, reduce image size, compress image to 100kb/50kb/20kb, heic to jpg, png to webp, jpg to webp, remove background, resize image, favicon generator, image to base64.

**PDF:** compress pdf, merge pdf, split pdf, pdf to jpg, jpg to pdf, unlock pdf, watermark pdf, rotate pdf, compress pdf to 100kb/1mb, compress pdf for email, pdf page organizer.

Treat this as a starting list, not final — validate actual volume/difficulty before committing build time to low-value variants.
