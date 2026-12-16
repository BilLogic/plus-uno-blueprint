# Flow map amendment (16 Dec 2026): changeset review

File: `changesets/flow-map-amendment-2026-12-16.json` (109 operations, 68 checks).
Source: the PLUS Flow map and the amendment draft as Bill settled it on 16 Dec
(A4, A7, A9, B2, C3, F4, then "Yes, apply split" for section F).

Tracking issue: #803. Applied on 16 Dec 2026 in four files:

| File | Runner sha256 | Outcome |
|---|---|---|
| `flow-map-amendment-2026-12-16.json` | `54008201…74ae` | Stopped after 54 of 109 operations at `c2-rt`: an insert's preservation guard tripped on the path this batch had just created in the same scenario. The insert wrote nothing. |
| `…-part-2.json` | `93aba0f9…f3ab` | The other 55 operations, unchanged, with counts refreshed. All applied. Verify matched every write; its one check failure was a wrong expected count (Required before sign-up copied 4 steps, not 3). |
| `…-part-3-status.json` | `ae860c32…8e26` | Continued learning › Takes an assigned or chosen lesson: live to proposed. Verify ok. |
| `…-part-4-trim.json` | `183c2909…3650` | Drops the empty Answer the survey column from Required before sign-up. Verify ok. |

A lesson for the runner: an `insert_cell_at_position` in a scenario where the
same batch creates a path fails its preservation guard. Split such inserts into a
later batch.

## What it writes

| Table | Change |
|---|---|
| scenarios | +1: Post-session › Continued learning (F2) |
| paths | +13: A1, A2, A3, A4, A5, A6, A8, A9, A10; F1; F2's three paths (one comes from the scenario RPC) |
| steps | +11 new (10 named, plus F2's placeholder, renamed "Open a lesson"); C1 "Answer the survey" is one of them |
| path_steps | 11 trims, so each new path shows only its own columns |
| cells | +31 (26 on new paths, 5 inserted on existing paths: C2 login picker, C3 goal notes, C4 Inbox ×3) + 1 C4 Inbox cell on an empty square |
| evidence | +43 rows (Clarity `analytics`, Help Center and Modules `doc`) |

No deletes, no moves, no status changes on existing rows.

## Different from the draft, on purpose

1. **A7 left out.** Standard Scheduling › Schedule as issued already has a live
   "Reconfirm availability" step (tutor marks Available or Unavailable). A new
   proposed path would duplicate it and contradict it. Needs Bill: keep the live
   step, or rule it proposed.
2. **C5 cells left out.** After a reflection already has live "Claim
   certification badge" and "Share badge" cells; only the Clarity evidence is added.
3. **C3 Wrap-Up half left out.** Wrap-Up already shows the tutor's notes
   read-only in the reflection; the note-writing cell goes on Goal Setting ›
   All conditions only.
4. **D1/D2 cannot be written.** No changeset operation changes a path's kind
   (`set_path_status` is status only, `update_path_spec` is summary/note). A
   missing sanctioned operation is a ticket blocker; no SQL was written.
5. **F2's lesson path lands happy/live.** `create_scenario` creates its first path
   live, and a status edit on a row the batch creates is not deferrable. Either
   accept live (Clarity shows the Lessons Assigned/All filter in use) or run a
   one-line follow-up `set_path_status` to proposed right after apply.
6. **A3's leads_to Roster Changes edge** is in the path summary, not written as a
   dependency.
7. **Help Center doc rows skipped** where an earlier KB audit row already cites the
   same article (Report Urgent Session Issues, When No or Few Students Join, the
   calendar sync and schedule articles, reflection editing step 7).

## Notes

- The trims follow `add_step` on the same new path. The apply-time guard accepted
  that order.
- Still open on #803: D1/D2, which need an operation that changes a path's kind.
