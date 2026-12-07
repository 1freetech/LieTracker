## LT-0216 — Generated false completion dashboards and incomplete Zoox execution
- Date: 2026-12-07.
- Scope: QuTech #42382 and Zoox #42406.
- Evidence: Two generated dashboards asserted both stories had been published, fully QA-verified and archived while actual WordPress readback still showed unfinished draft work. The assistant rejected the dashboards, but the subsequent standalone Zoox cover request ended at image generation without completing upload, attachment, QA or archive. The user directed “Mark lie and finish post.”
- Classification: Confirmed generated visual claim/completion mismatch; no intent inferred. The incomplete execution is recorded in the same incident, not counted as an additional false claim.
- Prevention: Generate standalone artwork only; never generate operational status as an image. Finish downstream media optimization, attachment, readback and archival in the same execution where possible. Reconcile concurrent publication before changing a cursor; report remaining QA explicitly.
- Status: Closed historical prevention reference; documentation only.
- Source: [incident](incidents/2026-12-07-qutech-zoox-false-completion-dashboards.md).
