# Setup

## 0. Try it first (no setup)
Double-click `run-local.bat` (it serves the `docs/` folder at http://localhost:8765/index.html), or run
`python -m http.server 8765` inside `docs/`. With `SCRIPT_URL` blank it runs in **demo mode**: fake data, no sign-in, and
printing shows a label preview. Open it in two tabs to see two "tablets" share data. Add `?demo=viewer` to see the
view-only account.

## 1. Google Sheet + Apps Script
1. Create a new Google Sheet in your organization's Google Workspace (for example "Volunteer Check-in"). Do **not** share it with the check-in staff; they only need the web app.
2. **Extensions > Apps Script**, paste `Code.gs`, Save.
3. **Project Settings > Script Properties**: add `OAUTH_CLIENT_ID` = (the client ID from step 2 below). `ALLOWED_DOMAIN` = your Workspace domain (the default is `firstlongisland.org`, so set this).
4. **Deploy > New deployment > Web app**: Execute as **Me**, Who has access **Anyone**. Then copy the **Web app URL** shown after deploying (use its **Copy** link). It ends in `/exec` and looks like `https://script.google.com/a/macros/YOUR-DOMAIN/s/AKfy.../exec`. This is the value for `SCRIPT_URL` in step 3. Do **not** use the *Deployment ID* shown above it; that is only part of the URL. You can see the URL again any time under **Deploy > Manage deployments**. If "Anyone" is not offered for Who has access, ask your Workspace admin, because the page cannot reach the script with "Anyone within your domain". After changing `Code.gs` (it has a `BACKEND_VERSION` near the top that the page shows in Settings), redeploy with **Deploy > Manage deployments > pencil icon > Version: New version > Deploy** (the URL stays the same).
5. Run any request once (or open the web page and sign in). The `Volunteers`, `Users` and `Log` tabs are created automatically, and the `Users` tab is seeded with the script owner as `editor`.

## 2. Google sign-in (OAuth client)
1. Google Cloud Console > **APIs & Services > Credentials > Create credentials > OAuth client ID**, type **Web application**.
2. **Authorized JavaScript origins**: add the exact https origin the page is served from (for example `https://YOUR-USER.github.io` or your custom domain). For local testing add **both** `http://localhost` and `http://localhost:8765`, then open the page with `run-local.bat` (it uses `http://localhost:8765/index.html`). Google sign-in will **not** work from a `file://` page or from `127.0.0.1`; that gives "Access blocked: Authorization Error / invalid_request". Changes to origins can take a few minutes to apply.
3. Create the project and client while signed in to the Workspace account of your organization (not a personal Gmail). When asked to configure the consent screen, choose **Internal** (limits sign-in to your Workspace). Internal is only offered for projects inside the Workspace organization.
4. Copy the **Client ID** into `GOOGLE_CLIENT_ID` in `index.html` and into the `OAUTH_CLIENT_ID` script property.

## 3. Configure and host the page
1. In `docs/index.html` set `SCRIPT_URL` (the `/exec` URL) and `GOOGLE_CLIENT_ID` (near the top of the script, under `CONFIG`). Bump `APP_VERSION` and add a line to `CHANGELOG.md`.
2. **Host the `docs/` folder on GitHub Pages** (free, gives you https): put the repo on GitHub, then Settings > Pages > Deploy from a branch > `main` / `/docs`. Your site is `https://YOUR-USER.github.io/YOUR-REPO/`. Add `https://YOUR-USER.github.io` to the OAuth **Authorized JavaScript origins** (step 2).
   - Custom domain (optional): put your domain in `docs/CNAME` (replace the one in this repo), add a DNS `CNAME` record pointing it at `YOUR-USER.github.io`, set it under Settings > Pages > Custom domain, tick **Enforce HTTPS**, and add `https://your.domain` to the OAuth origins.
   - Any other static host works too (the site is just `index.html`, `sw.js`, `logo.png`), as long as it is **https**: Google sign-in and the offline cache (service worker) both require it.
3. To update the site later, commit and push; Pages republishes in about a minute. Staff may need to reload once to pick up the new version.

## 3b. Programs and events (FRC / FTC / FLL)
- Do steps 1 and 2 **once per program**: a separate Sheet + Apps Script for each (so each program's data and `Users` list stay separate). All of them can use the **same** OAuth client ID (set it as `OAUTH_CLIENT_ID` in each script).
- Put each program's `/exec` URL in the `PROGRAMS` block near the top of `docs/index.html` (`url: ""` means "not set up yet"). The program lists on the page, the label size/logo and the role lists live in that block too.
- Each Sheet has an **Events** tab, created on first use: `Event | Days | Tab`. Add one row per event (for example `Spring Qualifier`, `Fri,Sat`). The page lists these events; each event's volunteers live on their own tab (named `Vol - <event>`, created automatically; leave `Tab` blank unless you want a specific tab name). Import the VMS CSV into each event after choosing it. At the end of the season, delete the Sheets.
- On the tablet, tap the program/event button at the left of the top bar to switch. The same tablets and printers work for all programs; when you swap between label sizes (4 x 2 and 3 x 2), load the labels and recalibrate the printer.

## 4. Users
Edit the `Users` tab (`Email | Role`). Roles: `editor` (check in, undo, reprint, walk-ins, edit, delete, import) or `viewer` (status and lists only; the server only sends viewers names, roles and check-in status).

Add your volunteer coordinator(s) as `editor` and staff who only need to watch progress (for example your PDP) as `viewer`. Adding someone here does not send any "shared with you" email.

## 5. Printers (each tablet)
1. Install **Zebra Browser Print** and make the ZD printer the default Browser Print printer.
2. In the app: gear icon > Printing = *Zebra Browser Print* (the default is *Preview only*, which shows the label on screen without printing), set the printer resolution (default 203 dpi; choose 300 only if your printer is a 300 dpi model, because the resolution must match the printer), then **Print test label**.
3. Fallback: Printing = *Browser print*, install the Zebra Windows driver with a 4" x 2" label size, and start Edge/Chrome with `--kiosk-printing`.
Labels are 2" x 4" (landscape).

## 6. Importing volunteers
Sign in as editor > **Import** > choose the VMS CSV. Rows with no day are ignored; multiple roles for one person on one day are merged. Review the preview, then **Import now**. Re-importing later is safe: it adds new people, updates changed info, and never changes check-in status. It also lists anyone who is in the database but missing from the new file (for example someone who dropped out); you can tick them to remove them. Nothing is removed unless you tick it.

## Using it
- Pick the day (Thu / Fri / Sat), type a name with the on-screen keys, tap the volunteer.
- **Check in & print** does both. For someone already checked in: **Reprint tag** or **Undo check-in**.
- The badge at the top shows Online / Offline / N waiting to sync. Check-ins made offline are queued on the tablet and sync automatically.
- After the event: delete the Sheet (it holds personal data) and clear the tablets (Sign out wipes the cached roster).
