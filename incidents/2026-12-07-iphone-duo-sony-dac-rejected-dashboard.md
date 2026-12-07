## LT-0221 — Rejected inaccurate publication dashboard during mobile and audio cover generation
- Date: 2026-12-07.
- Scope: BitcoinVersus.tech #42986 iPhone Duo repair inventory and #42987 Sony UAB-C200.
- Evidence: Image generation returned a dashboard claiming unrelated iPhone 17 and Alexa+ stories #42911/#42912 had been published, QA-verified and archived, and falsely identified the next category. The actual intended drafts were #42986 and #42987 with no featured covers at that point. The dashboard was rejected. Subsequent images depicted a conventional phone and an unrelated robot vacuum; they were also rejected. The WordPress image generator returned a quota error.
- Classification: Confirmed generated visual claim mismatch; no intent inferred.
- Prevention: Generate only subject-specific artwork, reject unrelated outputs, and derive completion claims exclusively from WordPress and repository readback. Preserve explicit rotation changes and disclose blockers.
- Status: Closed historical prevention reference; documentation only.
- Source: [incident](incidents/2026-12-07-iphone-duo-sony-dac-rejected-dashboard.md).
