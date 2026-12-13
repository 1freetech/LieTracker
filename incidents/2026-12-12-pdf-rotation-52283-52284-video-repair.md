# PDF rotation slots 18–19 — verified video repair

- Published WordPress #52283 and #52284 retained their featured covers, article text outside the video blocks, and inline PDF viewers.
- Original YouTube players failed on both 390px and 1280px browser viewports, despite successful oEmbed metadata. Explicit playback test: https://github.com/1freetech/Bitcoinversus.tech/actions/runs/49049485905.
- Replacement sources: attributed Creative Commons smart-glasses demonstration for #52283 and official Apple Developer WWDC26 publisher-hosted video for #52284. Original YouTube source links retained where applicable. Native video preflight: https://github.com/1freetech/Bitcoinversus.tech/actions/runs/49049544893.
- Final live browser regression: https://github.com/1freetech/Bitcoinversus.tech/actions/runs/49049682139 (job 150875467944). Four of four article/viewport combinations passed; each video advanced approximately three seconds with decoded audio and video; mobile PDF touch scroll 1,140 px per article; desktop wheel scroll 1,100 px; both canonical URLs HTTP 200; no horizontal overflow.
- Publication archive synchronized and exact readback verified across Bitcoinversus.tech, techcert and opencert.tech; common blob 0800a7541d651988a92af324e21f495677080871.
- PDF ledger advanced from slot 18 to slot 20 Gaming, commit f9fb6035c0cb4076e72e94a9f5bbddb6d991be12. Other rotation cursors untouched.
- Limitations: initial playback rather than full-duration viewing, browser emulation not physical devices, no manual audio listening or exhaustive visual/duplicate audit.
- Prevention: distinguish source metadata and player availability from decoded media progression; perform functional tests after changing embeds, including PDF regression. Historical totals unchanged.

