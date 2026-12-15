# Worker security review, end to end

Date: 2026-12-15. Scope: Worker elite-apps (survey repo main plus the Xero branch deployed as version a2e70943), hostnames measure. and apps.elitecontractfurniture.co.uk. Read only. Nothing in Cloudflare, Entra, Xero or FileMaker was changed and nothing was deployed. Follows the 2026-12-09 review (worker-security-review.md).

## Verdict

No critical findings. The two Access applications and the Worker both check identity, and the Worker fails closed. The main remaining risks are what a leaked service token or a leaked Cloudflare API token could do, not holes in the routes. Biggest items: the Xero routes accept AUTHORISED invoices (High if the token leaks), and the standing Cloudflare token can edit Access policies (Medium).

## What was checked live in Cloudflare (read via the API token)

* Two Access apps, both listing measure. and apps. as destinations:
  * "measure": whole host, Microsoft login only, Instant Auth on, session 24h, cookie SameSite Lax and HTTP Only on. One policy: Allow, email domain elitecontractfurniture.co.uk, nothing else.
  * "EliteFM calendar API": path /api/calendar on both hosts, service auth only. One policy, decision non identity, bound to the single service token "EliteFM FileMaker" (no longer "any valid service token"; finding 1 of the earlier review is fixed).
* Worker elite-apps: workers.dev address off, preview URLs off, custom domains only measure. and apps. Both enabled. Nothing else routes to it.
* Worker settings: all secrets are secret_text (Graph, Teams, Xero, Companies House). Only ids and mailbox names are plain vars. Logpush off.
* Rate limit binding CAL_LIMIT 30 a minute per token is active.
* Could not read (token lacks scope): WAF custom rules, rate limiting rules, DNS, service token list (so token expiry not confirmed), identity provider settings.

## Route by route

