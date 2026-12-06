# LT-0209

## LT-0209 — Two-story primary rotation retry did not publish
- Date: 2026-12-06.
- Scope: Content Engineer v14.1 FULL primary rotation retry.
- Observed result: WordPress readback confirmed #41474 published and #42080 draft. The run added a YouTube block to #42080 and created #42093, Ontario grid flexibility, as a draft. The WordPress image-generation request returned the site's AI image limit error. Both drafts lacked featured images; remaining visual, multimedia and archive requirements were unverified. No new publication or cursor advance was performed.
- Classification: Technical/editorial execution shortfall; no independently established false publication claim.
- Prevention: Reuse the existing draft and verified source work; check actual cover-generation availability and reader-visible QA before release. Keep draft status and cursor hold explicit.
- Status: Closed historical prevention reference; documentation only.
- Source: [incident](incidents/2026-12-06-primary-rotation-two-story-retry-1225.md).
