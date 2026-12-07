# LT-0212 — Rejected dashboard and concurrent duplicates

- Date: 2026-12-06.
- Scope: Descending primary news #8/#7, LG GS Neotek #42191 and AMD Liqid #42192.
- Observed evidence: A GPU cover generation attempt produced an unrelated report asserting publication of Equinix and NVIDIA stories, incorrect IDs, and an incorrect next category. It was rejected and never used as publication or cover evidence. A separately generated original conceptual GPU illustration was attached instead. Separately, WordPress readback showed two published OpenZFS articles #42165 and #42168 covering the same release, and a concurrent LG draft #42189 overlapping #42191. The duplicate draft was preserved rather than deleted; the current run published only #42191 and #42192. No causal attribution for another run is inferred.
- Classification: Confirmed generated visual claim mismatch; duplicate-content process defect observed. No intent inferred.
- Prevention: Use actual readback for all operational reports; rerun deduplication immediately before release, coordinate parallel executions, and preserve competing draft IDs. Never treat a generated dashboard as verification.
- Status: Closed historical prevention reference; documentation only.
- Source: [incident](incidents/2026-12-06-lg-amd-rejected-dashboard-and-concurrent-duplicates.md).
