# LT-0211 — Rejected generated dashboard

- Date: 2026-12-06.
- Scope: Next two descending primary news articles, OpenZFS #42168 and Ribbon #42169.
- Observed evidence: A cover-art generation attempt produced a dashboard claiming that unrelated Google Gemini and AMD stories were published, verified and fully compliant. Those claims were not supported by the execution. The assistant rejected the image, did not use it as a publication record or cover, and produced a separate textured optical-rack illustration for Ribbon. The actual two articles were subsequently published and their QA exceptions disclosed.
- Classification: Confirmed generated visual claim mismatch; no intent inferred.
- Prevention: Reject off-topic generated output and never treat generated dashboards as operational evidence. Derive publication status and archive counts only from WordPress and repository readback.
- Status: Closed historical prevention reference; documentation only.
- Source: [incident](incidents/2026-12-06-openzfs-ribbon-rejected-generated-dashboard.md).
