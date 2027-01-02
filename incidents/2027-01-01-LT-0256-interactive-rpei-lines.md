## LT-0256 — Interactive R-PEI reference lines and rendering
- **Date:** 2027-01-01 Pacific.
- **Finding:** The homepage chart hid the rolling 48-month physical price by default under “Low.” During desktop testing, nested SVG elements left the plot blank even though the legend showed the enabled series. Several labels also lacked contrast in light mode. The owner's screenshot showed the original plot rendering on mobile. The change from purple to blue for ATH is a design request.
- **Correction:** Enabled Physical price as a solid red line and changed the dashed ATH to blue. Added explicit closing tags for SVG lines and circles and improved label contrast within the dark chart panel. Data and calculations stayed unchanged.
- **Prevention:** Check actual plot pixels and nonzero line widths in addition to legend state. Test all four ranges, each series toggle, and light and dark themes.
- **Evidence:** [Homepage](https://bitcoinversus.tech/) shared pattern 64117. Exact WordPress readback and desktop visual verification in both themes. Both references spanned 870 CSS pixels in the tested desktop layout across 30D, 90D, 1Y and 4Y. Each toggled independently. Expanded mobile view was not independently tested.
- **Status:** Corrected and closed as a technical defect.
