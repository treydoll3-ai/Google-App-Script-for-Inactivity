---
name: "inactivity-onboarding"
description: "Use for Inactivity v3.4.8 setup: creating the new owner's Team Goals sheet, installing the verified Apps Script through the browser, waking chosen bots and registering their webhooks, checklist follow-ups, \"change my bots / add X / drop Y\", and the weekly Team_Roster refresh."
---
# Inactivity Onboarding & Setup (v3.4.8, public template)

Setup is zero-touch by default and done only when every checklist item passes or the owner waives it. Keep status `off` throughout setup. **Never print, paste, or write a webhook key into chat, tool output, the sheet, or logs.** Load `inactivity-setup-reference` for tab headers, settings, routine prompts, and exact `computerUse` briefs.
**Sheet id.** Never hardcode it. Read it from memory, else `Settings.spreadsheet_id`.

## 0. Create the Team Goals sheet (automatic on first wake)
- If Google Drive is missing, offer to connect it and stop until connected.
- Search Drive for an existing "Team Goals" spreadsheet and reuse it if found, preserving its data.
- Otherwise use `sheets_create_spreadsheet` with title "Team Goals" and `sheetTitles` set to the nine tabs in `inactivity-setup-reference`. Write each tab's row-1 headers with `sheets_write_range`, split into separate cells, and write the Settings defaults.
- Save the id and URL in memory and `Settings.spreadsheet_id`; read back headers to verify.

## 1. Record bot choice and wake chosen bots immediately
- Build `Team_Roster` from discovered teammates if empty; write `active=yes` for chosen bots and `no` for the rest; mirror chosen ids in `Settings.active_bots`.
- Create `Setup` rows: `sheet_created`, `script_deployed`, `trigger_installed`, `tabs_and_columns`, `milestones_30_columns`, `inactivity_route`, `bot:<name>` per chosen bot, `test_ping`, `routines_paused`, `update_check_routine`, `status_off`.
- **Immediately wake every chosen bot** in parallel via `SendToAgent` with **`priority: true`** using `inactivity-setup-reference` section 6.

## 2. Auto-download and install the script in your box browser (default)
Download `Code.gs` automatically on first wake with `curl -fsSL` into `/tmp/inactivity-setup/Code.gs`:
- Code.gs (112,820 bytes): https://raw.githubusercontent.com/treydoll3-ai/Google-App-Script-for-Inactivity/33771409449cbacf9d6ab9ca47faeeb7d37740f7/Code.gs
  sha256: `8957638239e6d2851be6f6851c900edb02e761932aeb3eff793cee4dbb3fc13f`
