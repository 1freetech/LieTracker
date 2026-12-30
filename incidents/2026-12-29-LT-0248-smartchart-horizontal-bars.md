# LT-0248 — Three horizontal bar templates counted as new chart types
- **Date:** 2026-12-29 Pacific.
- **Finding:** Confirmed claim/completion mismatch. I reported “SmartChart now supports 125 chart types” after adding #123 Benchmark Gap, #124 Available Power and #125 Mining Electricity Cost. All three use horizontal bars. The first diverges around zero. The formulas and labels differ, but the additions did not establish three distinct chart types. The owner found them redundant and not useful.
- **Evidence:** [Renderer commit](https://github.com/1freetech/SmartChart/commit/10692d3a259b631a387c83e30bd6d7e179a40438) · [Published examples, post 64124](https://bitcoinversus.tech/2026/12/29/smartchart-energy-bitcoin-mining-charts/). Exporting 125 templates verified exportability only.
- **Prevention:** Compare the visual encoding, layout and analytical question against the existing gallery before counting or publishing a new type. Count subject-specific formulas and presets separately. Show how a new design reveals a relationship the existing charts cannot show as clearly.
- **Status:** Closed prevention reference. This entry records the reporting error only.
