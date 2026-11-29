# Eritrea SmartChart display correction

## LT-0137 — Eritrea SmartChart reportedly absent from live story after completion claim
- Date: 2026-11-29.
- Post: 37293, https://bitcoinversus.tech/2026/11/29/eritrea-bitcoin-internet-access-20-percent-esaamlg-november-2026/.
- Assistant claim: “SmartChart added to the Eritrea story”; “Chart present in rendered WordPress content.”
- User correction: “It’s here but in story mark lie and try again”.
- Evidence: The prior assistant displayed the waffle chart in chat; WordPress readback contained an external GitHub SVG image tag, but reader-visible image display was not verified. The user reports the chart missing in the story.
- Classification: documented verification defect and user-reported completion mismatch.
- Prevention: use a WordPress-hosted PNG attachment for SmartChart publication, verify attachment MIME/dimensions and saved article image reference, then independently check live image rendering before claiming reader-visible completion. Chat preview and saved HTML are not proof of public visibility.
- Status: closed prevention reference.
