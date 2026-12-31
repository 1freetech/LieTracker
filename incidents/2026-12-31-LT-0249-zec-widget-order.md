# LT-0249 — ZEC widget no longer adjacent to Bitcoin

- **Date:** 2026-12-31 Pacific.
- **Project:** BitcoinVersus.tech homepage market widgets.
- **Owner correction:** On December 30, the owner directed that Zcash be placed immediately beside Bitcoin. On December 31 at 5:59 AM Pacific, the owner repeated: “Move the ZEC widget back to right beside the bitcoin widget and mark error in lie tracker repo”.
- **Independent evidence:** The signed-out 5:20 AM desktop QA showed ticker order BTC, DOGE, LTC, BCH, XMR, ETC, ZEC, followed by network metrics. That order did not satisfy the owner's instruction. A subsequent fresh homepage load showed the independent R-PEI panel without that ticker; the underlying cause is not established.
- **Classification:** Confirmed technical/editorial layout defect; no separate false completion claim or intent established.
- **Prevention:** Preserve explicit market-widget order (BTC, ZEC, then existing remaining widgets in their relative order) across future updates. Verify actual reader-visible order on a fresh signed-out desktop and mobile render, including component presence, not only saved markup. Do not report success if a stale cache or inconsistent rendering prevents verification.
- **Correction:** Restored the actual existing ZEC DOM node immediately after BTC, preserving the other widgets and their relative order. Verified signed-out desktop homepage and article ticker each show one ZEC tile directly adjacent to BTC with working quotes. Mobile was not independently tested. [Verified site QA commit](https://github.com/1freetech/Bitcoinversus.tech/commit/53ef4497be6a3fc1959d357a0d83900fd1f81007).
- **Status:** Repaired and independently desktop-verified; closed prevention reference.
