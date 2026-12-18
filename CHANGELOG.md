# Changelog

## v0.5.6 (2026-12-18)
- While a program/event's volunteer list is still loading, the list says **"Loading volunteer list..."** instead of "No volunteers loaded". It says so too when you are offline or need to sign in.
- **Backend version:** `Code.gs` now has a version number (`BACKEND_VERSION`). **Settings** shows "Backend FRC: v0.5.6 (up to date)" for the selected program, and the same appears when you tap or hover the Online badge. It turns red if that program's script is older than the page expects (update `Code.gs` and redeploy).
- **`Code.gs` must be updated and redeployed** on each program's Sheet (adds the version). Until then Settings shows "older version (no version number)".

## v0.5.5 (2026-12-18)
- **Import preview reworked:** new volunteers are listed with their role, changed volunteers show what changed (old -> new), and the lists say what will happen to the database. Ignored rows can be expanded to see which rows and why.
- **Dropouts:** the preview now lists everyone who is in the database but **not in the file** (walk-ins are never listed), one line per person per day with their role (and "checked in" if they are). Tick anyone to remove them from the database; **Select all** / **Select none** are provided, nothing is ticked by default, and removal asks for a final confirmation. Removals are recorded on the Log tab. A warning appears if a large share of the database is missing (wrong file or event?).
- Wording: the import page says "database"; elsewhere the app says "Google Sheet Database".
- **`Code.gs` must be updated and redeployed** on each program's Sheet (import now returns details and can remove ticked people). Includes the v0.5.4 delete action.

## v0.5.4 (2026-12-18)
- **Delete a volunteer:** editors get a red **Delete** button on the volunteer card (with a confirmation). It removes that person's row for the selected day from the Sheet (their other days are not affected), records it on the Log tab, and updates the other tablets. A later re-import will add the person back if they are still in the VMS file.
- **`Code.gs` must be updated and redeployed** on each program's Sheet (new `delete` action).

## v0.5.3 (2026-12-17)
- In demo mode (`?demo`) the browser tab title now starts with "DEMO - ".

## v0.5.2 (2026-12-17)
- The "not on the access list" message now names the program you were trying to open (for example "daniel@example.org is not on the access list for FLL.").

## v0.5.1 (2026-12-17)
- Fix: if the Google sign-in expired while the program/event chooser was open, the chooser covered the Sign in button and could not be closed. The chooser now has a close (X) button, and shows its own **Sign in** button when your sign-in has expired.

## v0.5.0 (2026-12-15) - FRC, FTC and FLL in one app
- **Programs:** the page now supports FRC, FTC and FLL. Each program has its **own Google Sheet + Apps Script** (own data, own `Users` access list). Choose the program (and event) with the button at the left of the top bar; the tablet remembers the last choice. FTC and FLL show "not set up yet" until their web app URLs are added to `PROGRAMS` near the top of `docs/index.html`.
- **Events:** each Sheet has an **Events** tab (`Event | Days | Tab`). Every event gets its own tab of volunteers (created automatically), its own check-in status and its own import, so event 1 (Saturday) and event 2 (Sunday) need no re-importing. Add events by adding rows.
- **Days:** Wed and Sun added (FRC Wed-Sat; FTC/FLL Fri setup + Sat/Sun). The day buttons come from the event's `Days`.
- **Labels:** per-program size and logo. FRC stays 4 x 2 in with the FLI logo; FTC and FLL are 3 x 2 in with the BIOBUZZ / BIOGLOW logo and the **event name** along the bottom. Text shrinks a little if a long role needs the room. (The "Presented by RTX" strip was cropped from the FTC logo to fit.)
- FTC and FLL use the same role lists and key roles as FRC for now (edit `PROGRAMS` in `docs/index.html` to give them their own).
- Settings: **Left offset for 3-inch labels (mm)**. The printer centres narrow labels on its 4-inch print head, so the tag may need shifting right; test and set this per tablet.
- Defaults for new tablets: printer resolution **203 dpi** and printing = **Preview only** (a tablet that has already saved its settings keeps them). Choose *Zebra Browser Print* in Settings on a tablet that has the printer.
- The page title and login screen now say "FIRST Long Island Volunteer Check-in".
- **Backend (`Code.gs`) must be redeployed** on the FRC Sheet. The existing `Volunteers` tab becomes the first event ("Regional") of the new Events tab, so no data moves. The Log tab gains an Event column.

