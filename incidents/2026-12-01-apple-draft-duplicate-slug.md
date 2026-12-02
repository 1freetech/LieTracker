# LT-0182 — Duplicate Apple news draft created and recoverably removed
- Date: 2026-12-01 (Pacific).
- Evidence: WordPress search for Siri AI did not surface existing draft #39516 in the initial returned results. A second draft #39525 was saved with slug suffix -2. Exact slug lookup identified #39516; WordPress then confirmed #39525 was moved to Trash. Original #39516 preserved. Neither was published in this run.
- Classification: Confirmed editorial deduplication defect, corrected before publication; no claim of intentional deception.
- Prevention: Immediately before creating a post, query the exact proposed slug across draft and published statuses, refresh recent drafts sorted by ID, and stop on a slug collision. Never advance a rotation for a draft.
- Source: [original draft](https://bitcoinversus.tech/?p=39516); [incident](https://github.com/1freetech/LieTracker/blob/main/incidents/2026-12-01-apple-draft-duplicate-slug.md).
