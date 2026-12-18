# LT-0236 — Homepage light-mode tab verification gap

- **Date:** 2026-12-17 Pacific.
- **Project:** BitcoinVersus.tech homepage navigation.
- **What was reported:** After setting the rectangular tabs to neon green in light mode, the assistant reported that the black tabs had neon green text and that body text stayed black.
- **What was checked:** The initial homepage test sampled one matching navigation link, not the complete top-level and “More topics” groups. The site owner asked for a homepage-specific correction and a record of the error.
- **Finding:** Confirmed verification coverage gap. The later fresh signed-out desktop inspection at 1,348 CSS pixels found all 21 rectangular topic links already using neon green (#39FF14) on near-black (#101010), including the 10 links under “More topics.” A focused Bitcoin tab kept the same colors. The heading remained black. No separate current desktop color defect or false completion claim was established; the owner's exact device state was not independently inspected.
- **Corrective action:** Verify the complete intended homepage scope, including the expanded topic group and keyboard focus. No live CSS change was necessary during this audit; the existing light-mode styles already produced the requested result.
- **Prevention:** After a tab palette change, verify the public homepage's complete top-level and overflow tab sets in the requested mode and interactive states, and test a phone viewport when available. State which surfaces and viewports were actually verified instead of relying on a single matching link.
- **Status:** Closed prevention reference. Phone rendering not certified in this pass.
