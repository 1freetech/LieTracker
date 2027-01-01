# LT-0251 — Discontinued Shakespeare lesson published

Date: 2027-01-01 Pacific
Classification: Confirmed editorial/operation eligibility defect (not a separate false-completion claim; no intent to deceive inferred).

## Finding
The 3 AM hourly lesson published OSShakespeare.013 (post 64740) at 03:07:47 Pacific, although the governing Content Engineer v17.0 FULL §52A expressly discontinued Shakespeare programming lessons in every direction and prohibited drafting, generating, scheduling or publishing another lesson. The lesson passed code and publication QA, but eligibility was not checked against the explicit exclusion. The editor had to repeat the stop instruction. The published post and historical archives are preserved; no removal was requested.

## Evidence
- [Published lesson](https://bitcoinversus.tech/2027/01/01/osshakespeare-013-absolute-differences-conditional-assignment/).
- [Content Engineer v17.0 FULL, existing §52A](https://github.com/1freetech/Bitcoinversus.tech/blob/main/editorial/MASTER_RECURSIVE_LEARNING_CONTENT_ENGINEER_V17.0_FULL.md), verified existing blob b66b1521118eb6e6d7f3b21fee4d66d769fd51fc across all three repositories.
- [Lesson publication record](https://github.com/1freetech/Bitcoinversus.tech/blob/main/editorial/published/2027-01-01-forward-osshakespeare-013-64740.json).

## Corrective action
The hourly publishing task was updated and independently read back with an explicit OSShakespeare exclusion for both forward and reverse selections, preserving hourly cadence, other subjects, completed historical lessons and other cursors. The latest verified forward next lesson remains OSDotNet.014; reverse OSSEC.029 remains unchanged. Both TechCert and OpenCert lesson-rotation.json now explicitly set rotation_excluded=true, discontinued status and next_lesson_number=null; both were read back exactly. Historical 46-entry rotation arrays, prior publication identifiers, forward OSDotNet.014 and reverse OSSEC.029 remain intact. The .013 publication record is marked ineligible. [TechCert correction](https://github.com/1freetech/techcert/commit/30210387b8695e3d6473ecb218e11f986b154c04) · [OpenCert correction](https://github.com/1freetech/opencert.tech/commit/8b9c9570a5048581e30ff736c6627d129125df76).

## Prevention
Before selecting, drafting, testing, or publishing any lesson, test the series identifier and aliases against the current canonical eligibility exclusions and reconcile all active curriculum registries. A numbered cursor does not override a discontinued track. Skip ineligible series without consuming a future lesson slot or falsely counting an ineligible selection as fulfillment. Existing publication and teaching QA cannot substitute for this gate.

Status: confirmed editorial defect; future rotation correction independently verified. Closed prevention reference; existing published content preserved.
