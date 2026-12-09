# Worker security review (elite apps)

Date: 2026-12-09. Scope: `src/worker.js` and `src/calendar.js` in elite-softfurnishing-survey, main at 0a257fc, plus `wrangler.jsonc` and a spot check of the admin pages. Read only: no code or Cloudflare settings were changed. Live Cloudflare settings (Access policies, WAF rules, cookie attributes) were not inspected, so items that depend on them are marked "verify".

## Status (2026-12-09)

Fixed and deployed (survey repo PR 13, Worker version 22958687): finding 2 (calendar only touches Quote chase events, plus no internal error text), finding 3 (Origin and Sec-Fetch-Site check, JSON required), finding 9 headers (CSP, X-Frame-Options, HSTS; the `innerHTML` audit is still open). Checked with a headless browser that the survey, admin, people and bed pages load with the CSP and no violations. Finding 1 needs Greg in Cloudflare (infra item 9 in HANDOVER.md): the API token cannot read service tokens or edit rate limit rules. Findings 4 to 8 open.

## Answer for Greg

No critical or high findings in the code. The design is sound: every request is checked at Cloudflare Access first, then the Worker validates the Access token itself (signature, expiry, issuer, audience) and refuses everything if settings are missing. The workers.dev and preview addresses are off, so the custom domain is the only way in. The weak points are medium and low: a few hardening gaps, and the calendar service token being broader than it needs to be.

## What was checked and is fine

* Token check (`worker.js:31-57`): RS256 only, signature against Access keys, exp, nbf, issuer, audience; fails closed (`:32`).
* Every route except calendar needs a signed in person; unknown people get 403 (`:565-566`). Calendar needs a service token whose client id is on `CALENDAR_CLIENT_IDS`, and rejects any token that carries an email (`:553`).
* Role checks: people list write is admin only (`:122`); admin page, address lookup, review and checks are office only; measurers see only their own jobs without history (`:273`, `:455`); external people cannot reach `/beds/` or bed backups (`:469`, `:575`).
* R2 keys: namespace is whitelisted (`:10`, `:468`), ids are regex checked with no dots or slashes (`:81`), owner folder is the caller's own unless admin (`:530`). Users cannot reach `measures/`, `people/`, `review/` or `checks/` keys through the backup API.
* Limits: 40 MB survey, 20 KB measure, 60 KB people list, field lengths clipped (`:11`, `:143`).
* No CORS headers are set, so browsers block cross site reads. Errors returned to users are generic (`:568`).
* Secrets are Worker secrets, not in the repo. Only IDs and mailbox names are in `wrangler.jsonc`.
* Admin pages escape output with `esc()` in the places checked; not every `innerHTML` line was traced (finding 9).

## Findings, ranked

### 1. Medium. Calendar service token policy is wider than the Worker needs
`wrangler.jsonc` and the Access app "EliteFM calendar API" (per handover, policy is "any valid service token"). The Worker check on `common_name` (`worker.js:553`) is the real gate, which is good defence in depth, but any service token in the account passes Access and only the Worker stops it. Also the WAF rule that skips bot protection triggers on a header the caller controls (`cf-access-client-id`), so a spoofed header skips Super Bot Fight Mode on that path (Access still blocks without a valid token).
Fix: change the Access policy to allow only the "EliteFM FileMaker" token. Add a rate limit rule on `/api/calendar/`. Verify in Cloudflare.

### 2. Medium. Calendar DELETE and PATCH can touch any event in a rep's calendar
`calendar.js:58-62` and `:71`. The caller supplies a rep and an event id; the Worker deletes or overwrites it without checking it is a "Quote chase" event. A leaked FileMaker token could delete or alter real meetings for the five reps (the Graph app has calendar write for those mailboxes).
Fix: GET the event first and refuse unless `categories` contains "Quote chase". Keep the token in admin only FileMaker fields (already planned) and diarise its expiry.

### 3. Low to medium. No CSRF defence beyond the cookie
`worker.js:277-280, 402, 555`. JSON bodies are read with `request.text()` and the content type is never checked, so a cross site form post with `text/plain` can reach the POST routes (create measure, status change, checks) if the browser sends the Access cookie. Cloudflare's Access cookie normally defaults to SameSite Lax, which blocks this, but it is a setting.
Fix: for POST, PUT and DELETE require `Content-Type: application/json` and an `Origin` header equal to the site, else 403. Verify the Access app's SameSite setting.

### 4. Low. Anyone on the company domain gets in, with no per user check
`worker.js:68-71`. Any Microsoft account on the company domain that Access lets through is a user (measurer view). Leavers stay in until their mailbox is removed (noted for Amen in the handover). Staff can write surveys to their own folder with no quota (`:486-526`), so a compromised staff account could fill the bucket.
Fix: add an allow list or an "active" flag for staff as for externals, or restrict the Access policy to a Microsoft 365 group. Add a per user size cap.

### 5. Low. Folder name collisions for different emails
`worker.js:80`. `slug()` maps `john.smith` and `john-smith` at the same domain to one folder, so those two people could read and overwrite each other's backups. Unlikely inside the company, possible for external addresses.
Fix: append a short hash of the email to the slug.

### 6. Low. Large upload is buffered before the size check
`worker.js:488-491`. A request without Content-Length (chunked) is fully read before the 40 MB check. Memory only, and only signed in users can do it.
Fix: read the stream with a running byte count and stop at the limit.

### 7. Low. Measured lock is enforced on the phone only
`worker.js:486-526`. The comment at `:312` says surveys are locked once measured, but the survey PUT does not check status, so an assigned measurer could overwrite a survey after it was marked measured or checked using a direct call.
Fix: refuse PUT from non editors when the measure status is measured.

### 8. Low. Privacy and error detail
* `worker.js:368, 382`: third party lookups (Photon, postcodes.io) send customer postcodes and site names, and the User-Agent carries a staff email. Use a generic User-Agent, or set a Google key so lookups stay with one provider.
* `calendar.js:81`: returns up to 100 characters of internal error text (for example "graph not configured") to the caller. Return a fixed message and log the detail.
* `worker.js:421`: `x.where` throws if an array item is null, giving a 500. Validate items.
* `worker.js:411`: warning text is used as an object key; use a Map or prefix the key.

### 9. Low. No browser hardening headers; admin `innerHTML` not fully traced
`worker.js:538-546` sets nosniff and no referrer only. No Content Security Policy, frame protection or HSTS. Survey and job fields (typed by measurers and office) are shown in admin with `innerHTML` in places (`admin/index.html:215-222, 247, 280`); the ones checked use `esc()` but I did not trace all 15. A missed escape would be stored XSS into the office session.
Fix: add `Content-Security-Policy` (self plus fonts), `frame-ancestors 'none'`, and HSTS in `decorate()`. Then audit each `innerHTML` line against `esc()`.

### 10. Info
* Encoded paths such as `/%61dmin/` may reach the static assets layer: verify this does not bypass the `/admin` check at `:574`. Impact is limited because the admin page is only client code and all data comes from gated APIs.
* Teams cards include user typed text and @mentions of any address entered by office (`:233`). Office only, low risk.
* No audit log of calendar calls. Consider Workers logs with the token client id.
* Renewal dates to diarise: Access service token (about 2027-12-09), Entra client secret (2028-12-08), Cloudflare API token (2027-10-23).

## Suggested order
1. Findings 1, 2 and 3 (small changes, one release).
2. Finding 9 headers, then the `innerHTML` audit.
3. Findings 4 to 7 when convenient.
