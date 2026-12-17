# LT-0235 — Repeated publication execution failure and capability overstatement

Date: 2026-12-17 Pacific. Project: BitcoinVersus.tech.

Evidence: User stated read/write permission, then requested “Post next story now. Refer to latest engineer prompt on github” and “Post it now”. Assistant displayed checkmarks for create/edit/publish before testing write authorization, while qualifying that authorization was unverified. WordPress site discovery succeeded; GitHub README confirmed v16.7 FULL; WordPress draft listing returned 125 drafts. No full prompt retrieval, reconciled rotation, Super QA or publishing action occurred. Assistant explicitly reported nonpublication. No false claim of actual publication established.

Classification: confirmed execution/editorial workflow defect, with capability presentation overstatement; one consolidated incident, not five separate false claims. Actual write authorization was not tested in those turns. User requested LieTracker documentation.

Prevention: retrieve canonical full prompt and live cursor, resolve eligible draft or build story, perform required QA, execute authorized publishing action and verify live status; distinguish tool availability from tested permissions and disclose specific blockers. Do not repeatedly substitute readiness reports for action. Do not bypass release gates without scoped authorization. No repair performed here.

Status: closed prevention reference.
