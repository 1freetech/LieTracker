# Homepage lead rotation — WordPress signed-request rejection

Date: 2026-12-14. Project: BitcoinVersus.tech. Classification: observed technical workflow defect, not a false completion claim.

- User requested replacing the history/social science homepage lead with the most popular December technology news story.
- Jetpack month-to-date stats: post #50804, Malawi’s First AI Summit Highlights Existing Data Centers and Power Constraints, 20 views; highest December-published technology news article after excluding lessons and November articles.
- Public rendered homepage before/after first save: HTTP 200, lead remained Top 7 Ancient Egyptian Statues With Preserved Faces and Noses. Static homepage page #45997; lead query ID 101.
- Both page update and block-section replacement returned INVALID_ARGUMENT: “The site rejected WordPress.com's signed request (site said: The request is not signed correctly.)”. Jetpack connection diagnostic returned healthy=true, errors=[], recommended_action=none. Cause not established.
- Assistant disclosed the failed writes and unchanged lead. No deletion or completed update claimed.

Prevention: distinguish API read health from write authorization; preserve existing content, retry with fresh read/locking tokens, independently verify the signed-out lead before claiming success; log failures and do not infer cause or bypass authorization. Historical reference only; no repair queue.

## Retry
A fresh page read and third write using numeric site ID 217076149 also returned the same signed-request rejection. Signed-out homepage readback returned HTTP 200 and confirmed the Egyptian statues headline remained the lead. No successful modification. No repair claimed.
