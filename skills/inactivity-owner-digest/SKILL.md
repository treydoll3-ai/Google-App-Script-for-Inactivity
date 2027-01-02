---
name: "inactivity-owner-digest"
description: "Use for Inactivity's daily 7:05 PM digest summarizing progress, open decisions (urgent goal blockers first), Audit flags, and usage_tier, sent to the owner, the decider bot, or both per Settings.digest_to."
---
# Inactivity Owner Digest (v3.4.8)

## Destination (`Settings.digest_to`)
- `owner` (or blank, default): send the daily digest to the owner in chat.
- `decider` (or a specific teammate `bot_id`): send the daily digest to that bot via `SendToAgent` (`priority: false`). **Safety exception**: still message the owner in chat if `Settings.status` was switched `off` by a sheet edit (`status_off_by_edit`) or if there is an unresolved security/tampering alert.
- `both`: send to both the owner in chat and the decider bot.

## Rules
- At most **1 digest per day** (7:05 PM ET). Keep it short and scannable; the owner prefers concise, scannable updates.
- If `Settings.status` is `off`, still send the digest. Start it with: "system is off since X, changed by Y". X is the timestamp of the latest `Audit` row where `Settings.status` changed to `off`. Y is "owner menu" if that row's kind is `owner_menu`, otherwise "sheet edit, not the owner menu". Also mention any open `W-OFF-...` row in `Waiting_On_Owner`.
- Skip sending only if `paused_until >= today`.

## Format (4 short bullets max)
1. **Progress**: Tasks verified done today (with evidence refs).
2. **Decisions needed**: Open `Waiting_On_Owner` items with A/B/C options and your recommendation (note any already routed to `Settings.decider_bot_id`). List rows marked `urgent` first (a `capability_gap` blocking a goal's last step, `W-IDLE-*`, `W-VERIFY-*`), each with hours open and what it blocks.
3. **Audit & Stalls**: Any unresolved `Audit` flags (`settings_change`, `settings_missing`, `goal_change`, `suspicious_*`, `baseline_after_reset`) and any `revision_review` rows whose `review_status` is still `pending` (the engine escalates those to `Waiting_On_Owner` after 48 hours) or stalled tasks — remind the owner they can click **Inactivity -> Approve my recent edits** for their own sheet edits.
4. **Usage**: Current `usage_tier` and daily ping count.
