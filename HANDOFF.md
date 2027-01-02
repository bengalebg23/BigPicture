# Big Picture — HANDOFF

A place to step back from the day-to-day: the year in chapters, three or four priorities with one small step each, and a look back at what's moved.
Live at https://bengalebg23.github.io/BigPicture/ · current version **v0.8.2**

## Architecture
- Single-file PWA at the repo root: `index.html` + `sw.js` + `manifest.json` (no `id`) + `icon-192.png` / `icon-512.png`. No build step.
- In-page "Install app" button on `beforeinstallprompt`.
- Every release: bump `VERSION` in `index.html` and `CACHE` in `sw.js` together.
- localStorage keys are prefixed `bp-`: `bp-state` (whole plan), `bp-photo-<chapterId>`, `bp-tab`, `bp-dirty` (local changes not yet in the cloud), `bp-backup-day`.

## Screens
- **Top bar** (v0.8.2): app name, version and the ⋯ menu sit above every screen, so the menu (sync, calendar, Claude link) is reachable from Month, Day, Focus and Look back too.
- **Year**: 12-month ribbon (a bar for each chapter in every month it spans), "Next two weeks" (moments across all chapters), swipeable chapter cards (countdown to the next moment, the next couple after it, optional photo), and a peek at each priority's next step.
- **Chapter view** (tap a card): its moments with countdowns, add/edit/delete moments, edit chapter; past moments folded away.
- **Hidden moments (v0.5.0)**: each moment row has Hide/Unhide, and the edit sheet has a "Hide" tick. Hidden moments are the finer detail: left out of the Year screen (Next two weeks, card countdowns and "next" lines, moment counts, chapter span on the ribbon) but kept in the chapter and still linked to the calendar, so they don't reappear in "From your calendar". Chapter view shows "N hidden · Show hidden" to reveal them faded; the toggle is per chapter, this session only.
- **Focus**: one card per priority showing only the top step of its queue. Ticking moves it to `done` and shows the next queued step, or an input for one.
- **Look back**: steps done in the last 30 days / 2 months, chapters lived, past chapter cards, done list grouped by month.
- **⋯ menu**: cloud sync (sign in/out, status, retry), import a plan (JSON file), export backup.

