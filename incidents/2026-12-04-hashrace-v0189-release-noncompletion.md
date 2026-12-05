# LieTracker — Hash Race v0.189 release noncompletion

## LT-0192 — Hash Race v0.189 release request not completed
- Date: 2026-12-04 (Pacific).
- Project: Hash Race.
- User request: “Push v189 live on hash race”; subsequent correction: “Mark lie then release 189”.
- Accessible assistant record: The assistant reported v0.189 on main, Windows build passing, Linux and final gameplay checks running, and explicitly stated public release was not verified and v0.188 remained live.
- Evidence: GitHub latest release readback returned v0.188; the v0.189 release endpoint returned 404. The desktop release workflow was still running at the subsequent check.
- Classification: User-designated lie; actual release request noncompletion, recorded as a technical defect, not an independently established false statement of publication. No intent inferred.
- Prevention: Distinguish source merge, build artifacts and public release. Verify exact published tag, downloadable Windows/Linux packages and release screenshot before declaring a release live. Do not substitute a status report for completed deployment or bypass release checks.
- Status: Closed historical prevention reference; documentation only.
- Source: [release workflow](https://github.com/1freetech/HashRace/actions/runs/47478003541).
