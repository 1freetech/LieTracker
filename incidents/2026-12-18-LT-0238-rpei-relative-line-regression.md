# LT-0238 — Rolling PEI relative-price line removed during chart migration

- **Date:** 2026-12-18 Pacific.
- **Project:** BitcoinVersus.tech daily Rolling Power Efficiency Index (R-PEI) SmartChart.
- **User instruction:** “Disregard the legacy low price. We’re only focused on the rolling 48 months at this point so maybe a cool word to say moving PEI or rolling PEI.”
- **Observed output:** The revised chart (R-PEI_2026-12-18.webp) removed the fixed-cohort red baseline as requested but also eliminated the green relative-price progression line; it showed only the current green relative-price dot. The response called out historical estimates not yet calculated but did not obtain agreement to remove a requested visual series. The daily chart prompt was also changed to permit a single green point when historical comparable rolling estimates were unavailable.
- **User correction:** “What happened to the relative line mark lie”.
- **Classification:** Confirmed chart design/regression defect; user-designated lie; no separate false calculation or intentional deception established.
- **Prevention:** Maintain the green relative-price progression line as an explicit acceptance criterion when changing the physical-price anchor or naming convention. Calculate each historical point using its own independently verified rolling 48-month minimum and comparable beginning/end technical inputs. Do not reuse fixed-cohort values, imply a constant model value, or invent data. If an adequate series is unavailable, clearly label the chart incomplete, disclose which points are missing and obtain agreement before replacing the line with an endpoint-only marker. Compare before/after rendered charts for preserved requested visual series.
- **Status:** Closed historical prevention reference. Documentation only; no chart repair or further automation change claimed in this incident.