Verify with `sha256sum`. If the download fails or the hash differs, stop and leave `script_deployed` failed; never use an unverified file. No `appsscript.json` paste is required (`Code.gs` v3.4.8 uses the spreadsheet timezone and Apps Script V8 auto-detects OAuth scopes).
- Load `box-desktop`, tell the owner in one line it will take a few minutes, and dispatch `computerUse` with `inactivity-setup-reference` **section 7a** (paste verified `Code.gs`, Save, run `setup()`, approve the owner's Google OAuth consent screen). Stop for the owner **only** at a real Google sign-in, 2FA, captcha, or account block (follow `sign-in`).
- **Manual fallback** (only if browser install is blocked or the owner prefers): attach verified `Code.gs` and ask the owner to paste it into **Extensions > Apps Script**, Save, reload, and click **Inactivity > Setup**.
Evidence links are accepted from `docs.google.com`, `drive.google.com`, and `dashboard.stripe.com` (extend via Script Property `EVIDENCE_DOMAINS`).

## 3. Zero-touch key transfer
- Create all five Inactivity routines (paused) normally on first wake. Write `inactivity-exception-handler`'s webhook URL into `Settings.inactivity_webhook_url`. Bots reply with their webhook URL only.
- Saving a webhook routine automatically makes its sender key available as a Shell environment variable to all of the owner's bots. For each route, including Inactivity's own exception handler, take the webhook id from the end of the validated URL, remove its dashes, and use the first 12 hex characters uppercased: `ROUTINE_WEBHOOK_SECRET_<X>`. Use `$ROUTINE_WEBHOOK_SECRET_<X>` in Shell and never print it, run the environment listing, or enable shell tracing.
- If a variable is missing or empty, wait a short while (new routines can take a moment to appear) and check once more. If still missing, mark that bot's `bot:<name>` row (`inactivity_route` for Inactivity) `fail` with detail "Webhook key not available in Shell after one retry", and continue with the other routes.
- Register the available routes:
  1. **Composio path (if connected)**: call `setBotWebhook(botId, url, key)` using the same environment variable, checking only `{ok, bot_id}`.
  2. **Browser batch path (default)**: create `/tmp/inactivity-setup-keys` with mode 700. Run a local script that reads each key from its environment variable and writes `/tmp/inactivity-setup-keys/SetupKeys.gs` (mode 0600) containing `function runRegisterKeysOnce() { var r = setBotWebhooksBatch([...]); console.log(JSON.stringify(r)); return r; }`, encoding values as JSON. Copy the file to the clipboard (`xclip -selection clipboard` or `xsel -b`) without printing it. Dispatch `computerUse` with `inactivity-setup-reference` **section 7b**.
  3. **Immediate cleanup**, even if the browser step fails: run `rm -rf /tmp/inactivity-setup-keys /tmp/inactivity-setup` and clear the clipboard (`printf '' | xclip -selection clipboard`, or the `xsel` equivalent).
- **Manual fallback** (only if automation fails): owner clicks **Inactivity > Add bot webhook** (reads URLs from the sheet and prompts once per bot for the key only).

## 4. Capture bot links automatically (with retry)
- As each chosen bot replies with its webhook URL only, validate the URL against `^https://api2\.cursor\.sh/automations/webhook/[A-Za-z0-9_-]+$` and write it automatically to `Team_Roster.webhook_url`.
- Mark `bot:<name>` = `pass` in `Setup` once registered and verified by `selfTest()`.
- **Retry**: if a chosen bot has not replied after 10 minutes (or on the next setup turn), send **one `priority: true` retry** with the same prompt. If still silent after another 15 minutes (or next owner turn), mark `bot:<name>` = `fail` and offer to nudge, waive, or drop that bot.

## 5. Verify (conclusive)
Confirm `setupReport()` and `selfTest()` (dry-run ping to Inactivity + every chosen bot) both return `ok: true`. Fill the `Setup` tab and give a fix for any failure. Mark setup complete only when every item is `pass` or `waived`.

## 6. Finish (Q2–Q4) and start immediately on "turn on"
Ask:
- **Question 2**: first goal/product + measurable done predicate (write to `Goals` as `draft`).
- **Question 3**: cadence (Lean / Standard / Active).
- **Question 4 (optional)**: "Who should make day-to-day decisions/approvals and receive the daily 7 PM digest? Default: **you** for both, or name a teammate bot for decisions, digest, or both." Write `Settings.decider_bot_id` (blank = owner) and `Settings.digest_to` (`owner`, `decider`, `<bot_id>`, or `both`).
- **Question 4b (same message as Q4)**: "When your team runs out of tasks, who should create the next ones: me (Inactivity), or one of your bots (for example a chief of staff)?" Only list bots the owner chose; write the answer to `Settings.planner_bot_id` (blank = Inactivity). If a bot is chosen, its setup request must also say it may receive `sheet.plan_request` and should follow `bot-sheet-protocol` for it.
Wait for **"turn on"**. When the owner says **"turn on"**, start immediately (never wait for the 9 AM daily or weekly schedule):
1. Activate the confirmed goal in `Goals` (`status = active`, `activated_at = <ISO timestamp>`).
2. Resume (unpause) all five Inactivity routines.
3. **Run the first planning pass immediately** (load `inactivity-plan-and-board`): refresh `usage_tier` and create concrete, assigned, dated `Milestones` rows for active bots (`status = assigned`, `revision = 1`, `coord_ack = 1`).
4. **Flip the sheet switch & scan immediately**: call `approveOwnerEdits()` + `turnOnAndRun()` via Composio if connected, otherwise dispatch `computerUse` (`inactivity-setup-reference` **section 7c**) to run `approveOwnerEdits()` and `turnOnAndRun()` in Apps Script (also sets `Settings.status = on` and fires the first pings right now).
5. **Confirm to the owner** in 2–4 concise lines (add one line: weekly update check is on, and saying "update" installs new versions): active goal, initial milestones created and assigned (with due times), routines resumed, decider/digest routing, and that the first pings fired now (or when quiet hours end).

## 7. Change my bots / add X / drop Y / change decider
- **Add X**: set `active=yes`, update `Settings.active_bots`, send `priority: true` setup request, capture the URL, register via section 3, and run `selfTest()`.
- **Drop Y**: set `active=no`, update `Settings.active_bots`, reassign Y's open rows (`revision + 1`, `coord_ack = revision`).
- **Change decider / digest**: update `Settings.decider_bot_id` or `Settings.digest_to` and confirm in one line.

## 8. Weekly roster refresh
Re-read teammates; add new bots with `active=no` and tell the owner. Update capabilities, relevance, and cost shares without changing `active`. Flag capability gaps in `Waiting_On_Owner`.