## Three levels (v0.7.0)
- The Plan tab (was Year) has a Big picture / Month / Day switch; `planTab` remembers the last one used. `bp-tab` can now also be `month` or `day`.
- **Big picture**: the Year screen, unchanged. Hidden moments stay out.
- **Month**: calendar grid with dots (tap a day to open it), chapters running that month, then dated things: moments (hidden ones faded), one-off calendar events, to-dos with a day. Repeating events left out.
- **Day**: week strip; On the day (moments + all calendar events, repeating included); To do (that day's, plus unfinished earlier ones when looking at today); No day yet (undated to-dos, chip plans them for the day shown); Chores (events from a calendar named "Chores", chores planned for that day, chores logged that day); Chores to plan (v0.8.0: due by the day shown, chip plans them for it; not-due-yet ones folded). Tap a chore to change or clear its day. Unfinished planned chores carry over to today. Chores can be ticked on today or an earlier day, which logs that day. Planned chores also show in Month.
- `datedItems(repeats)` merges moments and calendar events, skipping events already linked to a moment.

## To-dos and chores (v0.7.0)
- Read live from the House Ledger project (`house-ledger-26622`, second Firebase app named `house-ledger`, no sign-in): `todos`, `history`, `customTasks`, `cadence`. Same list as Home Dashboard, not a copy. Cached in `bp-ledger`.
- Big Picture adds an optional `date` (YYYY-MM-DD) to a to-do. Home Dashboard ignores it but keeps it when ticking.
- **→ Today** (v0.8.1): open to-dos dated any day but today (carried over, or seen on another day) have a one-tap chip that sets `date` to today.
- No writes until the live list has been read. Chore ticks are a transaction on `history/<id>`.
- `state.chorePlan` (v0.8.0) = `{choreId: {date, after}}`, kept in Big Picture's own synced plan, not in House Ledger. `after` is the last-done date when it was planned: once the chore has a later date in `history`, wherever it was ticked, the plan is used up.
- `CHORES` is copied from Chores' DEFAULT_TASKS: change both together.
- That database has open rules: escape everything from it and keep its ids out of inline handlers (use `data-` attributes and the delegated listener).

## Data
`{chapters:[{id, title, month:"YYYY-MM", day|null, note, colour, maybe, moments:[{id, title, date:"YYYY-MM-DD", time:"HH:MM"|"", note, gcal, gcalCal, hidden}]}], priorities:[{id, title, why, colour, queue:[text]}], done:[{id, pid, ptitle, colour, text, date}], updated}`
Chapters are themed stretches ("Job moves", "Christmas"); moments are the dated things inside them. A chapter spans from its anchor month to its last moment. `gcal` is reserved for the Google Calendar event id.
Colours: teal, lake, terracotta, forest, plum, gold, rose, slate.

**The repo is public: no personal data in code.** The app starts empty. Ben's plan is given to him as a versioned JSON file (e.g. `bigpicture-plan-v0.3.0.json`) to import from the ⋯ menu.

## Cloud sync
- Firebase project `bigpicture-90857`, Realtime Database europe-west1, modular SDK 10.12.0 loaded from gstatic.
- Web config is in `FB_CONFIG` (v0.2.1).
- Sign-in required (email/password user made in the Firebase console). `database.rules.json` allows only Ben's UID on `bigpicture/` (Ben's UID is in the file; paste it into Console → Realtime Database → Rules).
- Layout: `bigpicture/data` (whole plan), `bigpicture/photos/<chapterId>` ({data: JPEG data URL, max 900px}), `bigpicture/backups/<YYYY-MM-DD>` (once a day on first load).
- Launch: read the cloud first. Empty cloud → upload this phone's plan if it has one. Otherwise the cloud wins, unless this phone has offline edits (`bp-dirty`) newer than the cloud copy. A cleared phone never overwrites the cloud.
- Whole-plan last-write-wins on `updated`. Fine for one person; would need per-item merging if Emily used it too.
- Sign-in errors show a plain message plus the Firebase error code; invalid-credential offers "Create account" (new project, so logins from other apps don't carry over). Accounts anyone creates are harmless: rules allow only Ben's UID.
- ⋯ menu shows the signed-in User ID with a Copy button (for the rules).
- Errors show as a toast and in the menu with Retry. Status dot on the ⋯ button (green synced, amber busy/offline, red problem, hollow signed out).

## Staying signed in (v0.6.1)
- Firebase auth is set up with `initializeAuth` and explicit local persistence (IndexedDB, then localStorage), so the login lasts until Sign out.
- `bp-signed-in` remembers a past sign-in. While Firebase restores it (or the phone is offline) the menu shows "Signing you back in…" / "still signed in" instead of the sign-in form (sync mode `wait`), so it no longer looks logged out on open.
- Google Calendar token is now kept in localStorage (`bp-gcal-token`), so reopening within the hour doesn't ask again. After that Google still needs one tap (no server, so no refresh tokens), but `bp-gcal-hint` (primary calendar email) skips the account picker.

## Google Calendar (v0.4.0)
- The app talks to Google Calendar itself: Google Identity Services token client (`accounts.google.com/gsi/client`, loaded on demand), scopes `calendar.calendarlist.readonly` + `calendar.events`. No server, no refresh tokens: an access token lasts an hour and is kept in localStorage (since v0.6.1); a new one needs a tap (popup).
- `GOOGLE_CLIENT_ID` in `index.html`: OAuth Web client in Google Cloud project `bigpicture-90857`, authorised JS origin `https://bengalebg23.github.io`. Consent screen in Testing with Ben's Google account as a test user.
- ⋯ menu → Connect. First connect reads the primary calendar + the writable "Family" calendar and adds new moments to Family. Both choices editable in the menu, stored in `state.settings` (synced).
- **From your calendar** (Year screen): one-off events in the next 120 days that aren't linked to a moment or ignored. Repeating events and the "Big Picture:" reminder are left out. Tap to file into a chapter (date-fitting chapters first), make a new chapter, or mark "Not big picture" (`state.ignored`).
- Filed moments keep `gcal` (event id) + `gcalCal` (calendar id). On each check, linked moments follow calendar changes to title/date/time. Editing a linked moment's title/date/time in the app PATCHes the event.
- New moments: "Add to Google Calendar" ticked by default → POST to the chosen calendar (all-day, or 1 hour if a time is set, Europe/London).
- Cached events/calendars in `bp-gcal-cache` so the list shows without signing in again; quiet re-check on open if this session's token is still valid.

- v0.7.0: each check now loads the start of this month to 370 days ahead, with paging, from the chapter calendars (`settings.gcalRead`) plus the Month/Day calendars (`settings.gcalDay`; empty = every calendar Ben can write to). "From your calendar" still uses only `gcalRead` and the next 120 days.
- **Gone from your calendar** (v0.7.0, Year screen): upcoming linked moments whose event was deleted, each looked up individually (cancelled/404/410). Remove, Remove all, or Keep (unlinks it). Nothing is removed automatically. Ids in `bp-gcal-gone`.

## Claude link (v0.6.0)
- So Ben can talk his plan through with Claude (e.g. on the drive home) and Claude can suggest changes.
- ⋯ menu → Claude link → Turn on: makes a random 24-char `settings.shareKey` (synced). New link rotates it (old share + inbox deleted); Turn off removes both.
- `share/<key>`: read-only snapshot written by the app after each sync (priorities with steps, chapters with moments, last 60 done; no photos, no calendar ids). Includes the inbox URL and `howToSuggest` (op list) so any Claude session reading it knows how to suggest.
- `inbox/<key>/<pushId>`: anyone with the key can create (never overwrite) a flat object `{op, why?, ...}`; only Ben can read/delete. Ops: addStep, doneStep, editStep, removeStep, makeNext, addPriority, editPriority, addChapter, editChapter, addMoment, editMoment, removeMoment, note.
- Year screen "Suggested by Claude": Accept / Reject each, or Accept all. Accepting applies the op locally and saves with Ben's login; suggestions that no longer match get Dismiss only. Accepted new/edited moments follow the usual Google Calendar add/patch.
- Rules for `share` and `inbox` are in `database.rules.json` and must be pasted into the Firebase console.

## Reminders
Google Calendar event "Big Picture: 20 minute look", Sundays and Wednesdays 8:30pm, pop-up at start.

## Lessons
- Python `open(p,'w').write(open(p).read()...)` truncates the file before reading it: v0.2.2 shipped an empty sw.js. Read first, then write.

- Never rebuild a form while the person is typing in it: the ⋯ menu's status re-render wiped the sign-in form (typed email and error vanished). syncStatus now leaves the signed-out form alone.

## Open threads
- Deleting a moment doesn't delete its calendar event (deliberate for now).
- Publish the v0.6.0 rules from `database.rules.json` in the console (adds `share` and `inbox`).
- Add the live link to the calendar reminder and a tile on Home Dashboard.
