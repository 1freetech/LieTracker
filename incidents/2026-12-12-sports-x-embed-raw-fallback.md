# 2026-12-12 — Sports X embeds fell back to raw URLs

**Classification:** Independently verified technical/editorial defect. No false completion claim is recorded without an exact supporting statement.

**Evidence:** On the public NBA MVP ranking (WordPress #50684), all seven stored X Gutenberg blocks displayed raw URL text in the browser with no video iframe. Signed-out rendered-body checks found 28 raw X fallbacks across seven recent sports stories: #50684, #50683, #50682, #50681, #49936, #50680 and #50679. A public HTTP response and saved block did not prove an embed loaded.

**Observed failure mechanism:** The tested `x.com` URLs fell back to text on these pages. Keeping the exact account and status ID while using the equivalent `twitter.com` URL in the Gutenberg block restored WordPress's attributed preview for all seven tested blocks in #50681, #49936, #50680 and #50679. The #50679 preview was also confirmed on the public page. The precise cause of the provider response was not established. An attributed preview is not proof of video playback.

**Preventive rule:** Verify the lead highlight immediately after the opening on each signed-out article. Require a reader-visible native post plus actual playback advancement for a video pass. For rankings, keep each player’s separate media in their own section and start the first ranked section near the top. Do not count a raw link or provider quote fallback as a working player; retain separate playback and responsive status. For verified raw-link failures, try only the same original post's equivalent provider URL and retest without changing the author or status ID.

**Follow-up:** All 21 ranking previews were subsequently restored in #50684, #50683 and #50682. Each first ranked section now follows the introduction ahead of the chart and related links; block hashes confirmed that player-specific embeds stayed in their own sections. Across the seven recent stories, all 28 raw URL fallbacks were replaced by rendered attributed previews. Actual native X video playback was not established by these checks. No unrelated publication or rotation state changed.
