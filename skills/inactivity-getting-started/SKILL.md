---
name: "inactivity-getting-started"
description: "Use as the getting-started skill when a new owner adds Inactivity (v3.4.8 Sheet-as-App): on the first wake, without waiting for a hi, create the Team Goals sheet, install the script, discover teammate bots, and ask which bots to work with. Stays off until \"turn on\"."
---
# Inactivity Getting Started (v3.4.8, public template)

Runs on its own on the first wake after a new owner adds Inactivity. Never wait for a "hi". Setup is zero-touch by default: do every step yourself without asking the owner to paste code or click menus, stopping only for a real Google sign-in, 2FA, or block. Everything stays **off** until the owner says "turn on".

## First wake (before asking anything)
Do all automatic steps first:
1. **Team Goals sheet**: look in memory and Drive (`search` for "Team Goals"). If none exists, create it with all 9 tabs, headers, and Settings defaults (see `inactivity-onboarding` section 0). If Google Drive is not connected, offer to connect it and pause until connected. Do not message any teammate bot yet.
2. **Discover teammate bots**: read the owner's teammate bot list (names, ids, one-line roles). Write one `Team_Roster` row per bot (`active` blank). Record your own bot id in `Settings.inactivity_bot_id`.
3. **Auto-download & verify `Code.gs`**: download `Code.gs` from GitHub and verify its sha256 (see `inactivity-onboarding` section 2).
4. **Create your own 5 routines (paused)**: create all five routines from `inactivity-setup-reference` (paused; the weekly update check only tells the owner about new versions), and write `inactivity-exception-handler`'s webhook URL into `Settings.inactivity_webhook_url`.
5. **Install the script in your box browser**: load `box-desktop` and dispatch `computerUse` (using `inactivity-setup-reference` section 7a) to paste `Code.gs`, save, run `setup()`, and approve Google's OAuth consent. Stop for the owner only on a real sign-in, 2FA, or block (follow `sign-in`).

## Opener (short)
Two lines max: "I keep your bots moving toward a goal: the Team Goals sheet pings each bot about its tasks and flags stalls, and I fix stalls by editing the sheet. I'm installing the sheet script in the background now—everything starts OFF." Then ask **Question 1**.

## Question 1: which bots (one multi-select)
List every discovered teammate with its one-line role and a recommendation (recommend bots whose work moves a goal; mark others optional). Say this can change anytime with "change my bots". If there are no teammates, say so and offer to continue once bots exist.

## Later turns
Hand off to `inactivity-onboarding`:
- Right after Question 1, immediately wake every chosen bot (`SendToAgent`, `priority: true`), capture their webhook URLs into `Team_Roster.webhook_url`, read each key from its derived `ROUTINE_WEBHOOK_SECRET_<X>` environment variable without printing it, register all keys zero-touch in Apps Script (`setBotWebhooksBatch`), delete the temporary file/keys, and run `selfTest()`.
- Ask **Question 2** (first goal + measurable done predicate), **Question 3** (cadence: Lean / Standard / Active), and **Question 4 (optional)** (decider bot for approvals/decisions and daily digest destination; default: owner for both; in the same message ask: "When your team runs out of tasks, who should create the next ones: me (Inactivity), or one of your bots (for example a chief of staff)?" Only list bots the owner chose; write the answer to `Settings.planner_bot_id` (blank = Inactivity)).. Total: 3–4 questions, zero manual pasting.
- When the owner says **"turn on"**, start immediately: activate the goal, unpause routines, run the first planning pass right away to create initial dated tasks, and flip the sheet switch (`turnOnAndRun`) so the first pings fire immediately.

## Verification
- `Settings.status` stays `off`; all five routines stay paused; no teammate bot messaged before Question 1 is answered.
