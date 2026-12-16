# EliteFM attachments, survey link and failure warnings: Worker side (2026-12-16)

Built in elite-softfurnishing-survey (branch claude/project-thread-gwd5gf). NOT deployed: waits for Greg's own go. FileMaker side needs a local files slot from the coordinator and is not built.

All routes sit under `/api/calendar/`, so they use the same Access service token "EliteFM FileMaker", the same rate limit and the same Insert from URL pattern as reminders and drafts. No Access change is needed.

## 1. Survey link on the quote
* `GET /api/calendar/survey?ref=Q-020013` returns `{ found, jobId, status, fitStatus, pill, measureDate, fitDate, measurer, fitter, link }`. Q- and S- refs with the same serial match the same job.
* `pill` text: To measure, Measure booked, Measured to check, Checked ready to quote, Fit to book, Fit booked, Fitted, On hold, Cancelled.
* `link` opens the admin page straight on that job (`/admin/?job=<id>`; new, office login still required). FileMaker shows job number, pill and a button using this link.

## 2. Fit details from EliteFM to the survey app
* `POST /api/calendar/survey` JSON: `ref` (Q- or S-), and any of `fitDate` (YYYY-MM-DD), `fitTime` (HH:MM), `fitterEmail`, `fitterName`, `fitter` (fit notes), `access`.
* Job exists: only those fit fields change (history shows "EliteFM"; Teams card for fit booked or changed). Status, customer and measure fields are never touched. A job already marked fitted returns 409.
* No job: if `customer` is sent (plus optional site, postcode, contact, phone, email) a fit only job is created, otherwise 404.
* Reply: `{ ok, created, jobId, pill, changed, link }`.

## 3. Attachments in SharePoint
* `POST /api/calendar/attachments` JSON `{ kind: quote|sale|po, number: Q-/S-/PO- number, fileName, contentBase64 }` returns `{ name, webUrl, size }`. FileMaker stores `webUrl` on the record.
* `GET /api/calendar/attachments?kind=&number=` lists the files in that record's folder.
* Folder: `<ATTACH_ROOT>/Quotes|Sales|Purchase Orders/<number>/`. Files are never overwritten (a clash is renamed) and the route never deletes. Limit 15 MB. Executable, script, html and svg files are refused.
* Links open for people who have access to the SharePoint site (not anonymous).

### Setup Greg must do (nothing is done yet)
1. Pick the SharePoint site and library (suggest a new private site or a folder in a site only office staff can open). Decide the site hostname:/sites/name.
2. Entra: the existing Graph app needs `Sites.Selected` (application) with WRITE on that site only. Grant it with `POST /sites/{site-id}/permissions` (role `write`), same method as the HR holidays read grant in holidays-graph-setup.md. Greg's consent.
3. Add to wrangler.jsonc vars: `ATTACH_SITE` (hostname:/sites/name) and optionally `ATTACH_ROOT` (default "EliteFM Attachments"). Until set the route answers 503.

## 4. Failure warnings
* A Teams card goes to the existing Measure & Fit channel when: any `/api/calendar/*` route returns 5xx, the survey app API throws, or the nightly holiday refresh fails. Contents: area, status and URL path only, never request bodies, names or secrets. One card per area per hour (marker in R2 `alerts/`).
* Optional secret `TEAMS_ALERT_WEBHOOK_URL` sends these to a different channel; otherwise `TEAMS_WEBHOOK_URL` is used.
* Not covered: Worker down or deploy broken (Cloudflare itself); FileMaker should also check the HTTP status on each Insert from URL.

## Also changed
* Removed the account email from the address lookup User-Agent header (it was sent to an outside service). Now `EliteSurveys/1.0`.
