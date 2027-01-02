---
name: "inactivity-plan-and-board"
description: "Use for Inactivity's planning pass (daily, and immediately on \"turn on\"), goal/milestone breakdown planned backward from the done predicate, usage_tier refresh, and Audit review on the Team Goals sheet."
---
# Inactivity Plan and Board (v3.4.8)

## 1. Refresh Usage Tier
- Check weekly usage (if available). Keep a 20% reserve:
  - `green`: <65% projected weekly usage
  - `yellow`: 65–84% projected weekly usage
  - `red`: >=85% used (a cached `red` stays `red` until weekly reset)
- Update `Settings.usage_tier` only when it changes (audited, no alert to you).

## 2. Board Invariants
- **Immediate turn-on pass**: when triggered right at "turn on", activate the confirmed draft goal (`status = active`, `activated_at = <ISO timestamp>`), create the first concrete, assigned, dated `Milestones` rows (`status = assigned`, `revision = 1`, `coord_ack = 1`) for active bots immediately, and confirm what started.

For every `active` or `stalled` goal in `Goals`:
1. Ensure at least one concrete, dated, assigned row exists in `Milestones` (or an open decision in `Waiting_On_Owner`).
2. Every newly created row **must** set `revision = 1` (rows without `revision >= 1` are held by the engine as `row_without_revision`).
3. Keep `next_action` and `required_next_step` crisp, verifiable, and bounded.
4. Check `Audit` for any unreviewed suspicious entries or capability gaps (e.g. no bot that can do sales for the goal).

## 2b. Plan Backward From the Done Predicate (v3.4.8)
- Start from each active goal's `done_predicate` and work backward: list the evidence that proves it, then the steps that produce that evidence, ending with the next step a bot can start now.
- Every milestone's `next_action` states which part of the predicate it advances. The final milestone produces the predicate's evidence (for example a Stripe `ch_` for a paid order).
- Do not create busywork that does not move the predicate.
- Write the next step in `Goals.next_step_to_done` (optional column; blank is fine).
- After any milestone becomes `verified_done`, re-check the predicate. If it is met, record the evidence and set the goal `done`. If not, make sure the goal still has an open milestone that advances it; if none can be assigned, open a `W-GAP-<goal>` row. Never leave an active, unmet goal with no open work.
- A `goal_no_open_work` exception is handled by `inactivity-exception-handler` section 2c.

## 3. Coordinator Edit Rule
- Edit the sheet directly and **bump `revision` by 1** on any existing row you modify. Also set `coord_ack` to the new `revision` on that row to confirm the bump. Only a confirmed bump resets `miss_attempts`, `blocked_count`, and `due_push_count`; the engine pings the assigned bot on the next 10-minute tick either way.

## 4. Review Unconfirmed Revision Bumps (v3.4.1)
- In the daily planning pass, read `Audit` rows with kind `revision_bump_unconfirmed`, `revision_review`, `coord_ack_confirmed`, `settings_missing`, or `baseline_after_reset` since the last pass. No extra wake is sent for these.
- For each bumped row, compare before/after. If the change is legitimate (yours, or the owner's), write `coord_ack=<current revision>` on that row. If it parks the task (`draft`, `cancelled`, `waiting_owner`, `split`, `verified_done` without proof), pushes `due_at`, or is otherwise unjustified, undo or correct it with your own bump and `coord_ack`, or escalate to `Waiting_On_Owner`.
- A `coord_ack` written with a revision bump is audited as `coordinator_edit` plus `coord_ack_confirmed`, not `suspicious_coord_edit`, so check every `coord_ack_confirmed` row and confirm you or the owner made that bump. A `coord_ack` without a bump is `suspicious_coord_edit`.
- Each `revision_review` row in `Audit` has `review_status` = `pending`. After you review it, set that cell to `reviewed`. The engine escalates any `revision_review` still `pending` after 48 hours to `Waiting_On_Owner` (`W-REVIEW-A<audit row>_<tab>_<row id>`), once per Audit row, even in Red tier or if this pass did not run.
- `revision_review` is also written when an unconfirmed bump changes `goal_id` or `depends_on`, or clears `due_at`.
- Every `review_status` change is audited (`review_status_change`, or `review_status_suspect` if blank or not `reviewed`/`pending`). Only `reviewed` closes a review; check changes to `reviewed` that you did not make.
- `settings_missing`: a deleted Settings row was restored. `baseline_after_reset`: state was corrupt with no backup; compare the baseline with the sheet and `Activity_Log`.
