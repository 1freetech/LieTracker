# LT-0240 — Homepage watermark obscured by duplicate overlay

**Date:** 2026-12-24 Pacific
**Classification:** Confirmed technical/editorial presentation defect, independently repaired; no distinct false completion statement or intent established.

**Owner correction:** Several homepage covers had faulty watermarks; the mark sometimes disappeared in the listing while showing in the individual article.

**Observed evidence:** Signed-out desktop screenshot showed opaque black rectangles atop the embedded green marks on the Infrastructure Singularity and mining listing covers. Browser computed style established that global styles #1032 created an absolute `figure.wp-block-post-featured-image::after` element with black background, a legacy wordpress.com watermark URL, width 24% and z-index 5. The homepage #45997 also forced 16:9 object-fit:cover for 43 query-image displays, cropping 1200×630 covers.

**Correction:** Removed only the legacy global CSS overlay; retained all unrelated CSS. Replaced the aspect ratio on only 16 homepage query blocks with 40/21, scale contain. Visually reviewed 39 original cover assets and 44 actual hosted thumbnail derivatives. One missing mark on NASA #20000 repaired with exact approved #34354 asset once, preserving original cover media #19999; new #62190, 1200×630 WebP, SHA-256 0442dc0c85e045a50fb67ca51837e7fc38442edc89e248e8c8ae99297de14bf4. Public homepage and article confirm new media; all dynamic figures independently computed no after content/background image and contain fit; same desktop section screenshot shows green logos unobscured. Phone viewport not independently verified. Proof: [audit](https://github.com/1freetech/Bitcoinversus.tech/blob/main/editorial-qa/2026-12-24-homepage-watermark-overlay-fix.json).

**Prevention:** Never overlay a second watermark on already branded covers. Verify actual listing derivative and computed CSS/pseudo-element appearance separately from original pixels; preserve complete 1200×630 art in listing; fix root cause before re-uploading correctly branded images. Hourly newest-to-oldest patrol authorized.

**Status:** Closed prevention reference; repair verified on desktop. No false publication claim or deceptive intent inferred.
