# BitcoinVersus.tech rotation #4–#30 — Super QA prevention audit

WordPress site date: 2026-12-14. Scope: 54027, 52860, 54342, 54382, 54383, 54373, 54384.

## Verified findings
- Gamma Hex draft originally failed to distinguish simultaneous reported firmware telemetry from independent wall-power measurement. Corrected before publication.
- Concurrent media edits created stale cover attribution in drafts 54382 and 54383. Re-read source, removed stale credits and redundant body photographs, retained correct cover provenance.
- Initial media-recovery run 49230679289 produced valid branded assets and independent HTTP 200/canonical/headline checks for 54342 and 54373; branch push failed due to concurrent main changes. Recovery run 49230827903 succeeded on an isolated branch; exact asset manifest read back.
- Five stories remain drafts; two previously published concurrently. Source/QA records synchronized to Bitcoinversus.tech, techcert and opencert.tech with matching blobs. No duplicate publication or cursor advancement.
- Functional retest 49231772956 was initiated; do not infer successful playback, English audio or responsive rendering from HTTP or embed markup. Missing separate body photographs on 52860 and 54342 remain open QA gates; footer reference absent in raw source of both published items.

## Prevention
Use current revision and actual attachment provenance; distinguish firmware telemetry from measured wall power; verify native playback and actual visual rendering before asserting completion; label published snapshots separately from held drafts. Follow LT-0150 and existing editorial defect prevention rules. No new confirmed claim/completion mismatch established by this audit; cumulative historical counts unchanged.

Evidence: https://github.com/1freetech/Bitcoinversus.tech/actions/runs/49230679289 ; https://github.com/1freetech/Bitcoinversus.tech/actions/runs/49230827903 ; https://github.com/1freetech/Bitcoinversus.tech/actions/runs/49231772956 .

## Completed functional retest
All seven browser jobs completed. Both public pages returned HTTP 200 and fit 390/1200 px viewports. All 14 player attempts timed out with zero elapsed time and decoded audio. The five local fixtures overflowed at 390 px; they were not actual WordPress previews. No functional QA pass or universal playback failure asserted. Final test result synchronized in all three repositories; release hold preserved.