## v0.4.1 (2026-11-30)
- Added a favicon (the same 16x16 icon firstinspires.org uses) for the browser tab. New files in `docs/`: `favicon.ico`, `favicon.png`. Offline cache version bumped.

## Repo layout (2026-11-28)
- Website files (`index.html`, `sw.js`, `logo.png`, `CNAME`) moved into `docs/` so GitHub Pages can publish that folder. `run-local.bat` serves `docs/`. Added `README.md` and `.gitignore`. No app change.

## v0.4.0 (2026-11-20)
- Sign-in page title is now "FRC Volunteer Check-in System" (also the browser tab title).
- Settings > **On-screen keyboard**: **Bottom of the screen, full width** (new default), **Right side**, or **Hidden** (computer / physical keyboard; the volunteer list and search bar fill the whole screen). Saved per tablet. Existing tablets that already saved settings get the new bottom default.
- The walk-in / edit popup works with all three: with the bottom or right keypad the popup stops short of it so the keypad stays usable (bottom mode merges the number and symbol rows into one row to save height); with Hidden it uses the normal keyboard.
- No `Code.gs` change; upload `index.html` only.

## v0.3.3 (2026-11-20)
- Role pick list (walk-in / edit) is now alphabetical.

## v0.3.2 (2026-11-20)
- **Repeat-day volunteers keep their tag.** If the same person (matched by email, else name) already had a tag printed on another day with the same role(s), the card shows "Tag already printed on Thu with the same role" and the main button becomes **Check in (tag already printed)** (no print). **Check in & print new tag** is beside it for lost tags. If the role differs from the day the tag was printed, the normal **Check in & print** button shows. Reprint on a checked-in card is unchanged.
- Search results show a **HAS TAG** badge for those people. No `Code.gs` change; upload `index.html` only.

## v0.3.1 (2026-11-20)
- Walk-in/Edit dropdowns: YPP is now "Meets Youth Protection Policy Requirements" / "Does Not Meet Youth Protection Policy Requirements"; Consent & release is "Accepted" / "Not Accepted".

