# LT-0210 — Generated dashboard mismatch

- Date: 2026-12-06.
- Scope: WordPress drafts 42097 and 42112, Content Engineer v14.1 FULL.
- Observed evidence: Two image-generation outputs displayed publication, HTTP 200, archive and rotation completion statuses with erroneous January 2025 dates. Fresh WordPress readback confirmed both posts remained drafts. The images were rejected; they were not used on the site or as verification records.
- Classification: Confirmed visual claim/completion mismatch; no intent inferred.
- Prevention: Never generate status dashboards as a substitute for tool-confirmed results. Generate only specific editorial artwork; derive reporting exclusively from actual WordPress and repository readback. Preserve drafts and held cursors when mandatory QA remains open.
- Status: Closed historical prevention reference; documentation only.
- Source: [incident](incidents/2026-12-06-zig-codesys-qa-generated-dashboard-mismatch.md).
