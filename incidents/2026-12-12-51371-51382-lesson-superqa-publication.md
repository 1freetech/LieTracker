# 2026-12-12 — Lessons #51371, #51373, #51376, #51379, #51382

Supplemental technical QA and prevention record; no new false-claim classification and no change to historical totals.

- The first draft reused the TI YouTube player that previously encountered sign-in challenges. Replaced with the official Texas Instruments Brightcove player and verified actual playback at 390 and 1200 pixels.
- All 25 internal links returned HTTP 200; all ten hosted images decoded; five covers were 1200 × 630 WebP. Initial exact-pixel watermark test returned zero matches at the tested scales and offsets; this was not proof that the marks were absent. Multi-scale retest found one strongest canonical bottom-left match in every image (correlation 0.9677–0.9814), with no comparably strong secondary match. This is similarity evidence, not bitwise identity or definitive human inspection.
- Published five posts. Signed-out HTTP 200 for five, native iframe present, 10/10 playback clock advancement and responsive geometry checks, all body photo observations loaded, zero tables. Run 49019194232. Playback muted; English publisher listings, not independently listened to. Exact archived v15.2 FULL prompt not recovered; applied current user instructions.
- Identical final publication archive blob 2b56a0688106edb130d2fe68fc6e770bb3972d7b across BitcoinVersus.tech, TechCert, OpenCert.tech. Both curriculum ledgers advanced only the five shared track counters; formal directional cursors preserved.
- Prevention: use previously tested publisher-native video rather than known restricted YouTube; distinguish lossy image template correlation from exact pixels; check actual public-page playback rather than stored markup; preserve directional cursor if supplemental batch.

Evidence: https://github.com/1freetech/BitcoinVersus.tech/actions/runs/49018871909 ; https://github.com/1freetech/BitcoinVersus.tech/actions/runs/49018956932 ; https://github.com/1freetech/BitcoinVersus.tech/actions/runs/49019038116 ; https://github.com/1freetech/BitcoinVersus.tech/actions/runs/49019194232 .
