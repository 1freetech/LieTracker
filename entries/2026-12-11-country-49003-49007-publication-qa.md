# Country stories 49003–49007 — publication QA exception record

Date: 2026-12-11. Classification: technical/editorial QA exceptions; no claim of FULL compliance or intent inferred.

- User requested five named drafts under Content Engineer v14.9 FULL. All five were published and separately checked signed-out (HTTP 200, matching canonical and H1, no missing image alt attributes).
- All 12 original hosted WebP assets matched the generated SHA-256 values; browser tests at 390px and 1440px loaded the visuals without horizontal overflow. Search inputs, one YouTube iframe and one Reddit embed were detected in each viewport.
- Actual YouTube playback failed to verify: each in-article play-button test timed out; three completed preflight jobs also showed no progress on either YouTube domain. Original-video fallback links were included. Social interactivity, functional search submission, and visual screenshot inspection remain open.
- Social platform diversity not completed: all five contextual social embeds are Reddit; no LinkedIn embeds. Four theme placeholder links per page reported; not classified as broken article links absent additional verification.
- Concurrent batch 49026–49033 had already advanced the unique-country cursor from 101 to 106. These five separate news topics are supplemental; count remains 106/195; next rank 142 Gabon. Newsletter emails were suppressed to avoid duplicate notifications.
- Publication and browser-retest archives were independently read back exactly in Bitcoinversus.tech, techcert and opencert.tech. No false pass claimed.

Evidence: https://github.com/1freetech/Bitcoinversus.tech/blob/main/editorial/archives/global-population-news/2026-12-11-country-49003-49007-published.json
Browser retest: https://github.com/1freetech/Bitcoinversus.tech/blob/main/editorial/archives/global-population-news/2026-12-11-country-49003-49007-browser-retest.json
Workflow: https://github.com/1freetech/Bitcoinversus.tech/actions/runs/48822809676
