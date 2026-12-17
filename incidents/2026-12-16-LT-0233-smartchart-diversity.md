# LT-0233 — SmartChart diversity failure

- Date: 2026-12-16
- Publication: [Opinion: You Should Have Kept Your Fab](https://bitcoinversus.tech/2026/12/16/opinion-you-should-have-kept-your-fab/), WordPress #56823.
- Classification: Confirmed editorial/technical defect, not a separately established false claim; no intent inferred.
- Observable symptom: All three original charts used vertical columns (media #56818, #56821, #56822). User explicitly requested chart diversity and directed recording this error.
- Root cause: Reused a chart format without selecting a visual encoding appropriate to each analytical question.
- Correction: Replaced all three with time-scaled line chart with dashed forecast (#56824), horizontal occupational comparison (#56825), and doughnut allocation chart (#56827). Each replacement is 1200 × 630; captions updated to match.
- Verification: Separate WordPress readback confirmed post status publish, all three new IDs present, all three old IDs absent, three video embeds retained. Source figures for fabrication share and workforce confirmed against SIA/BCG and SIA/Oxford Economics. Browser visual rendering and playback remain unverified.
- Preventive rule: For multi-chart stories, review available SmartChart templates before rendering; select by analytical purpose (time series, comparison, distribution, composition, relationship). Avoid repeating a chart format without a documented analytical reason. Verify chart format, source, captions, hosted asset and legibility before claiming full QA.
- Recurrence: This incident recorded once; historical recurrence count not established.
- Status: Closed prevention reference; article chart replacements verified by WordPress readback, functional visual QA outstanding.
