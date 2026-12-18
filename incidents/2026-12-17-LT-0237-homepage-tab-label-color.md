# LT-0237 — Homepage tab labels stayed black in light mode

- **Date:** 2026-12-17 Pacific.
- **Prior report:** LT-0236 said all 21 homepage tab labels were neon green in desktop light mode. The verification measured the link color rather than the actual nested text.
- **Confirmed defect:** On the signed-out homepage at 1,348 CSS pixels, the 11 top navigation links computed to #39FF14 but their visible WordPress label spans computed to #000000 on #101010. The 10 expanded “More topics” links were already correct.
- **Cause:** A global light-mode text rule explicitly colored spans black, which overrode the green color inherited from the enclosing link.
- **Repair:** Scoped the label spans on homepage rectangular topic tabs to inherit their link color in light mode. Reloaded the public homepage and verified the actual text in all 21 tabs computed to #39FF14 on #101010; the heading and an ordinary article-section link remained black. No phone rendering claim.
- **Prevention:** Verify the element painting the visible text, including any child label span, rather than its parent's computed color. Check both header and expanded topic groups, and report the tested viewport.
- **Status:** Confirmed and repaired; supersedes LT-0236's desktop finding without deleting its original record.
