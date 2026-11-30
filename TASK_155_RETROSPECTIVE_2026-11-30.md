# Task 155 — November 30 retrospective

**Performed:** 2026-11-30. **Task 155: COMPLETE (evidence review and prioritization). Production release: HOLD.** Classroom feedback unavailable; this is a technical retrospective, not confirmation of pitch delivery.

## Evidence reviewed
Main HEAD before documentation updates: `e1d474a499d4a5293db87b9640cd9cbc0848c27e`. GitHub Actions queried November 30; all four exact-SHA runs completed November 27 UTC:
- [Static checks](https://github.com/Reyansh-15/dentxpert-home-scanner/actions/runs/46024695856): success.
- [Chromium browser checks](https://github.com/Reyansh-15/dentxpert-home-scanner/actions/runs/46024695930): success.
- [Allowlisted publisher](https://github.com/Reyansh-15/dentxpert-home-scanner/actions/runs/46024695867): success.
- [Pages build/deployment](https://github.com/Reyansh-15/dentxpert-home-scanner/actions/runs/46024695782): success.

Browser test source covers 27 page/viewport combinations (375, 768, 1440 px), workspace persistence and task transitions, storage-denial handling, palette focus restoration, reduced motion and other interaction checks. This is local Chromium automation, not independent production or assistive-technology testing. No fresh November 30 execution is claimed; documentation commits require separate CI. Earlier cancelled deployments are historical; dual publishing authority remains a risk.

## Website and issue review
Independent HTTP inspection of [home](https://reyansh-15.github.io/dentxpert-home-scanner/) and [Command Center](https://reyansh-15.github.io/dentxpert-home-scanner/command-center.html) attempted November 30; inspection tool returned inaccessible for both. Neither uptime nor outage established. Homepage source explicitly excludes working device, diagnosis, accuracy claims, regulatory approval and sale. Its no-personal-data wording needs reconciliation with authentication before release. No qualified clinical review or authenticated RLS test performed.
Issues [#4](https://github.com/Reyansh-15/dentxpert-home-scanner/issues/4), [#5](https://github.com/Reyansh-15/dentxpert-home-scanner/issues/5), [#6](https://github.com/Reyansh-15/dentxpert-home-scanner/issues/6) remain open. PR #7 (Research Notes 404 allowlist fix) is closed; November 26 quality-gate record documents merge and successful CI. Do not close umbrella issues based on retrospective alone.

## Presentation and backup
Reviewed PITCH_SCRIPT.md and presentation/offline-pitch.html: draft two-minute script and self-contained offline HTML exist. Neither proves timed rehearsal, classroom equipment readiness, delivery or teacher feedback. Both describe an illustrative film; update presentation wording to reflect public media hold. No narrator/guardian consent or verified caption synchronization established. Keep film withheld.
OFF_PLATFORM_BACKUP_EVIDENCE_2026-11-21.md documents an independent Drive copy of the November 21 public-site artifact (50,645 bytes, artifact 14696572088), with recorded Drive readback. This is historical documented evidence, not a fresh Drive verification, full source archive, checksum recomputation or restore rehearsal.

## Lessons and prioritized follow-up
| Priority | Owner | Next milestone / acceptance evidence |
|---|---|---|
| P0 | Repository maintainer | Reconcile dual Pages publishing authority; inspect actual served artifact and all public routes, record HTTP/browser evidence. |
| P0 | Backend maintainer | Verify authentication and owner isolation with authorized test accounts; reconcile privacy wording; no sensitive or medical data. |
| P0 | Qualified reviewer | Maintain concept-only claims; obtain independent scientific review before any efficacy claim. |
| P1 | QA | Manual screen reader, keyboard, 200–400% zoom, both themes, physical devices; record findings, not certification. |
| P1 | Maintainer | Archive current source and deployment off-platform, verify checksum and safe restore/rollback. |
| P1 | Student and guardian as applicable | Keep media withheld unless permissions and captions verified; correct offline pitch wording. |
| P2 | Product/build | Deliver distinct interactive workspace and content factory; test real workflows, avoid decorative duplicates and paid ad commitments. |
| P2 | Student | Supply actual rehearsal, delivery and feedback evidence if available; no invented classroom outcome. |

## Register decision
141 and 147: verified automated responsive and regression checks for reviewed candidate; 148–149: documented original merge and successful concept-only publishing; 151: draft prepared. 142–146, 150, 152–154 remain open or partial. 155 complete because the dated retrospective was performed, with evidence and limitations recorded. No claim of 155/155, full accessibility, production readiness, or purchases.
