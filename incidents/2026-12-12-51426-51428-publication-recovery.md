# 51426–51428 infrastructure publication recovery
2026-12-12 — Content Engineer v15.2 FULL

- Native retest run 49020174373 job 150779651197: Bitcoin 2/2, Singapore 1/2, India 0/2 playback. Large original data center files replaced with 360p transcodes.
- Transcode run 49020414693 job 150780448583: Singapore 0/2, India 2/2. Direct requests returned 403 for both transcodes, while the India video advanced at both tested viewport sizes. Singapore now uses the same tested licensed background clip as India, explicitly contextualized. No claim of distinct videos or full manual QA.
- Bitcoin public verification 49020464703 job 150780619209: signed-out HTTP 200, title present, actual native video advancement on 390px and 1280px; no horizontal overflow.
- WordPress edit-context readback confirms all three posts published, with final covers and video markup. Independent signed-out Singapore and India verification run 49020602980 was still active at archive time.
- All three publication snapshots identical upon repository readback:
  - https://github.com/1freetech/Bitcoinversus.tech/commit/54b52057287089768eaff9433fbd537233c542cf
  - https://github.com/1freetech/techcert/commit/80013249317e1fc1542f294f4b5fde1f139f1137
  - https://github.com/1freetech/opencert.tech/commit/b433a532f76b93a45b09b9989822e57fae949a5e
- Remaining limitations: full manual responsive visual and duplicate watermark inspection not certified; public QA for Singapore and India remains pending at time of write. No directional rotation cursor advanced.

Prevention: choose browser-tested lower-bandwidth sources, verify playback advancement rather than workflow success or URL response alone, distinguish public QA evidence from WordPress save results, and disclose reuse of contextual video. Historical totals unchanged.

## Final evidence

Run 49020602980 job 150781059326 completed: both public pages HTTP 200; all four playback tests passed; no horizontal overflow at 390px or 1280px. All three articles independently verified by these checks. Final archives reconciled:
- 1freetech/Bitcoinversus.tech: 4addf5de03db19d92bd6ca3f79e4a4fb5d12f496; readback identical=true
- 1freetech/techcert: bbf5b20a8e109979364f05446f665e2772dccb1f; readback identical=true
- 1freetech/opencert.tech: 11473cf571bae1028a8a4a9f3b1153cfcd337d77; readback identical=true
Full manual visual inspection, duplicate watermark scan, full-duration playback and audio listening remain uncertified.
