# Inactivity Apps Script

This is the free Google Apps Script sheet engine for the Inactivity bot template (v3.4.7). It scans a Team Goals Google Sheet, pings teammate bot webhooks when work is due, and flags stalls.

The files in this repository hold no secrets. Setup is done by the Inactivity bot, which pastes `Code.gs` and `appsscript.json` into an Apps Script project bound to the sheet.

SHA-256:

- `Code.gs`: `fb79d7e1ab43733d9efb92de948e4d6f79ebb16588314972f671630bdbaaafc2`
- `appsscript.json`: `dc734275daf773ddc6e3175308427fb06e7a685fcff15ff0dc27bf4b10d9d12f`

Older versions remain reachable at their commit.

v3.4.7: Milestones grid widened to 30 cols at setup; team-stall only on real stalls and auto-resolves; reliability credited only on verified_done; goal_no_open_work idle detection + W-IDLE; separate progress wake budget (inactivity_progress_cap) with batched verification and W-VERIFY.
