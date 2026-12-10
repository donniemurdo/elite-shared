# Elite Apps and Systems: handover note

Last updated: 10 December 2026.

Read this before starting any piece of work. At the end of each piece of work, update the Done, To do, Infrastructure and Open sections, add a line to the change log, and change the existing line rather than adding a competing one. Where this note and a repo disagree, the repo wins; fix the note.

## How we work

This is the working method unless a better way comes up (Greg, 2026-10-23).

* **GitHub is the link** between this project (claude.ai) and Claude Code in VS Code on Greg's Mac. There is no live sync between them.
* **Pull before, push after.** Every session pulls the repos before starting and pushes when done, so both sides see the same code.
* **This note is the shared memory.** Claude Code on the Mac does not see the project chat or its memory. Each repo's `CLAUDE.md` points here and to `design/`.
* **Where work happens:** FileMaker work in VS Code with agentic-fm on Greg's Mac. App and Cloudflare work in this project.
* **Remote Control:** a project thread can run Claude Code on Greg's Mac by Remote Control, with Greg's approval, when a task needs the Mac.
* **EliteFM:** its `CLAUDE.md` is left as it is because agentic-fm relies on it, so it does not point here. When FileMaker work affects the survey apps or this note, update this note as well.

## 1. Ownership

This project owns the code, the Cloudflare setup, the repos, tests and this note. For anything outside the code (Cloudflare settings, R2, Access, Teams, GitHub): do what the tools allow, otherwise give Greg exact steps or commands and track it in section 9 until Greg confirms it is done.

At the end of every piece of work Greg gets: the changes on GitHub (a PR per repo, no zip needed, Greg 2026-10-23), and this note brought up to date.

## 2. About Greg and the goal

Greg is a director at Elite Contract Furniture, Glasgow (B2B contract furniture, family business since 1954). Goal: AI built apps for the business, made as and when needed, linked so information is entered once, with an excellent and consistent UI.

Target architecture: FileMaker is the central system and holds all information.

```
Survey apps (phones, offline first)  ->  FileMaker (sale and order)  ->  Xero (invoicing)
```

* Xero only ever receives data from FileMaker (EliteFM Roadmap Phases 3 and 4).
* Match companies by ID, never by name (CompanyID in FileMaker, XeroContactID for Xero).
* Every supplier and product has its own FileMaker code, so importing jobs from FileMaker is not simple. Check the DDR before proposing links.

## 3. Apps and repos

