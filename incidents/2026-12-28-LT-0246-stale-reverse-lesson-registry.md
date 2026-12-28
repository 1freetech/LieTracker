# LT-0246 — Stale reverse lesson registry listed previously published codes

**Date:** 2026-12-28 Pacific  
**Classification:** Confirmed curriculum registry mismatch, detected in preflight. No duplicate publication or separate false completion claim established.

## Evidence and effect

The reverse rotation registries pointed to OSFTC.032 as the next firmware-technician lesson. The exact code was already publicly published on December 19 as WordPress #60593; the previously verified identical three-repository source archive blob is `7434a866375bcb712b877afbcfe826453efbb77a`. The subsequent fiber-optics-engineer position OSFOEC.028 was also already publicly published on December 19 as #60594, with identical prior archive blob `9a0098ee8a167efab2a886cdf1e747df95979412`. Both were confirmed in the December 28 reverse reconciliation and recorded in the exact [published QA report](https://github.com/1freetech/Bitcoinversus.tech/blob/main/editorial/published/2026-12-28-reverse-osftc-033-63537.json) (blob `0eec42716f1812bd8b805ac651da79d57d0cd373`). The inconsistency would have risked repeat lessons if the stale counters had been accepted. The evidence does not establish why the earlier counters were stale or any deceptive intent.

## Corrected and independently verified

- Published only the next eligible new firmware-technician lesson, [OSFTC.033](https://bitcoinversus.tech/2026/12/28/osftc-033-firmware-log-sequence-numbers-missing-duplicate-late-records/) #63537. Identical source archive blob in all three repositories: `d0c07fbcac5c8abcd53990331e95ac43a006f6a2`.
- TechCert and OpenCert reverse registries now identify OSFOEC.029; firmware technician next .034. Forward remains OSJavaScript.021. No primary news cursor was changed.
- Fresh main readback: [TechCert rotation](https://github.com/1freetech/techcert/blob/main/lesson-rotation.json) commit `9c078b0a619b84b4a572bf35aa5fbfabf66a5f6e`, blob `43bce22a2696430229066ec052cae8dd3b2b40eb`; [OpenCert rotation](https://github.com/1freetech/opencert.tech/blob/main/lesson-rotation.json) commit `571738e960f7ed5369a92ed0b17cfec99ee1dff1`, blob `3632a6c3ee24a64d3b99827bbc557d8b6f386410`.

## Prevention

Before drafting or incrementing a lesson counter, search exact course code, normalized title, WordPress public posts and drafts, and existing canonical archives/curriculum in BitcoinVersus.tech, TechCert and OpenCert. Reconcile both directional registries against the last independently verified publication and exact archived source. If the indicated code is already published, document the stable post ID and archive evidence and continue only to the next genuinely distinct eligible code within the same track; do not republish or reset. Independently read back both registries after successful public/archive verification and preserve the unrelated direction and news cursors. Do not infer root cause from a stale counter alone.

**Status:** Corrected, independently verified, closed prevention reference. No additional WordPress or curriculum mutation during incident logging.
