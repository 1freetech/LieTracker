# LT-0249 — ZEC widget no longer adjacent to Bitcoin

- **Date:** 2026-12-31 Pacific.
- **Project:** BitcoinVersus.tech homepage market widgets.
- **Owner correction:** On December 30, the owner directed that Zcash be placed immediately beside Bitcoin. On December 31 at 5:59 AM Pacific, the owner repeated: “Move the ZEC widget back to right beside the bitcoin widget and mark error in lie tracker repo”.
- **Independent evidence:** The signed-out 5:20 AM desktop QA showed ticker order BTC, DOGE, LTC, BCH, XMR, ETC, ZEC, followed by network metrics. That order did not satisfy the owner's instruction. A subsequent fresh homepage load showed the independent R-PEI panel without that ticker; the underlying cause is not established.
- **Classification:** Confirmed technical/editorial layout defect; no separate false completion claim or intent established.
- **Prevention:** Preserve explicit market-widget order (BTC, ZEC, then existing remaining widgets in their relative order) across future updates. Verify actual reader-visible order on a fresh signed-out desktop and mobile render, including component presence, not only saved markup. Do not report success if a stale cache or inconsistent rendering prevents verification.
- **Status:** Closed prevention reference; any repair and its verification are documented separately in site QA.