| App | Repo | Status |
|---|---|---|
| 2026-12-09 | Security review of the elite-apps Worker (docs/worker-security-review.md). Fixed and deployed from survey repo [PR 13](https://github.com/donniemurdo/elite-softfurnishing-survey/pull/13) branch claude/worker-security-fixes (version 22958687): calendar PATCH and DELETE only touch events in category Quote chase; CSRF check on all /api/ changes (foreign Origin or cross site Sec-Fetch-Site refused, JSON content type required); CSP, X-Frame-Options, HSTS on all pages. Not changed: Access policy and rate limit (infra item 9, Greg). Remaining low findings 4 to 8 open. |
| Soft furnishings survey (curtains, blinds, pelmets, voiles, hardware) at the root of measure.elitecontractfurniture.co.uk, office admin page at `/admin/`, the Worker | [donniemurdo/elite-softfurnishing-survey](https://github.com/donniemurdo/elite-softfurnishing-survey) (private; the zip folder is named elite-curtain-survey) | In build, focus |
| Bed survey at `/beds/` | [donniemurdo/elite-bed-survey](https://github.com/donniemurdo/elite-bed-survey) (private) | Backburner |
| EliteFM (FileMaker) | [donniemurdo/EliteFM](https://github.com/donniemurdo/EliteFM) (docs plus XML snapshots of the files in XML/, .fmp12 and Local Files not in git) | In build, focus. Phase 1: quote PDF and email tested by Greg 2026-12-04; View Quote and Send Quote buttons, Sent lock, delivery address picker and the quote side of customer delivery built the same day in the local files, Greg to test. Quote lines table rebuilt, then the quote page makeover built 2026-12-04 (status stepper, summary boxes, tabs, Heading, Note and Subtotal lines), line history, filter chips, line card redesigned to match, awaiting Greg's sign off. Company page restyled 2026-12-06 with Addresses, Documents (file uploads such as credit applications), Activity KPIs and a richer Quotes list, Greg to test. XML snapshot XML/261204. Resume point in its Docs/STATUS.md "Next session". |
| Shared files (this repo) | [donniemurdo/elite-shared](https://github.com/donniemurdo/elite-shared) | Handover note, `design/`, `docs/` |

**EliteFM:** do not copy its rules here. Read its own files first:
[CLAUDE.md](https://github.com/donniemurdo/EliteFM/blob/main/CLAUDE.md),
[Docs/STATUS.md](https://github.com/donniemurdo/EliteFM/blob/main/Docs/STATUS.md),
[Docs/ROADMAP.md](https://github.com/donniemurdo/EliteFM/blob/main/Docs/ROADMAP.md),
[Standards/FileMakerStandards.md](https://github.com/donniemurdo/EliteFM/blob/main/Standards/FileMakerStandards.md) (since 2026-12-07 a short index; the standards are in `Standards/topics/`, older STATUS entries in `Docs/status-archive/`. Read the index, then grep or open only the file you need; never read them whole).
Built by Greg with Claude Code and agentic-fm on his Mac (`/Users/gwins/Development/FileMaker/EliteFM`). Since 2026-12-04 Claude edits local copies of Elite_UI and Elite_Data through the Claris ADK (FileMaker Cloud blocks ADK schema access); the Cloud files are live and are never edited. Uploading the local copies back replaces the live files: strip the ADK components and re-encrypt first. Hosted on FileMaker Cloud. Don't build ahead of the roadmap phase gates without Greg's OK.

**Priorities:** EliteFM and soft furnishings first. Bed survey on the backburner. Survey to FileMaker link: agree the design now, build later.

## 4. How the survey apps work

**Hosting and deploy**
* One Cloudflare Worker, `elite-apps` (renamed from elite-surveys on 2026-12-09), serves both apps. `run_worker_first` is on, so the Worker handles every request. workers.dev and preview URLs are off on purpose.
* The bed app is not deployed from its own repo: copy its files into `public/beds/` of the soft furnishings repo and deploy from there.
* Release: `./build.sh` (joins `app/` parts into `public/index.html`), bump the cache name in `public/sw.js` and `APP_VERSION` in `app/_p6.js` to the same number (live is v19, deployed 2026-10-27 11:43 UK, version 99998b87; main matches live), run `npm test`, then `npx wrangler deploy`. Phones only update after the cache name changes. There is an in app update banner, and a sign out and update screen that requires a saved draft file first.
* Deploys can run from the project cloud environment (scoped Cloudflare token). Any deploy needs Greg's go ahead, and anything that might break the live app on site is flagged before shipping.

**Apps**
* Offline first: service worker, localStorage, photos in IndexedDB. The service worker skips `/api/`, `/beds/`, `/curtains` and `/admin`.
* Export: Excel only (ExcelJS), no CSV. The admin Excel download needs `exceljs.min.js` in `public/admin/`.

**Storage (R2 bucket `elite-surveys` in the EU jurisdiction, bound as `SURVEYS` with `"jurisdiction": "eu"`)**
* Any wrangler command on the bucket needs `--jurisdiction eu` (for example `npx wrangler r2 object get elite-surveys/measures/all.json --jurisdiction eu --remote --pipe`). Without it wrangler looks for a bucket that no longer exists.
* Surveys: `curtains/<email slug>/<id>.json` plus `.prev.json` copies.
* `bymeasure/<id>.json` pointers so a fitter loads the latest survey for a job whoever saved it. From v18 the pointer holds a revision number (`rev`) and device id: phones send `X-Base-Rev`, a stale save gets 409 and the phone merges room by room (a room changed on both sides is kept twice and shows as a possible duplicate). Saves without the header (v17 phones) are not checked.
* `review/<id>.json` (v18): short summary from the last save (counts, missing items, size checks, snags) for the admin job form and Teams cards.
* Jobs: one object, `measures/all.json`, written with an etag check and retry; previous copy in `all.prev.json`. Fine for hundreds of jobs; move to D1 if it grows.
* People list (from PR #3): `people/all.json`, previous copy in `people/all.prev.json`.

**Login**
* Cloudflare Access with Microsoft Entra (M365). The Worker also verifies the Access token itself and fails closed.
* `wrangler.jsonc`: `TEAM_DOMAIN`, `POLICY_AUD` (one or more Access app audience tags, comma separated), `ALLOWED_DOMAIN` (elitecontractfurniture.co.uk), `ADMINS` (greg), `OFFICE` (betsy, greg; Amen removed 2026-12-07).
* Staff already signed in to M365 get in without a prompt (expected).
* Live since v14 (PR #3 carried in PR #4): `ADMINS` and `OFFICE` see every job and use `/admin/`. Everyone else sees only jobs where they are measurer or fitter (no change history), can only change status on those, can only open the survey for those, and is sent away from `/admin/`. Only `ADMINS` edits the people list at `/admin/people.html`; office reads it for the job form dropdowns. Someone outside the company domain gets in only while Active in the people list (and only if Access lets them in); they cannot open `/beds/` or bed backups.

**Jobs**
* One job can have a measure visit and a fit visit. Fit only jobs (`fitOnly = '1'`) have no measure visit; the client supplied sizes.
* Each job keeps a change history (who changed what).
* Fields: customer, site, postcode, ref, contact, phone, email, measure date and time, measurer, fit date and time, fitter, supplier, access and parking notes, notes for the measurer, notes for the fitter, status, fit status.

**Teams**
* A Teams Workflow ("Send webhook alerts to a chat") posts adaptive cards with an @mention of the measurer or fitter into the group chat Measure & Fit (4 people) when a measure or fit is booked or changed, or a job is cancelled.
* From v18 also: Measured (who, counts, what is missing or to complete, link to admin), Fitted (items ticked, snags), Measure or fit reopened, On hold. No mention on these; they are for the office.
* Worker secret `TEAMS_WEBHOOK_URL`. The link is the secret: never print it. The admin form has a tick box to skip the message per save.

**Address lookup (admin)**
* Free OpenStreetMap by default: postcode gives streets, the user types the house number. Cannot list house numbers or find many businesses.
* Optional `GOOGLE_MAPS_KEY` secret switches to Google Places (better results, small cost).

## 5. Design and brand

* The brand PDFs are the source (Greg, 2026-10-23). All colours, fonts, buttons, forms and logos come from the shared design file: [design/elite-design.md](design/elite-design.md), tokens in `design/elite-brand.css`, logos in `design/logos/`. Do not invent styles; add anything missing to the design file first.
* Elite CF for all internal apps; Beds and FF&E styling only on what those customers see. Each app keeps its own copy of the CSS and fonts so it works offline.
* Light theme only.
* Soft furnishings app and admin pages use the brand since v14 (Poppins and Lato bundled, navy bar, olive #686D1E main buttons, logos). New components there: top bar with menu sheet (sign out in its own last section), job card with step list, segmented tap buttons for lists of 4 or fewer, "choose one" flag on blank critical fields. The bed survey still uses the old styling.

## 6. Done

**Soft furnishings survey and admin (previous chat)**
* Full UI redesign with hub tiles and accordions.
* Jobs start screen with search and filters (today panel, mine, type, date).
* Office admin page: job form, duplicate, history, Excel download, New measure and New fit buttons, filters, address lookup.
* Fit visits show the survey the measurer entered. Fitter notes at job level only.
* Track or pole width as the default measurement with optional window width; rail suggestion inside the Window and wall section.
* Window type help with a casement default.
* Fit completion screen (tick each item, snag notes, job photos, fit notes, customer signature) feeding the Excel job sheet.
* Checks before Mark as measured and Mark as fitted. Size sanity warnings.
* Visible backup status on the job screen. Call and Directions buttons. Update banner. Access and parking notes. Change history. Teams notifications. Security assessment.

**This project (2026-10-23)**
* Both survey repos pushed to GitHub, private (infra item 5).
* Cloud environment set up with a scoped Cloudflare token (expires 2027-10-23); read access to the Worker, secrets, R2 and the zone verified. Write access not proven until the first real deploy.
* Shared design file drafted from the brand PDFs.
* Survey to FileMaker data flow design agreed in principle: [docs/survey-to-filemaker.md](docs/survey-to-filemaker.md). Key: every measure comes from a FileMaker quote and is keyed by its Q- number (S- once ordered, same serial); FileMaker pushes quote and client data to the Worker so a Q- number fills in the client; FileMaker pulls finished surveys every 15 minutes via a server schedule under Greg's Claris ID (re-save yearly). No extra Claris licence needed. Jobs are created explicitly by the office (FileMaker checkbox or admin page, Measure or Fit only, one job per Q- number). Nothing built.
* Survey review and quoting recommendation: [docs/survey-review-and-quoting.md](docs/survey-review-and-quoting.md). Office reviews each item and clears warnings on a new admin review screen; only Checked surveys go to FileMaker; supplier, product and fabric are picked and priced in FileMaker on a new allocation card off the quote (not on the web page, because FileMaker owns the catalogue, codes and costing). Greg's answers recorded 2026-10-23 (Curtainwise costs fabric metres and making; that send lives in FileMaker). Nothing built; remaining decisions in section 11.
* This shared repo and note created.
* Tests fixed: `npm install`, then `./build.sh && npm test` runs all 7 files from the repo (Playwright for app and admin, Node for the Worker).
* People list, own jobs only and external user support (soft furnishings [PR #3](https://github.com/donniemurdo/elite-softfurnishing-survey/pull/3), live in v14). Measurer and fitter fields are dropdowns from the list, sales reps appear as measurers, "Someone else..." for a one off.
* Release v13 (soft furnishings PR #1, live 2026-10-23, version 547e2eaa): office notes (access and parking, notes for the measurer or fitter) shown in full in a Kiwi "Read before you start" box at the top of the job screen, plus a "Notes, read first" chip on job list cards; phone and pin icons on Call and Directions; admin New measure shows only measure fields and New fit only fit fields (Edit and Duplicate show all).
* Release v14 (soft furnishings [PR #4](https://github.com/donniemurdo/elite-softfurnishing-survey/pull/4), live 2026-10-23, version c169667a, includes PR #3): app style redesign per the UI plan (top bar, menu top right with sign out in its own section that saves first, new job home with job card and steps, tap buttons for short choices, brand fonts, colours and logos, admin side navigation); heading, lining, drop reference and blind fit start blank and are flagged; fabric allocation removed from the app (FileMaker does it), a "fabric chosen by the customer" note kept; all sizes in cm with one decimal, mm surveys converted once on load (phone, cloud, draft file), Excel headings in cm.
* Release v15 ([PR #5](https://github.com/donniemurdo/elite-softfurnishing-survey/pull/5), live 2026-10-23, version ff4b203e): fixed users being stuck after the 24h Access session expired (service worker served the cached page so the login never appeared; pages now network first with offline fallback, `/signin` route and Sign in button). Office only Fabrics and Allocate fabrics screens restored as an interim until the new FileMaker allocates fabric (confirmed by Greg 2026-10-23). The app needs no FileMaker link: Q- ref optional, jobs entered by hand.
* Release v16 ([PR #6](https://github.com/donniemurdo/elite-softfurnishing-survey/pull/6), live 2026-10-23, version c6ebff7d): Supplier data Excel and CSV leave out client details and all notes, name the file by job ref, and add a Location column (room and window) per item; it is the file the office sends Curtainwise until the new FileMaker produces it. New test `tests/tsup.mjs`.
* Release v17 ([PR #7](https://github.com/donniemurdo/elite-softfurnishing-survey/pull/7), live 2026-10-23, version dcdd5935): People page email box no longer loses focus after the first character; the External label shows only for a complete outside email.

* Release v18 ([PR #8](https://github.com/donniemurdo/elite-softfurnishing-survey/pull/8), deployed 2026-10-26 18:03 UK, version d0bc02b2): fixes from the first day of testing. Choice buttons (control side and others) fixed: their `wrap` class clashed with the page `.wrap`. Ceiling drops take off a track deduction by heading (wave and pinch pleat 3 cm, pencil 1 cm, other headings 0, editable in Settings), separate from the floor gap. "Flooring not fitted yet" on to floor drops, flagged as needing completion until a flooring thickness is entered. Window and wall puts the calculated rail or pole size into Rail or pole width; a different size already there is kept with a warning. Admin job form shows the saved survey summary and Open full survey (phone app read only at `/?review=<job>`). Teams cards for measured, fitted, reopened, on hold. Two people on one job merge instead of last save wins. Mark as measured or fitted backs up first. Excel shows each deduction and a "How the drop was worked out" column. A room number that appears twice (merge or keyed twice) is an issue on the Check screen, admin summary and Teams count, and flagged on every line of the office Excel so it is not ordered twice. New tests `t18.mjs`, `t18w.mjs`.

## 7. To do next (in this order unless Greg says otherwise)

1. v18 is live (2026-10-26 18:03 UK). Greg checks it on 2026-10-27 before v19 goes out: a Measured card in Measure & Fit, Hotel Du Vin on the admin page (its copy is from v17, so the summary shows once David saves again on v18). Ceiling drops on existing surveys read shorter by the track deduction.
   v19 live 2026-10-27 ([PR #9](https://github.com/donniemurdo/elite-softfurnishing-survey/pull/9)). Also in v19: track deduction defaults 2 cm wave and pinch, 0 cm pencil (saved settings reset once, `set.trkV`); operation defaults to hand drawn; opening a job loads the latest cloud copy (merges if changed on both); closing a job (switch or back to Jobs) saves to the cloud first, the switch box only shows if that fails. Office review: Edit survey on the admin page (app at `/?review=<job>&edit=1`, Save changes, every field change logged in `checks/<job>.json`), Checked, correct per warning, Mark survey as checked (Teams card; shows as needing checking again if saved after). Measurers can no longer unmark measured (worker 403). Scope: blind chains and safety devices (item 4), office review (item 5), and locking: once marked measured the measure survey locks on phones, flagged items stay editable until answered then lock, no notes or photos added unless the office unlocks; only Greg and office unlock (Reopen). Fit completion still works on a fit visit (Claude's reading, told to Greg).
2. People list: live in v14. Greg opens `/admin/people.html` and adds David MacFarlane (measurer) and any fitters and reps. Until someone is in the list, the office uses "Someone else..." on the job form. Measurers now see only their own jobs.
3. Scot Rigby (external measurer and fitter, emailed PIN, deferred until near his first job): Greg adds him on the People page, then sets up Access as in section 9 item 2. The Worker side is already in PR #3.
4. Blind child safety:
   * Applies to every internal blind with a chain or cord (BS EN 13120:2009+A1:2014; BBSA says supplying or fitting a non compliant blind is illegal). Checked 2026-10-26.
   * Hanging height per blind (floor to top of blind).
   * Chain length to order = hanging height minus 150 cm, rounded down to 1 cm, so the bottom of the chain is over 1.5 m from the floor. The app must never allow a longer chain (Greg). Chains are made to measure.
   * Warnings only, never block (Greg): hanging height missing, no safety device, chain under 50 cm, hanging height 150 cm or less.
   * Required safety device per chain operated blind: tensioner fixed to wall, breakaway, or chain break.
   * All of it in the Excel export.
   * Excel (the blind maker) already takes Install Height and calculates Control Length: hanging height feeds Install Height, and our chain length becomes a check against theirs.
5. Survey review: critical choices start blank (done in v14); next a shared warning rules file, survey locks after Measured; then the admin review screen with edits, warning clearance and Mark as checked. Steps A and B in [docs/survey-review-and-quoting.md](docs/survey-review-and-quoting.md) section 7. No FileMaker change.
6. Later: FileMaker format Excel export (Greg supplies the format), cloud backup for the bed survey, Curtainwise column template, possibly an import of jobs from FileMaker (check the DDR first). Survey to FileMaker stage 0 (UUID survey ids, revision counter) fits here, see section 10.
7. Claude AI (plan [docs/ai-plan.md](docs/ai-plan.md), 2026-12-07): after Greg's go ahead and infra item 8, build the Worker `/api/ai/extract` route, test on 10 real supplier PDFs and 5 large acknowledgements, then the FileMaker review card. Nothing built yet.

## 8. Rules

* Never ask Greg to paste secrets, passwords, keys or tokens into chat. Secrets are set with `npx wrangler secret put`. Never print secret values in notes, logs or commits.
* The Entra client secret must never be repeated anywhere; rotate it if it ever appears.
* Keep all repos private.
* Cloudflare Access: the cloud token has Access Apps and Policies Edit (Greg, 2026-10-23). Claude changes Access only when Greg asks, and reports exactly what changed. The measure app is a zone level Access app (`/zones/<zone>/access/apps`; the account level list shows nothing). Other security settings stay Greg's; give him steps.
* Never delete data, buckets or files without asking first and saying exactly what will be lost.
* Say before shipping if something might break the live app measurers use on site.
* If a request could mean two things, ask one short question.
* Check the repos and this note before building. Reuse the existing login, storage, admin and Teams setup, and keep every app consistent with the shared design file.
* Style: short and structured, no flattery, say plainly when something is wrong. Emails and documents for Greg: avoid hyphens where possible, no sign offs.

## 9. Infrastructure actions (tracked until Greg confirms)

| # | Action | Who | Status |
|---|---|---|---|
| 1 | Move R2 bucket `elite-surveys` out of North America. The `--location weur` hint is ignored when a bucket name is reused, so the bucket was recreated in the EU jurisdiction (Greg's choice), same name. Cloudflare places it in EEUR; data is guaranteed to stay in the EU. 11 test objects deleted, old bucket deleted, Worker redeployed with the EU binding, write and read checked. | Claude | **Done and confirmed 2026-10-23.** Real cloud backups from Greg's phone landed in the EU bucket on v13 (10:46 UK) and on v15 (11:09 UK, cm format). |
| 2 | Cloudflare Access: Microsoft for staff, emailed PIN for Scot only. **Staff part done 2026-10-23:** the measure app (zone level Access app) allows one login method (Microsoft) with Instant Auth on; Greg confirmed a private window goes straight to Microsoft. **When Scot is added, two options (Greg to choose; recommended A):** A) separate address `fit.elitecontractfurniture.co.uk` on the same Worker with its own Access app, One time PIN only, policy allows only Scot's email; Claude can create it (token has Access edit) and adds the route and its audience tag to `POLICY_AUD`. Staff app untouched. B) same address: re-tick One time PIN, add a policy allowing only Scot's email with login method One time PIN, require Microsoft on the staff policy, turn Instant Auth off; staff then see a two button login screen. | Claude when Greg asks | Staff part **Done 2026-10-23**. Scot part open: A or B not chosen, deferred until near his first job |
| 3 | Teams: `TEAMS_WEBHOOK_URL` is already set as a Worker secret (seen by the 2026-10-23 deploy check). Still to do: live test with a real booking; a card should appear in Measure & Fit with the measurer mentioned. | Greg tests | Open, live test unconfirmed |
| 4 | Measurers move to the new address (save a draft file first, then re add the Home Screen icon). Bed app is at `/beds/`. Retire the old morning-queen-dc99 workers.dev address. | Greg and measurers | **Done 2026-10-23.** David uses the new address; Greg deleted the morning-queen-dc99 Worker (checked: only elite-surveys remains, its workers.dev and preview URLs are off). Its unused Access app was deleted too (Greg's OK); only the "measure" Access app remains |
| 5 | Push both repos to GitHub (private). | Claude | **Done 2026-10-23** |
| 6 | Optional: Google Places key for address lookup (`npx wrangler secret put GOOGLE_MAPS_KEY`). | Greg | Open, optional |
| 7 | Measurers see only their own jobs (Greg, 2026-10-23): built in PR #3, live with the combined UI release. Still unanswered: import jobs from FileMaker? | Greg | Open |
| 8 | Claude AI: company Anthropic Console account (company mailbox, not Greg's own Claude login), $50 credit, $75 monthly limit, workspace "Elite apps", key `elite-surveys-worker` put straight into Worker secret `ANTHROPIC_API_KEY`. Steps in [docs/ai-plan.md](docs/ai-plan.md) section 8. | Greg | Open |
| 9 | Security review fixes (2026-12-09, [docs/worker-security-review.md](docs/worker-security-review.md)). Cloudflare steps for Greg, Claude's token cannot do them: (a) DONE 2026-12-09 16:55 (Greg, via Claude in Chrome): Access app "EliteFM calendar API": edit policy "EliteFM FileMaker service token", change the rule from Any valid service token to Service Token = EliteFM FileMaker; (b) rate limit: done in the Worker instead (30 calls a minute per service token, binding CAL_LIMIT, 429), because the Pro zone's 2 rate limiting rules are both used; (c) DONE 2026-12-09: measure Access app cookie changed from SameSite unset and HTTP Only off to SameSite Lax and HTTP Only on (session still 24 hours). Still to confirm: FileMaker reminder create and delete, and a private window sign in. | Greg | Open |
| 10 | Quote reminders into Outlook (Greg chose Graph via Worker, 2026-12-09): Entra app with `Calendars.ReadWrite`, scoped to the rep mailboxes, Worker secrets and vars, and an Access service token for `/api/calendar` only. Worker code written, not deployed. Steps in [docs/calendar-graph-setup.md](docs/calendar-graph-setup.md). | Greg (Entra, Access), Claude (deploy, FileMaker) | **Worker side done and tested 2026-12-09** (create, move, delete in Greg's calendar). Entra app has no Graph grant; Exchange RBAC for Applications scope "EliteFM reps scope" (group "EliteFM reps") holds the permission. Access app "EliteFM calendar API" on /api/calendar (service auth, any valid service token; Worker accepts only client id 344c…7212.access), WAF skip rule first in custom rules, Worker elite-apps. Service token and Entra client secret expiries to diary (about 2027-12-09). CALENDAR_REPS is the five reps; FileMaker now uses the Worker for reminders. **Quote email drafts (Greg chose Graph draft, 2026-12-09):** new Exchange RBAC assignment "Application Mail.ReadWrite" for the EliteFM calendar service principal, same scope "EliteFM reps scope" (Greg's mailbox in scope, amen@ out). No Mail.Send, nothing in Entra. Worker route POST `/api/calendar/drafts` (`src/maildraft.js`, deployed; PDF max 3 MB) creates the HTML draft with the PDF in the rep's Drafts. Reason: new Outlook (Mac and Windows) ignores X-Unsent in an .eml and opens it read only with Import. Windows (Betsy) behaviour of opening Outlook is untested. |

## 10. Known issues and gotchas

* Never deploy from a branch whose `wrangler.jsonc` lacks `"jurisdiction": "eu"` on SURVEYS: wrangler silently creates a new North America bucket instead (happened once on 2026-10-23).
* Tests: run `./build.sh && npm test` after every change. On a new machine run `npx playwright install chromium` once.
* `wrangler deploy` silently creates a missing R2 bucket in North America. If the `jurisdiction: eu` line is ever lost from `wrangler.jsonc`, the Worker binds to a new empty bucket and the job list looks empty.
* Expired Access session (24h) leaves users stuck: `sw.js` serves navigations cache-first, so the Access login never shows and the app says "Sign in again with signal". Workaround: open `/admin/` (the service worker skips it, so Access prompts). Fix handed to the release thread (2026-10-23): a `/signin` route and button, or network-first navigations.
* R2 location hints only work the first time a bucket name is ever created. To move a bucket again, use a new name or a jurisdiction.
* `fitOnly` is handled by its own line in `cleanMeasure` and is not in the `MFIELDS` list.
* Fit completion photos are job level, not per item.
* `APP_VERSION` and the service worker cache name are separate; keep them on the same number (v17 and `curtain-survey-v17` from release v17).
* Surveys started without a measure get a 4 character random id: not safe as a key in FileMaker. Needs a full UUID (integration stage 0). Job surveys have a revision counter from v18; surveys without a job do not.
* A phone or browser holding a job opened before v18 has no revision. Before v18.1 its save skipped the two person check and replaced the job's survey (Hotel Du Vin, 2026-10-27 09:59: Greg's browser saved a blank copy; David's copy was untouched and the pointer was put back). From v18.1 it sends X-Base-Rev -1, is refused if anything is saved, and merges first.
* Merge (v18) works room by room. Two people in the same room both get kept, and the office picks one. The track deduction for headings other than wave, pinch and pencil is 0 until Greg says otherwise.
* Photos upload inline as base64 in one request (up to 40 MB), which fails on poor signal. Split into one upload per photo.
* Bed survey has no cloud upload at all.
* EliteFM on FileMaker Cloud: the Claris ADK sees the open files but cannot read or change their schema (Cloud refuses it), so ADK work needs local copies. Get them from Admin Console > Backups > Download Backup, then Backups > Backup Message Center > Download (zip); this does not close the live file. The Databases tab Download only works once the file is closed, and the file arrives through the notifications bell, which is why it looked like it did nothing. Raise a Claris case only if no message appears in the Backup Message Center.
* Soft furnishings app works in mm; Greg wants cm everywhere (one decimal), to change with the review work.
* Soft furnishings app pre-fills critical choices (blind fit "Inside the recess", drop "Track to floor", pencil pleat, lined). Defaults look like measured answers. The app also computes sizes only, no fabric metres.
* Brand mismatches in the soft furnishings app: 11 listed in [design/elite-design.md](design/elite-design.md) section 6. To fix against the design file.

## 11. Open decisions

**Survey to FileMaker** (details in [docs/survey-to-filemaker.md](docs/survey-to-filemaker.md) section 9): all decisions agreed 2026-10-23. Decision 1 changed the same day: only surveys checked and sent by the admin team go to FileMaker.

**Survey review and quoting** (details in [docs/survey-review-and-quoting.md](docs/survey-review-and-quoting.md) section 8). Agreed 2026-10-23: warnings reviewed and cleared on the web admin page only, Missing and Check kinds, each cleared on its own; admin team sends checked surveys to FileMaker with a button; grouping of quote lines done in FileMaker after fabric allocation; critical choices start blank on the phone; Curtainwise returns fabric metres and making cost, and the send to Curtainwise lives in FileMaker (fabric per curtain with roll width and pattern repeat); roller blinds made by Excel (excelgb.com, Blindata portal) and priced there by the admin team, costs typed into FileMaker; roman blinds made by Curtainwise; no bulk clear of warnings; office can edit measurements, every change tracked. Still open:
Also agreed: everything in cm (one decimal allowed), and Curtainwise CSV or Excel exports are imported into FileMaker, matched by Q- number and Location, confirmed by the office.
1. What input format Curtainwise wants from us; a sample of their CSV or Excel export for the import mapping.
2. Excel (rollers): keyed by hand, sizes in mm, Q- number in Customer Reference. Measure To: Recess Size for inside the recess (Excel deducts, send recess as measured, app roller deduction stays 0), Blind Size for outside (send our order size); Cloth Size unused. Excel calculates control length from install height. Recommended: printable roller list from FileMaker.
3. `FabricDesignRanges` has no roll width or pattern repeat (Greg, 2026-10-23). To add in EliteFM: `RollWidth` and `PatternRepeat`, Number, cm, on `UI_Fabric_Edit_Card`. On the EliteFM roadmap, not gated.

**Claude AI** ([docs/ai-plan.md](docs/ai-plan.md) section 10): Greg's rule (2026-12-07): the business AI must not use his own Claude account, history or memory; separate company API account, stateless calls. Open: processing region (global under the DPA recommended; Anthropic has no EU only option, AWS Bedrock EU is the alternative); model (Opus 5.5 recommended to start); who may use it first (office and admin recommended).

**Design:** nothing open. Bed survey uses Elite CF; no SVG logos exist, the PNGs in `design/logos/` are the masters ([design/elite-design.md](design/elite-design.md) section 8).

**Terms and conditions** (review 2026-12-04, [Claude Doc](https://claude.ai/artifact/Xfv5diqffc3KF3qAV7bf83)): website terms and refunds policy reviewed against how Elite now works and UK and Scots law. Not legal advice; a Scottish solicitor checks the final version. Main findings: consumers (Retail Beds) are covered but the terms are business only; no Scots governing law clause; payment (100% on acceptance) does not match invoicing per delivery; no clauses on delivery service levels, made to measure, installation or blind safety (BS EN 13120); terms and refunds page contradict on cancellation and damage reporting. Payment decided (Greg, 2026-12-04): account customers on their account terms, no account means full payment in advance on pro forma. Cross checked 2026-12-04 against supplier terms (NaughtOne, Parker Knoll, Cult, fabric houses) and Scots law: added tolerances and natural materials, order checking, warranty period, supplier charges passed on, 2 Business Day damage reporting. Curtainwise and Excel publish no trade terms; Greg to ask them for terms and tolerances. Supplier cancellation and storage charges passed on (Greg, 2026-12-04). Consolidated draft v2 with all clauses renumbered and 16 overlaps or conflicts resolved: [Claude Doc](https://claude.ai/artifact/KMnafEbQaFBVWKmMv7yBiD); its last table lists the bracketed figures Greg still has to confirm (consumer terms, reporting period, cancellation window, order acceptance, retention of title, storage, failed delivery charge). The final text goes in `AppSettings::QuoteTermsText` for the quote PDF. Website not changed.

**EliteFM:** see [Docs/STATUS.md](https://github.com/donniemurdo/EliteFM/blob/main/Docs/STATUS.md) "Next session". Old system compared on 2026-12-03: [Docs/OLD_SYSTEM_GAP_LIST.md](https://github.com/donniemurdo/EliteFM/blob/main/Docs/OLD_SYSTEM_GAP_LIST.md). Greg to decide which old functions not on the roadmap to keep (suggested: needed for quote to invoice, parallel, retire), and the Copy Quote actions A to D in section 2 of that file. Elite_UI and Elite_Data XML exports still needed to confirm the new side (compared from the 2026-11-13 parse). Sales orders: Greg to answer section 7 of EliteFM Docs/SALES_ORDER_PROPOSAL.md (structure, payments tracking, block Back to Draft once ordered, commission tick, payment terms list). Survey import is not on the EliteFM roadmap; no FileMaker survey tables before Greg's go ahead and the Phase 1 gate.

**EliteFM purchasing and Xero (2026-12-09):** Greg answered the purchasing decisions; Xero PO and bill matching designed in EliteFM Docs/PURCHASING_PROPOSAL.md section 12 ([PR 32](https://github.com/donniemurdo/EliteFM/pull/32)). FileMaker owns POs and pushes them to Xero via the Worker; bills stay in Xero, created from the PO, and are pulled back and matched on a PO number line. Decided X1 to X6 (Greg, 2026-12-09): FileMaker emails the PO PDF; PO- prefix continuing the old system sequence (not Xero's PO-0044); bills entered in Xero only (accountants' source of truth); £1 per PO tolerance plus Price differs on every line and a supplier price variance list; Received not billed after 30 days; old open POs imported at go live after Greg closes the ones open by mistake, keeping their bare numbers in Xero (only new POs use PO- in Xero). Quarterly stock take to be designed from scratch in its own thread to an accountant's standard (Greg, 2026-12-09). Settlement discounts mean PO and bill totals differ; matching ignores discount lines.

**EliteFM expired quotes (2026-12-07):** open decision for Greg: should a Sent quote with no Valid Until count as expired after N days sent (suggested 90)? Today it stays Current until marked lost. The same build must still be made on the Cloud files.

**EliteFM saved products and sales packs** (Greg 2026-12-06): proposal v2 in EliteFM Docs/CUSTOMER_PRODUCTS_PROPOSAL.md on branch `claude/project-thread-f75akz`. Agreed: shared product table usable by several customers, sales packs (Meallmore bedroom set), carriage charge set by delivery address, no customer product codes. Greg OK'd the build 2026-12-06 with the recommended options. Block 1 (data) built in the local files 2026-12-06; blocks 2 to 6 wait for the sales order thread to finish its turn in the same files. New tables have default privilege set access: check before go live.

**EliteFM state at 2026-12-09 (tidy up):** purchasing schema block 1 built in the local files (PurchaseOrders, lines, line sources, history, surcharges, Xero bill mirror; no queue page, merging or Xero push yet, PO queue since built on 2026-12-10, see the line below). Quote email now makes an HTML draft in Outlook through the Worker (Graph, Mail.ReadWrite granted to the EliteFM reps scope); the .eml route was dropped. Quote status changes go through actions only, free dropdown for Greg only, sent date cleared on Draft. Payment terms default Pro forma, Account only through a trade application. New Company script built (legal name, Companies House number). Proposals written, nothing built: company groups and sites (EliteFM PR 35), trade application (PR 34), quarterly stock take (PR 33), marketing (PR 24, answers applied in PR 28). Open EliteFM PR 18 (ticks and bulk actions, includes local file work) is left for Greg to merge.

**Test data to delete or reset at go live (local files only, never on Cloud):** test POs (PO- serial test, next 1) and their lines, sources, history, surcharges and Xero bill mirror rows; test companies named Test... (Test Oakwood Hotels Ltd, Test Harbour Cafe Group, Test Meridian Interiors, Test Riverside Care Homes and the rest, with contacts and addresses); test fabrics and products, references *-TEST-nnn, example.com emails; test quotes and sales orders; reset Q-, S-, PO- serials to follow the old system. Turn off "Log in using" in File Options on both local files before any Cloud upload.

**EliteFM purchase order queue (2026-12-10, done in the local files, drafts only):** Purchasing tab on the sales order, Process POs across several sales, PO page and PO list, same item and fabric merged per supplier and destination with the sale lines kept as sources. Tested by script with throwaway data. Open: Greg has not seen the screens; no "customer supplied fabric" field, so that Into Elite rule is not built; Staff privilege set needs access to the purchasing tables before go live; next steps are sending the PO (PDF and email), statuses after Draft and receiving. Branch `claude/project-thread-blzq9k` in EliteFM.

## 12. Change log

| Date | What changed |
|---|---|
| 2026-12-10 | EliteFM purchase order queue built in the local files (Purchasing tab, Process POs, PO page and list, merged lines with sources). Cloud not touched. No infrastructure actions needed. |
| 2026-12-09 | EliteFM and elite-shared tidy up: docs PRs merged (purchasing schema block, Home tile docs), HANDOVER notes from stale branches merged (saved products block 1, Graph quote email drafts), EliteFM state and go live test data list added to section 11. |
| 2026-12-09 | Quote email: HTML .eml does not work in new Outlook (opens read only with Import), so Create email now makes a Graph draft through the Worker (`/api/calendar/drafts`, infra item 10) and brings desktop Outlook to the front with a "in Drafts" pop up; marks the quote Sent automatically once the draft exists (Back to Draft undoes). Also in EliteFM local files: payment terms mandatory (Pro forma default, Account with credit limit and days), lead time line follows terms, New Company screen with registered (Ltd) name, utility layouts got Back buttons, UI_Home_ClearSearch exit 1 fix (layout trigger scripts must exit 1). Open: Windows Outlook behaviour untested; Greg to check Mark as Sent on a real send. |
| 2026-12-09 | Calendar reminder route live on elite-apps and tested (create, move, delete). See infra item 10. Earlier entry: Quote follow up reminders (EliteFM PR 20): first built as an .ics from FileMaker (local files, 09:00 event, chase date Valid Until minus 7 or sent plus 83, Saturday to Friday, Sunday to Monday). The .ics opened in Apple Calendar, so Greg chose Graph via the Worker. Worker route `/api/calendar/reminders` and `src/calendar.js` written and tested with a fake Graph (survey repo branch claude/project-thread-em4d3w), not deployed. Setup in docs/calendar-graph-setup.md; FileMaker switch to Insert from URL waits on that. |
| 2026-12-09 | EliteFM purchasing proposal updated with Greg's answers and the Xero PO and bill matching design (EliteFM PR 32). Design only, Xero read only check, nothing changed in Xero. |
| 2026-12-09 | Worker renamed from `elite-surveys` to `elite-apps` (it now serves more than surveys). New Worker deployed from survey repo branch claude/project-thread-8remfv, custom domain measure.elitecontractfurniture.co.uk moved to it, Greg re entered `TEAMS_WEBHOOK_URL` (secret values cannot be copied). R2 bucket stays `elite-surveys` (cannot be renamed; EU jurisdiction binding unchanged). Access unchanged (tied to hostname and audience, not Worker name). `GRAPH_TENANT_ID`, `GRAPH_CLIENT_ID`, `GRAPH_CLIENT_SECRET` and `TEAMS_WEBHOOK_URL` entered on `elite-apps` by Greg (new Entra client secret named "elite-apps", expires 2028-12-08; the older "EliteFM calendar" secret can be removed). Old Worker `elite-surveys` deleted 2026-12-09 with Greg approval. |
| 2026-12-08 | EliteFM GitHub synced: PR 14 merged every open docs PR and thread branch into main (STATUS and inventory entries all kept; old budget split text from branch qk1wle dropped in favour of the current Groups proposal), PR 15 added the two Mac only STATUS commits (2166b6c, acff3d7). Branches kept. Open: Mac commit 6d67d75 (tick button position, includes XML/261208/Elite_UI.xml about 245k lines) not pushed yet, waiting for Greg to say whether the XML goes in git. Local branch claude/docs-status-ui-standards on the Mac is stale, ignore it. |
| 2026-12-07 | EliteFM expired quotes (local files, PR on EliteFM branch claude/project-thread-cjxe4d): Expired = Sent and Valid Until before today, computed only. Open quote stats count Sent and not expired. New Quotes to chase list (Current, Expired up to 60 days, older collapsed, Mark lost per row, no bulk clear). Details in EliteFM Docs/STATUS.md. Cloud files not changed. |
| 2026-12-07 | EliteFM staff roles (local files): `Staff::Role` (Admin, Sales rep, View only) and an IsSalesRep tick, `STAFF_IsAdmin` function, Low markup check is admin only. Logins entered for Greg, Betsy, Jackie, Kirsti and Marni. Juliette (View only) and Suzi (Admin) added with first name only. Amen marked inactive. Open: Juliette and Suzi surnames and emails. |
| 2026-12-07 | EliteFM delete rule (local files): anyone can soft delete, only Greg can hard delete. Option rows now soft delete. `STAFF_CanDelete` function added. Custom Staff privilege set with delete off created, no logins moved to it yet. Open: Staff set not yet tested as a real login. |
| 2026-12-07 | EliteFM docs split to cut what threads read (EliteFM PR 3, merge after PR 2): Standards index 5 KB plus 13 topic files, STATUS 18 KB current plus 5 archive files, CLAUDE.md points to the index and says read less. Moves only; two superseded blocks removed and stale built/not built headings corrected. Conflicts listed for Greg in the thread. |
| 2026-12-04 | Terms of Sale consolidated draft v2 written (22 clauses, overlaps and conflicts resolved, open figures listed). |
| 2026-12-04 | Terms review extended: supplier terms cross check and Scots law section added to the Claude Doc, with clauses C13 to C15. |
| 2026-12-04 | Terms and conditions and refunds policy reviewed (Claude Doc linked in section 11): recommended changes and suggested wording, 8 decisions for Greg, solicitor to check. Website not changed. |
| 2026-12-07 | EliteFM (local files): sales order step 2 built and tested (Create sales order with checks, low markup and blank address only warn, Back to Draft blocked while a live order exists). Checks shown as pills, low markup acknowledge (grey Low ✓, resets if price or cost changes), one pill set and tooltip rule in Standards section 20, tooltips on quote page, line card and company page. Next: Sales orders tab on the company page, then order page (step 3). Quote and order numbers start after the old system's last numbers at switch over. |
| 2026-12-06 | EliteFM (local files): sales order step 1 built, SalesOrders table (S- number, one order per quote), TOs SalesOrders_Active, SalesOrders_ByQuote, SalesOrders_Utility, value lists for status and payment terms, Utility_SalesOrders layout. Before go live: reset the S- serial (next is S-000003 after testing) and add SalesOrders to privilege sets. Sales overview and delivery calendar added as proposal section 9. |
| 2026-12-06 | EliteFM: sales order and SOC proposal written (EliteFM Docs/SALES_ORDER_PROPOSAL.md, branch claude/project-thread-gg8cve): SalesOrders header with S- number from an Accepted quote, lines stay on the quote, SOC PDF, purchasing started from the order and managed in a Purchasing section. Waiting for Greg's structure decision. |
| 2026-12-07 | Claude AI plan written ([docs/ai-plan.md](docs/ai-plan.md)): Anthropic API behind the elite-apps Worker, key as a Worker secret, FileMaker via an Access service token, separate company account (no personal Claude history), supplier PDFs first, then large supplier acknowledgements checked against the quote or order (Greg added), about £44 a month on Opus 5.5. Infra item 8 and open decisions added. Nothing built. |
| 2026-12-07 | Amen has left: removed from `OFFICE` in the soft furnishings Worker and deployed (version 91e384b5, [PR #10](https://github.com/donniemurdo/elite-softfurnishing-survey/pull/10) to bring main in line). She was not in the people list or named in the Cloudflare Access policy (the policy is by email domain). Her old email still passes the domain rule, so remove her mailbox or account in Microsoft 365 to end her sign in. Her name stays on historic records. |
| 2026-12-06 | EliteFM (local files): saved products block 1 built and tested: SavedProducts, SavedProductOptions, CustomerSavedProducts, SalesPacks, SalesPackItems, 7 QuoteLines fields (SavedProductID, last ordered check), Addresses DeliveryCharge and note, 14 TOs, 5 Utility layouts; Copy Quote clears the new line fields. Standards section 26 added. |
| 2026-12-06 | EliteFM: saved products and sales packs proposal v2 (shared SavedProducts library linked to customers with agreed prices, SalesPacks with quantity per set, Addresses delivery charge filling the quote Delivery line). Added items are normal quote lines, so sales orders and the Phase 2 BOM need nothing extra. Gap list G14 kept. Four decisions open. |
| 2026-12-04 | EliteFM (local files): bug fixed where a Sent quote trapped the cursor in the delivery address picker (trigger script returned text, error 20), blocking status changes and Finish & Close. Back to Draft button added. Quote lines table rebuilt to Greg's approved mockup (columns, checks for missing supplier, cost, colour, markup, heading subtotals, Needs attention filter). Next: quote page makeover, mockup awaiting Greg's OK. |
| 2026-12-04 | EliteFM (local files): customer delivery, quote side. One Delivery line per quote (method, carrier, service level, cost typed, markup typed), delivery arrangement on the quote, tick box merging supplier carriage into the printed delivery price. Sales rep drop down on the company card fixed (pointed at a deleted field). Queued: quote lines table redesign, proposal first. Tracking waits until after Phase 2. |
| 2026-12-04 | EliteFM: customer delivery proposal written (EliteFM Docs/CUSTOMER_DELIVERY_PROPOSAL.md): Delivery line on the quote for the charge with markup, Deliveries and DeliveryLines for tracking part deliveries after Phase 2. Awaiting Greg's answers. Copy Quote now refuses to copy into a quote that is not Draft. |
| 2026-12-04 | EliteFM (local files): View Quote and Send Quote buttons on the quote card; sending offers Mark as Sent; Sent lock (any status other than Draft locks prices, products and customer details; internal and supplier notes stay editable; back to Draft unlocks); delivery address picker from the customer's saved addresses plus "Save to list" for typed ones. Open: company Addresses tab, storing the sent PDF. |
| 2026-12-04 | EliteFM quote PDF built in the local files via the ADK: totals and "Kind regards" sign off (PDF only), T&Cs page, page 2+ header, footer with company details and page number, and `UI_Quote_SendPDF` (PDF to temp folder, mail draft to the contact). Greg to test; no button yet. |
| 2026-12-03 | EliteFM: offline copy of the old system opened locally works with the ADK (read, SQL, schema edits). ADK components installed in that copy only; never upload it as live. Elite_UI and Elite_Data local copies need the encryption password and decrypting first, and local Elite_UI must be repointed from the Cloud Elite_Data. Gap list items numbered G1 to G47 for Greg's keep, improve or drop decisions. |
| 2026-12-03 | EliteFM: old system (XML export of 2026-12-03) compared with the new files and the roadmap; gap list and Copy Quote checklist (from the old Requote script) in EliteFM Docs/OLD_SYSTEM_GAP_LIST.md. Uplift Note then Delivery Note (Greg, 2026-11-27) added to Roadmap Phase 4. ADK can't work on the Cloud hosted files; local copies via the Backups tab. |
| 2026-11-13 | EliteFM quote PDF: headings print as section bands, line rows finished (quantity, alternatives, discounts), page 1 header built with a navy logo made from the cream file (EliteFM Docs/Elite_Name_Only_Navy.png), rep email left off the quote. Delivery address lookup and delivery method logged in the EliteFM Roadmap. Next: totals and sign off. |
| 2026-10-26 | Soft furnishings v18 built (PR #8): testing fixes (choice buttons, ceiling track deduction, bare floor flag, rail size from window, admin survey view, Teams status cards, merge when two people save one job, duplicate room flag, drop working in Excel). Deployed 18:03 UK, version d0bc02b2. v19 scope agreed (blind chains, office review, locking) and built in PR #9, waiting for Greg's OK. |
| 2026-10-27 | Hotel Du Vin showed 0 rooms: a pre v18 browser copy (blank) replaced the job pointer. David's copy was safe; pointer and summary restored to it (Greg's OK). Hotfix v18.1 deployed 10:13 UK (version 5659f2fc): saves without a revision merge first. Commit 528e35c merged into the v19 branch (PR #9). |
| 2026-10-27 | Soft furnishings v19 deployed 11:43 UK (version 99998b87, Greg's go ahead): blind chains, lock after measured, office review, track deduction 2/0 cm, hand drawn default, auto load and save of jobs. |
| 2026-10-23 | "How we work" section added (GitHub is the link, pull before and push after, FileMaker in VS Code, apps and Cloudflare in the project). `CLAUDE.md` pointers added to elite-shared, elite-softfurnishing-survey and elite-bed-survey. EliteFM `CLAUDE.md` unchanged. |
| 2026-10-23 | Old morning-queen-dc99 Worker deleted by Greg and checked (infra item 4 done). |
| 2026-10-23 | Soft furnishings v17 (PR #7) live, version dcdd5935: People page email box fix. |
| 2026-10-23 | Design decisions closed: bed survey brand is Elite CF, no SVG logos (PNGs are masters), olive #686D1E confirmed. |
| 2026-10-23 | `FabricDesignRanges` confirmed to have no roll width or pattern repeat; two fields specified and added to the EliteFM roadmap. |
| 2026-10-23 | Soft furnishings v16 (PR #6) live, version c6ebff7d: supplier Excel is the Curtainwise file for now, with no client details or notes and a Location per item. Excel Measure To options recorded. |
| 2026-10-23 | Soft furnishings v15 live (PR #5): expired sign in fix, office fabric screens back as an interim. |
| 2026-10-23 | Excel roller form read: mm, own recess deductions, install height and control length, options priced per blind. |
| 2026-10-23 | Survey designs: FileMaker link is an add-on behind one Worker setting; until the new EliteFM is built the app and admin work as now with hand typed jobs and client details (Greg). |
| 2026-10-23 | Excel blind portal read: hand keyed, no upload; fields recorded in docs/survey-review-and-quoting.md section 8b. |
| 2026-10-23 | Soft furnishings v14 live (PR #4, includes PR #3): UI redesign with menu and separate sign out, brand applied, blank critical choices, fabric allocation left to FileMaker, all sizes in cm (mm surveys converted on load). Olive #686D1E buttons approved by Greg. |
| 2026-10-23 | Access: staff login confirmed Microsoft only with Instant Auth (infra item 2 staff part done). Token given Access Apps and Policies Edit; Claude changes Access only when Greg asks. |
| 2026-10-23 | Soft furnishings PR #3: people list (Greg edits), measurers and fitters see only their own jobs, external email PIN users allowed only while in the list, admin dropdowns. Not deployed. Access item 2 split into "Microsoft only now" and the Scot options. |
| 2026-10-23 | Survey review: everything in cm; Curtainwise CSV or Excel export imported into FileMaker. |
| 2026-10-23 | Survey review: Curtainwise example PDFs read (two per job, matched by Q- number and Location); no bulk warning clear; rollers by Excel (blind maker), romans by Curtainwise. |
| 2026-10-23 | Survey review: admin team sends checked surveys to FileMaker (survey design decision 1 changed), grouping in FileMaker, blinds priced via Excel by the admin team, office edits allowed and fully tracked. |
| 2026-10-23 | Survey review and quoting: Greg's answers recorded (web review only, each warning cleared on its own, grouped quote lines, blank defaults, Curtainwise returns metres and making cost, send to Curtainwise from FileMaker). |
| 2026-10-23 | Survey review and quoting recommendation written (docs/survey-review-and-quoting.md): review and warnings on the web admin page, supplier, fabric and pricing in FileMaker. Open decisions added to section 11. Nothing built. |
| 2026-10-23 | R2 bucket `elite-surveys` moved to the EU jurisdiction (location hint ignored for a reused name). Test data deleted. Worker redeployed with `jurisdiction: eu` binding. |
| 2026-10-23 | Soft furnishings: tests runnable from the repo; release v13 (notes stand out, call and directions icons, admin New measure / New fit fix) merged and live. A deploy during the bucket move briefly created a stray North America bucket; removed and redeployed with the EU binding.  |
| 2026-10-23 | Brand settled: the brand PDFs and the shared design file win over the old app colours and fonts. |
| 2026-10-23 | Survey apps pushed to GitHub. Cloud deploy access checked. Design file and survey to FileMaker design drafted. This note created, then merged with Greg's handover from the previous chat. |
| 2026-12-10 | EliteFM header buttons restyled (local Elite_UI, EliteFM docs branch claude/project-thread-3o2hip): Header Button Secondary now slate fill with light border (old border matched the navy bar); new Header Button Primary (white fill, navy text) for the one main action per header. Open: Greg's on screen check, Send SOC as main button on the sales order card, merge docs branch. |
