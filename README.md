# Inactivity Apps Script

This is the free Google Apps Script sheet engine for the Inactivity bot template (v3.4.8). It scans a Team Goals Google Sheet, pings teammate bot webhooks when work is due, and flags stalls.

The files in this repository hold no secrets. Setup is done by the Inactivity bot, which pastes `Code.gs` and `appsscript.json` into an Apps Script project bound to the sheet.

SHA-256:

- `Code.gs`: `8957638239e6d2851be6f6851c900edb02e761932aeb3eff793cee4dbb3fc13f`
- `appsscript.json`: `dc734275daf773ddc6e3175308427fb06e7a685fcff15ff0dc27bf4b10d9d12f`

Older versions remain reachable at their commit.

v3.4.8: choose a planner bot that creates next tasks when work runs out, with Inactivity fallback; self-update via VERSION.json and a weekly update check

v3.4.7: Milestones grid widened to 30 cols at setup; team-stall only on real stalls and auto-resolves; reliability credited only on verified_done; goal_no_open_work idle detection + W-IDLE; separate progress wake budget (inactivity_progress_cap) with batched verification and W-VERIFY.

## Updates

Installs check `VERSION.json` weekly and update only when the owner says `update`.