## v0.3.0 (2026-11-20)
- **Edit volunteer info:** the volunteer card has an **Edit** (pencil) button at the top right. It opens the walk-in form (same keypad, dropdowns, role picker, time pickers) pre-filled from the Sheet. **Save changes** updates that volunteer's existing Sheet row in place; only the fields you changed are written, so fields not on the form (pronouns, languages, shadow/trainee, legal first name if you didn't touch First name) are never lost. Check-in status is never touched. Day is not editable.
- Edits work offline (queued like check-ins) and are logged on the `Log` tab with old and new values.
- Existing values that are not in a dropdown list (e.g. the VMS's long YPP wording) are kept and shown as an extra option.
- `Code.gs` changed (new `edit` action): **redeploy** it (Deploy > Manage deployments > pencil > New version > Deploy) before using Edit on the real Sheet. Tip: re-importing the VMS CSV overwrites edited info for people that are in the CSV (import is an upsert by Email + Day).

## v0.2.3 (2026-11-20)
- Walk-in popup now sits over the left side only; the on-screen keypad on the right types into whichever field is selected (names auto-capitalize, email stays lowercase). The keypad gains a number row, `@ . - _ ' ,` and a **NEXT** key that moves to the next field. No native keyboard pops up on wide screens (>= 900 px); narrow screens still use the native keyboard.
- Role field gets a **Pick** button that opens a tap list of all roles (typing is still allowed).
- Walk-in start/end time default to 8:00 AM / 5:00 PM.
- By-role view: Event Support, Safety and Student Ambassadors are no longer groups (their roles fall under "All other roles"); key roles never repeat under "All other roles".
- Demo data: one Pit Administrator and one Student Ambassador.

## v0.2.2 (2026-11-20)
- Walk-in form: one **First name** box (saved to both preferred and legal first name); **Role** is a pick-list of all FRC roles that also accepts free typing; **YPP** dropdown (Meets YPP Requirements / Does not meet YPP requirements); **Consent & release** dropdown (Accepted / Not accepted); **Start/End time** use a time picker. Removed Shadow/Trainee, Personal pronouns and Languages spoken.
- Walk-in form and the tablet keyboard: the form sits at the top of the screen, scrolls, and adds space under it when a field is tapped so the on-screen keyboard never hides the field.
- By-role view: removed the Technical Support and Pit Administration groups (Control System Advisor stays a key role; Pit Administrator, Pit Admin Supervisor and Machine Shop Staff now show under "All other roles").
- Demo data: every role in `frc_volunteer_roles.txt` has at least one person, several non-key roles have multiple people; FIRST Technical Advisor Assistant and Pit Administration Supervisor are intentionally unassigned to show the "No one assigned" line.
- No `Code.gs` change; upload `index.html` only.

## v0.2.1 (2026-11-19)
- "View by role" is now high level: one row for **Key Volunteer Roles** plus one row per role group (with checked-in / total and progress bar). Tap a row for the details: everyone in it with their role(s), Not checked in first (with shift-start message), then Checked in. The key-roles detail also lists any key roles nobody is assigned to. No `Code.gs` change.

## v0.2.0 (2026-11-19)
- Status page: **View by role** button (below Checked in / Not checked in). Shows **Key Volunteer Roles** first (the 9 from `frc_volunteer_key_roles.txt`, "none assigned" if empty), then role groups alphabetically (Field Crew, Inspection, Judging, Pit Administration, Queuing, Referees & Scoring, ...) with an "All <group>" total and each role under it, then "Other" for roles not in any group. Each row shows checked-in / total with a progress bar; tap a role or group to see **Not checked in** first, then **Checked in** with the time.
- Not-checked-in people show shift timing: "Not due until 1:00 PM" (today, before their start), "Due 8:00 AM" (today, past start; counted as "overdue" on the role row), or "Shift starts 1:00 PM" when viewing another day.
- A person with several roles counts under each role. The groups and key roles are the `KEY_ROLES` / `ROLE_GROUPS` lists near the top of the status code in `index.html`.
- `Code.gs` changed: viewers now also receive shift **start** time. **Redeploy** `Code.gs` (without it the page works but shows no start-time messages for view-only users).
- Demo data now uses real FRC role names and varied start times.

## v0.1.9 (2026-11-19)
- Removed the "Preview view-only screen" button (editors already have the Status page).
- Settings > **Change username**: sets the "Logging as" name for this tablet (default = Google account name). It is stored as "Checked in by" on the Sheet and card, and the `Log` tab shows "Name (via Account <email>)". Settings now shows "Signed in as X (role) | Logging as Y | version".
- `Code.gs` changed: **redeploy** (Deploy > Manage deployments > pencil > New version > Deploy). Until then the old script keeps recording the account name.

## v0.1.8 (2026-11-19)
- Default printer resolution is now 300 dpi (label is 1200 x 600 dots). A tablet that already saved its own setting keeps it; change it in Settings (gear) if needed.

## v0.1.7 (2026-11-19)
- The Status page and the checked-in / not-checked-in lists now update live while open (every ~10 s, or right away after a local check-in). The status page shows "Live - updated HH:MM:SS".
- Background polling pauses while the page is hidden and catches up the moment it is visible again.

## v0.1.6 (2026-11-19)
- `?demo` in the page address forces demo mode (fake data, separate browser storage, never touches the real Sheet) even when `SCRIPT_URL` is set. `?demo=viewer` shows the view-only account.
- Editors can use Settings > **Preview view-only screen** to see what a viewer sees (display only; **Exit preview** returns).

## v0.1.1 (2026-11-19)
- Fix: "canvas has been tainted by cross-origin data" when opening `index.html` from a file in Chrome. The logo is now embedded in `index.html`, so label rendering/ZPL conversion never touches a cross-origin image, and the logo also shows in preview panes. A failed logo read now skips the logo instead of blocking printing.

## v0.1 (2026-11-18)
- First build: Apps Script backend (`Code.gs`) with Google ID-token verification, `Users` allowlist, `Volunteers` / `Log` tabs.
- Page (`index.html`): day selector, on-screen keypad search, volunteer card, Check in & print, reprint, undo, walk-ins, status and lists, CSV import (upsert), settings.
- Offline queue with auto sync; service worker for offline page load.
- Label renderer (2" x 4") with dithered logo; ZPL output for Zebra Browser Print; browser-print and preview fallbacks.
- Demo mode (blank `SCRIPT_URL`). Not yet tested against real Google sign-in, a real Sheet, or a real printer.

