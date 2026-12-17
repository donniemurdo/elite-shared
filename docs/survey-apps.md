# Survey apps: how they work, history and gotchas

Status: Current reference for the soft furnishings and bed survey apps | Last updated: 2026-12-17

Moved out of HANDOVER.md on 2026-12-17 so the handover stays short. How the apps link to EliteFM: EliteFM Docs/system/12-survey-apps-link.md. Worker address is now apps.elitecontractfurniture.co.uk (measure. still works until retired).

## 1. How the survey apps work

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

## 2. Done (survey apps)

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

## 3. Survey to do (October list, kept for history; check against current repo before acting)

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

## 4. Known issues and gotchas (survey apps and Worker)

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
* Soft furnishings app works in mm; Greg wants cm everywhere (one decimal), to change with the review work.
* Soft furnishings app pre-fills critical choices (blind fit "Inside the recess", drop "Track to floor", pencil pleat, lined). Defaults look like measured answers. The app also computes sizes only, no fabric metres.
* Brand mismatches in the soft furnishings app: 11 listed in [design/elite-design.md](design/elite-design.md) section 6. To fix against the design file.

## 5. Decisions (survey apps)
**Survey to FileMaker** (details in [docs/survey-to-filemaker.md](docs/survey-to-filemaker.md) section 9): all decisions agreed 2026-10-23. Decision 1 changed the same day: only surveys checked and sent by the admin team go to FileMaker.

**Survey review and quoting** (details in [docs/survey-review-and-quoting.md](docs/survey-review-and-quoting.md) section 8). Agreed 2026-10-23: warnings reviewed and cleared on the web admin page only, Missing and Check kinds, each cleared on its own; admin team sends checked surveys to FileMaker with a button; grouping of quote lines done in FileMaker after fabric allocation; critical choices start blank on the phone; Curtainwise returns fabric metres and making cost, and the send to Curtainwise lives in FileMaker (fabric per curtain with roll width and pattern repeat); roller blinds made by Excel (excelgb.com, Blindata portal) and priced there by the admin team, costs typed into FileMaker; roman blinds made by Curtainwise; no bulk clear of warnings; office can edit measurements, every change tracked. Still open:
Also agreed: everything in cm (one decimal allowed), and Curtainwise CSV or Excel exports are imported into FileMaker, matched by Q- number and Location, confirmed by the office.
1. What input format Curtainwise wants from us; a sample of their CSV or Excel export for the import mapping.
2. Excel (rollers): keyed by hand, sizes in mm, Q- number in Customer Reference. Measure To: Recess Size for inside the recess (Excel deducts, send recess as measured, app roller deduction stays 0), Blind Size for outside (send our order size); Cloth Size unused. Excel calculates control length from install height. Recommended: printable roller list from FileMaker.
3. `FabricDesignRanges` has no roll width or pattern repeat (Greg, 2026-10-23). To add in EliteFM: `RollWidth` and `PatternRepeat`, Number, cm, on `UI_Fabric_Edit_Card`. On the EliteFM roadmap, not gated.