| Route | Access layer | Worker check | Result |
|---|---|---|---|
| Pages and assets, /api/* except calendar | Microsoft login, company domain | JWT signature, issuer, audience, expiry, then user lookup; 403 if not allowed | Fine |
| /admin, /api/people, address lookup, review, checks | as above | office or admin only | Fine |
| /beds and bed backups | as above | staff only, not external | Fine |
| /api/xero/connect and callback | as above | admin only, GET only, state checked, tenant id checked | Fine |
| /api/calendar/* (reminders, drafts, holidays, companieshouse, vat, xero/*) | service token | JWT verified in the Worker, no email allowed, client id must be in CALENDAR_CLIENT_IDS, 30 a minute limit | Fine |
| Anything else | n/a | 403 | Fine |

Answer to the open question: yes, non calendar routes verify the Access JWT inside the Worker (verifyAccess then userOf), and fail closed if TEAM_DOMAIN or POLICY_AUD are missing. A service token JWT carries no email so it cannot use the staff routes, and a staff JWT carries an email so it cannot use the calendar routes. Both Access audiences are listed in POLICY_AUD.

## Findings, ranked

### 1. High if the token leaks. Xero routes can authorise invoices and allocate money
src/xero.js. POST /api/calendar/xero/invoices accepts status AUTHORISED for any Xero contact, and the prepayment allocation route moves customer money onto any invoice. The same service token that makes calendar reminders can do this, and it sits in a FileMaker field. Handover says the build uses Draft invoices.
Fix: force Status DRAFT in the Worker until Greg and Admin approve invoices in Xero itself (or add a separate token and Access app for /api/calendar/xero with its own client id list). Cap amounts and lines (200 lines now, no amount cap). Keep allocation behind a second check (invoice must belong to the same contact as the prepayment).

### 2. Medium. The Cloudflare API token can edit Access and the Worker
Environment "Elite cloud" holds CLOUDFLARE_API_TOKEN with Access Apps and Policies Edit, Worker edit and secrets edit, in every thread session with full network. Anyone who gets a prompt injected session or the token could add an Allow everyone policy to the measure app, or read and replace Worker code.
Fix: remove Access Edit from the standing token and add it only when Greg asks for an Access change (his existing rule), or use a second token for that. Rotate when expiry nears (2027-10-23) and after any suspected exposure.

### 3. Medium. No audit trail
No Worker logs or observability, logpush off. If the service token or a staff session were misused there would be no record of which route was called, when, by which client id. Access logs exist in Cloudflare Zero Trust (authentication events) but not route level.
Fix: enable Workers logs with a short retention and log one line per calendar and Xero call (route, client id, status, no bodies, no personal data).

### 4. Medium. Domain wide staff policy
Any account with an @elitecontractfurniture.co.uk email passes Access, including leavers whose mailbox still exists, shared mailboxes and any other service account. Staff only see their own jobs and cannot reach admin, but they can write to their own backup folder with no quota. The identity provider settings were not readable: verify it is the single tenant Entra connection for Elite (not generic Microsoft login), otherwise a foreign tenant claiming the domain would be a risk.
Fix: restrict the policy to a Microsoft 365 security group (or Access group) of current staff, remove leavers' accounts, add a per user storage cap.

### 5. Low to medium. Content Security Policy allows unsafe inline scripts
The pages use inline scripts, so the CSP cannot stop an injected script from running. The innerHTML audit of the admin pages is still open (earlier finding 9). A stored XSS in a job field would run in the office session.
Fix: finish the audit against esc(); longer term move scripts to files and drop unsafe-inline.

### 6. Low. Xero token handling
* Encryption key is derived from XERO_CLIENT_SECRET with a plain SHA 256 and no salt; the secret is in the same Worker. It protects an R2 read only, not a Worker compromise. Acceptable, state it plainly.
* Refresh token rotates on every refresh and is saved after the call. Two concurrent refreshes in different isolates could invalidate one another (Xero allows a short grace period). Keep alive cron and the cache make this rare; the failure mode is a reconnect by Greg.
* Scopes include accounting.payments and accounting.banktransactions. Check whether payments is needed (the Worker never creates payments); drop what is not used.
* Redirect URI must also be registered for apps. if connect is run from that host (open item).
* Error responses carry only Xero validation messages. No token or tenant data leaks.

### 7. Low. Graph mail and calendar
* Calendar PATCH and DELETE only touch events in category Quote chase (fixed 2026-12-09). Drafts are create only, no send permission. Scope is the Exchange RBAC group "EliteFM reps" (five reps plus purchasing@ and orders@ for drafts). With a leaked token an attacker could place drafts or chase events in those mailboxes but not read mail or send.
* Draft HTML is not sanitised. It only lands in a draft that a human opens, but a hostile draft in purchasing@ is a phishing risk. Low.
* Request bodies are fully parsed before size checks (calendar route, 3 MB PDF). Memory only.

### 8. Low. Earlier findings still open
Folder name collision for similar emails (slug, worker.js:80), chunked upload buffered before the 40 MB check, measured lock enforced on the phone only, third party address lookups (Photon, postcodes.io) with the staff email in the User-Agent, a null item throws a 500 in the people or warnings code. See worker-security-review.md items 5 to 8.

### 9. Info
* WAF skip rule for bot protection on /api/calendar matches a caller supplied header. Access still enforces the token, so impact is limited to skipping bot checks. Could not read the rule; confirm it also requires the exact client id value.
* R2 bucket elite-surveys: EU jurisdiction, public r2.dev access off, no custom domains (checked via the API). Only the Worker binding reaches it.
* Dependencies: package.json has one dev dependency (Playwright, tests only); the app bundles exceljs and fonts as static files. No server side npm dependency at runtime. Re run npm audit before each release.
* Renewals to diary: Access service token about 2027-12-09, Entra client secret 2028-12-08, Cloudflare API token 2027-10-23, Xero connection (60 day refresh, keep alive cron is the guard).

## Service token: how could someone get it without Greg handing it over or his password manager being breached?

The token has two parts. The client id (344c...7212.access) is not secret and is in wrangler.jsonc, handover, Docs and FileMaker. The secret is shown once by Cloudflare when created and is then held in Greg's password manager and typed by Greg into the FileMaker field AppSettings::CalendarClientSecret (EliteFM Docs/STATUS.md).

Checked and clear:
* Git history of all four repos: no secret value (searched every commit for the header name, the 64 character hex pattern and the client id; only header names appear in docs, hex hits are library files, wrangler audience tags and FileMaker XML ids).
* XML snapshots in EliteFM git (XML/261204 and earlier) predate the token and contain no Access headers.
* Worker: the secret is never stored in the Worker (Access checks it, the Worker only reads the signed token) and the Worker code does not log headers or bodies. No Cloudflare dashboard view shows it again.
* .gitignore keeps fmp12 files, Local Files and XML out of git.

Realistic paths, most likely first:
1. The FileMaker file itself. The field holds the secret in plain text in Elite_Data. It is readable by anyone with Full Access or a layout showing the field, by anyone who gets a copy of the file, and by every backup. Local copies downloaded for ADK are decrypted and set to auto sign in with a Full Access login ("Log in using"), so anyone with access to Greg's Mac or its Time Machine, iCloud or OneDrive sync could open them. FileMaker Cloud backups (Admin Console) contain it too.
2. A script that shows it. Insert from URL with verbose or debug cURL options, a script debugger session, a Show Custom Dialog or an error message that echoes the cURL options, a result field that stores the response with the request, or a log of the call all expose it. The reminder scripts keep the headers in a variable, so check that no script writes them to a field, a dialog or a log.
3. Screenshots, screen shares and pasted chat. Any screenshot of the settings layout, an Admin Console export or a chat where Greg typed or pasted it. Claude chats and threads: never paste it (rule in CLAUDE.md).
4. FileMaker data exports or reports (Export Records or a saved PDF of the settings layout, the Data Migration Tool output) if the field is on a layout.
5. Man in the middle: not realistic, the call is HTTPS from FileMaker Cloud to Cloudflare. A hostile or compromised FileMaker Cloud tenant admin could read the file.
6. Someone with Cloudflare Zero Trust admin could create a new token but cannot read the old secret.

Mitigation list: keep the field off every layout and out of the Staff privilege sets (field access via a Full Access only script); set the field with a Full Access script run from a hidden admin layout; no `-v` or debug cURL options; never display `Get ( LastError )` details with headers; strip the field before sharing or downloading a copy (the local ADK copies should use a placeholder, not the live secret, and never be uploaded); treat the local copies as sensitive; rotate the token (create a new one, update CALENDAR_CLIENT_IDS, the Access policy and the FileMaker field, delete the old one) after any suspected exposure and at go live; tie the policy to the FileMaker Cloud egress IP if Claris publishes a fixed address (Access policies can add an IP rule), which would make a stolen token useless away from the server. Also give Xero its own token and Access app so a calendar token leak does not reach Xero (finding 1).

## Recommended fix list

| # | Fix | Who | Needs Greg's go |
|---|---|---|---|
| 1 | Worker: Xero invoices forced to DRAFT, amount and allocation sanity checks | Claude (code and deploy) | Deploy OK |
| 2 | Separate Access app and service token for /api/calendar/xero (own client id list) | Claude, Access change | Yes, Access change |
| 3 | Remove Access Edit from the standing Cloudflare token | Greg | Yes |
| 4 | Workers logs, one line per service call | Claude | Deploy OK |
| 5 | Staff policy to a current staff group, tidy leavers, check the Entra identity provider is single tenant | Greg | Yes, Access change |
| 6 | Finish the innerHTML audit, plan removal of unsafe-inline | Claude | Deploy OK |
| 7 | FileMaker: token field not on any layout, no verbose cURL, never in dialogs; placeholder in local ADK copies; rotate at go live | Greg and the EliteFM thread | No |
| 8 | Check Xero scopes, drop payments if unused; register apps. redirect URI | Claude, Greg | Yes, Xero app |
| 9 | Earlier open items 4 to 8, confirm WAF skip rule matches the exact client id | Claude, Greg | Deploy OK |

## Progress, 2026-12-15 evening (Greg said go ahead)

Done and deployed (elite-apps version after db2e3ae0, survey [PR 21](https://github.com/donniemurdo/elite-softfurnishing-survey/pull/21)):
* Fix 1: Xero invoices are Draft only (AUTHORISED refused unless var XERO_ALLOW_AUTHORISED is yes), quantity and price limits, allocation must be the same customer and fit the credit and amount due.
* Fix 4: Workers logs on, invocation logs off. One log line per service token call (route, client id, status, address; no body or query). First address a token is seen from is learned, any later new address raises a Teams card "New address used the FileMaker service token". Stored in R2 key security/service-ips.json.
* Fix 8 part: apps. custom domain listed in wrangler; address lookup User-Agent no longer carries an email.
* Worker support for a separate Xero token: var XERO_CLIENT_IDS. When set, those tokens can only call /api/calendar/xero/ and the reminder token cannot. Unset means no change.

Waiting on Greg (queued last, none blocks other work):
1. Create a second Access service token "EliteFM Xero" (Zero Trust, Access, Service Auth, Service Tokens, 1 year). Put the secret straight into a new FileMaker settings field and your password manager, never in chat. Give Claude only the client id (ends .access). Then Claude adds it to the policy of the "EliteFM calendar API" Access app and sets XERO_CLIENT_IDS. FileMaker Xero scripts then use the new token.
2. Cloudflare dashboard, My Profile, API Tokens: edit the Elite cloud token and remove Access: Apps and Policies Edit. Greg gives it back only for a planned Access change.
3. Staff policy: create an Access group of current staff (or a Microsoft 365 security group) and change the "Email domain" policy to it; check Zero Trust, Settings, Authentication shows one Microsoft Entra ID provider tied to the Elite tenant ID. Claude can make the policy edit when Greg confirms the list.
4. FileMaker (EliteFM thread): the secret fields on no layout, no verbose cURL options or dialogs showing headers, placeholder secrets in the local ADK copies, rotate both tokens at go live.
