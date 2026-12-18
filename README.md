# FIRST Volunteer Check-in System

A tablet-friendly volunteer check-in and name-tag printing app for FIRST Robotics Competition, FIRST Tech Challenge and
FIRST LEGO League events, built by FIRST Long Island. A volunteer coordinator types a name, taps the person, and a name tag (4" x 2" for FRC, 3" x 2" for FTC and FLL) prints on a Zebra
printer. Event staff can watch check-in status live. It runs on a free stack: one static web page, plus a Google Sheet
and Google Apps Script for each program. There is no server to run and no build step.

Feel free to use it, change it, and share ideas with us.

## What it does
- **Three programs, many events:** FRC, FTC and FLL share one web page. Each program has its own Google Sheet (so its own data and its own access list), and each event gets its own tab, so back-to-back events need no re-importing. Labels adapt per program (size, logo, event name).
- **Fast check-in:** search by first or last name with a big on-screen keyboard (bottom or right side, or hidden if you have a physical keyboard), tap the volunteer, tap **Check in & print**.
- **Volunteer card:** name, all roles, shirt size, years of service, YPP and consent status, minor flag, email. Edit any info with the pencil button.
- **Smart tag printing:** volunteers who already had a tag printed on another day with the same role get **Check in (tag already printed)**; lost tags can be reprinted.
- **Walk-ins** with role pick-list, dropdowns and time pickers, flagged in the Sheet.
- **Live status page:** checked in / not checked in / total, lists, and a **View by role** screen (key roles first, then role groups) showing who is due when.
- **Offline queue:** check-ins keep working with no internet and sync automatically when it returns. Two tablets and two printers can run at once.
- **Google sign-in** limited to your Workspace domain, with an allowlist (`Users` tab) of editors and view-only accounts.
- **CSV import** from the FIRST volunteer system, safe to re-run (adds new people, updates changed info, never touches check-in status) and lists anyone missing from the new file so you can tick dropouts to remove them.
- **Demo mode** with fake data so you can try it without any setup.

## Try it in 30 seconds
Double-click `run-local.bat` (needs Python), or run `python -m http.server 8765` inside `docs/` and open
http://localhost:8765/index.html. With the config values blank it runs in demo mode. Add `?demo=viewer` to the address to see the
view-only account.

## Set it up for your event
Follow [SETUP.md](SETUP.md). In short: for each program you run, create a Google Sheet, paste `Code.gs` into its Apps Script, create a Google
OAuth client, put the two resulting values at the top of `docs/index.html`, and publish the `docs/` folder with GitHub Pages
(free https). Install Zebra Browser Print on each tablet to print. Programs, label sizes and logos are set in the `PROGRAMS` block at the top of `docs/index.html`; use only the programs you need.

> The copy of `docs/index.html` in this repo contains the Long Island deployment's `SCRIPT_URL` and `GOOGLE_CLIENT_ID`.
> Replace both with your own, and replace `docs/CNAME` (or delete it). Without your own values the page cannot reach your data.

## How it works
| Piece | Choice |
|-------|--------|
| Front end | One static page, `docs/index.html` (plain HTML/JS), plus `sw.js` for offline loading |
| Database | One Google Sheet in your Workspace; the staff never need access to the Sheet itself |
| Backend | `Code.gs`, an Apps Script web app bound to the Sheet |
| Login | "Sign in with Google" on the page. The page sends the Google ID token with each request; Apps Script verifies it (audience = your OAuth client, domain = yours) and checks the email against the `Users` tab |
| Roles | `editor` (check in, undo, reprint, walk-ins, edit, delete, import) and `viewer` (status only; the server sends viewers just names, roles, start times and check-in status) |
| Printing | The page draws the label on a canvas (what you preview is what prints), converts it to ZPL, and sends it to the local printer through Zebra Browser Print. Fallbacks: browser print with `--kiosk-printing`, or preview only |

**Data model.** One row per person per day (key: email + day); multiple roles for one person on a day are merged; rows with
no day are ignored. The app adds ID, check-in time and by whom, walk-in flag and print counts. Every check-in, undo, reprint,
walk-in, edit and import is recorded on the `Log` tab.

**Offline queue.** Each action is saved on the tablet with a unique ID, shown immediately, and sent in order when online.
The server ignores a repeat of the same action ID, and if two tablets check in the same person the second one is told who got
there first instead of overwriting. Writes are serialized with a lock. Tablets refresh about every 10 seconds.

## Privacy
Volunteer data is personal information. The Sheet lives in your Workspace and is reachable only through the script and the
allowlist. After the event, delete the Sheet; signing out on a tablet wipes its cached roster. **Never commit a volunteer export to
this repo** (the `.gitignore` blocks CSV and Excel files).

## Files
| Path | What |
|------|------|
| `docs/` | The website (what GitHub Pages publishes): `index.html`, `sw.js`, `logo.png`, `CNAME` |
| `Code.gs` | Apps Script backend (one copy per program's Sheet) |
| `SETUP.md` | Step-by-step setup |
| `CHANGELOG.md` | Version history |
| `frc_volunteer_roles.txt`, `frc_volunteer_key_roles.txt` | Role lists (currently the FRC roles, used by all programs) behind the walk-in role picker and the by-role status view (edit `KEY_ROLES` / `ROLE_GROUPS` in `index.html` to change the grouping) |
| `run-local.bat` | Local test server (Windows) |

## Status
Tested in demo mode and in a real Sheet / Apps Script deployment. Real-tablet and Zebra printer testing is happening ahead of the event.
