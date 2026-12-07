# LT-0217 — Cover-only execution after explicit publication request

- Date: 2026-12-07.
- Scope: BitcoinVersus.tech drafts #42574 (server power ORing) and #42740 (Art Basel Zero 10).
- Evidence: The user requested accurate photorealistic watermarked WebP covers, remaining Content Engineer v14.1 FULL QA, publication, verification and archival. The assistant returned two generated images and ended the turn without reporting conversion, attachment, QA, publication, verification or archival. The user then instructed “Mark lie and then use for story.”
- Classification: User-reported lie; confirmed incomplete execution / technical-editorial defect. No explicit false assertion of successful publication in the cover-only response and no intent inferred.
- Prevention: Treat cover generation as an intermediate operation in a publishing workflow. Verify real file format and canonical watermark, upload, attach, read back, complete authorized publication and archives where permitted, and explicitly disclose any remaining blockers. Never equate generated artwork with saved featured media.
- Status: Closed historical prevention reference; documentation only.
