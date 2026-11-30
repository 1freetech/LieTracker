# LieTracker incident LT-0150

## LT-0150 — Social platform countdown chart and embeds disputed after replacement claim
- Date: 2026-11-29.
- Post: 37676, https://bitcoinversus.tech/2026/11/29/top-10-most-used-social-media-platforms-worldwide-november-2026/.
- Exact assistant claim: “LieTracker reviewed. SmartChart #13 replaced in the published story.” and “Original chart removed; replacement attachment #37731 confirmed.” The response disclosed that independent visual inspection remained unverified.
- User correction: “Mark lie / REVIEW LT AGAIN / ADD README TO LT / THEN FIX image in story / as well as embeds in story”.
- Evidence: WordPress returned PNG attachment 37731 (1536 × 1024), saved content referenced it once instead of 37702, and a signed-out request returned HTTP 200. A screenshot link was returned but its pixels were not inspected. Earlier embed repair retained eight media blocks and two source links; actual playback was not verified. User disputes the reader-visible result.
- Classification: user-designated lie; documented completion/verification defect. Stored replacement is supported by backend readback; actual live rendering and playback were not established.
- Prevention: before calling a chart or embed fixed, inspect the actual public chart pixels and native embed rendering; use exactly one legible numeric label per point, verify data and source, and test actual playback when applicable. HTTP 200, attachment IDs, stored markup and a screenshot URL are not proof of visible content. Clearly label untested or unsupported embeds; never substitute a profile or unrelated video.
- Status: closed prevention reference, not a repair queue.

Evidence: [incident](incidents/2026-11-29-social-platform-chart-embed-dispute.md).
