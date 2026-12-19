# Elite Apps and Systems: handover note

Last updated: 17 December 2026 (cleanup: note slimmed, survey history moved out, EliteFM area docs added).

Read this first. It holds cross app facts only: how we work, where things live, rules, infrastructure and open decisions that span apps. EliteFM detail lives in EliteFM `Docs/system/`. The full note as it stood before the cleanup is kept verbatim in [docs/archive/HANDOVER-full-2026-12-17.md](docs/archive/HANDOVER-full-2026-12-17.md) (grep it, do not read it whole).

## 1. How we work

* **GitHub is the link** between this project (claude.ai) and Claude Code on Greg's Mac. No live sync. Pull before, push after.
* **The repos are the record.** Claude Code on the Mac cannot see the project chat or its memory, so every decision must end up in a repo doc. Project memory holds pointers only.
* **Where work happens:** FileMaker work in the local Elite_UI and Elite_Data copies on Greg's Mac (ADK, agentic-fm, Remote Control). App, Worker and Cloudflare work in the cloud project.
* **Local FileMaker files: one session at a time.** Two sessions at once crashed FileMaker (2026-12-16). Order of work is in EliteFM [Docs/QUEUE.md](https://github.com/donniemurdo/EliteFM/blob/main/Docs/QUEUE.md). The standing FileMaker thread is the only editor of QUEUE.md; other threads message it their queue change (Greg, 2026-12-17, after two items were lost in a merge). Worker, Xero API, docs and planning run in parallel because they do not touch the files.
* **Release:** EliteFM builds stay in the local files until the Cloud upload at go live (strip ADK parts, turn off "Log in using", re-encrypt). Worker changes deploy from `elite-softfurnishing-survey` main only.
* **Small, single goal threads**, Sonnet 5.5 by default; ask Greg before a higher model. At most 2 subagents at once.

## 2. Goal and architecture

Greg is a director at Elite Contract Furniture, Glasgow (contract furniture, family business since 1954). Goal: AI built apps for the business, linked so information is entered once, with one consistent UI.

```
Survey apps (phones, offline first) -> EliteFM (FileMaker: quote, sale, PO, delivery, invoice) -> Xero
                                         ^  |
                     Worker (Cloudflare) <--+--> Microsoft Graph (Outlook, calendar, SharePoint), Companies House, Teams
```

* Xero only receives from FileMaker. Match by ID, never by name (CompanyID, XeroContactID).
* The survey app must work fully without any FileMaker link until EliteFM is live (Greg, 2026-10-23).

## 3. Apps, repos and addresses

| App | Repo | State |
|---|---|---|
| Soft furnishings measure and fit app, office admin `/admin/`, and the Worker `elite-apps` | [elite-softfurnishing-survey](https://github.com/donniemurdo/elite-softfurnishing-survey) | Live. Address apps.elitecontractfurniture.co.uk (measure. kept until retired) |
| Bed survey at `/beds/` | [elite-bed-survey](https://github.com/donniemurdo/elite-bed-survey) | Backburner. Copied into `public/beds/` of the survey repo to deploy |
| EliteFM (FileMaker) | [EliteFM](https://github.com/donniemurdo/EliteFM) (docs only; .fmp12 not in git) | In build in the local files; Cloud holds the live old build. Go live plan: Docs/GO_LIVE_AND_MIGRATION_PLAN.md |
| Shared files | [elite-shared](https://github.com/donniemurdo/elite-shared) | This note, `design/`, `docs/` |

R2 bucket `elite-surveys` (EU jurisdiction). Login: Cloudflare Access with Microsoft, staff email list policy. Teams: Workflows webhooks.

## 4. Where things live (one home per topic)

| Topic | Home |
|---|---|
| Cross app rules, infrastructure, open cross app decisions | This note |
| EliteFM how each area works now (13 areas) and the system map | EliteFM `Docs/system/` (README first) |
| EliteFM what was built, by date | EliteFM `Docs/STATUS.md` (last 7 days), older in `Docs/status-archive/` |
| EliteFM what is next and who holds the files | EliteFM `Docs/QUEUE.md` |
| EliteFM build standards (naming, scripts, UI) | EliteFM `Standards/FileMakerStandards.md` index, UI in `Standards/ui/README.md` |
| EliteFM proposals and plans | EliteFM `Docs/` (history once agreed; status line at the top of each) |
| Record states | EliteFM `Docs/STATES.md` |
| Survey apps: how they work, history, gotchas | [docs/survey-apps.md](docs/survey-apps.md) |
| Brand and design | `design/elite-design.md`, `design/elite-brand.css`, `design/logos/` (brand PDFs win) |
| Worker security reviews | `docs/worker-security-review.md`, `docs/worker-security-review-2026-12-15.md` |
| Graph setups | `docs/calendar-graph-setup.md`, `docs/holidays-graph-setup.md`, `docs/attachments-graph-setup.md` |
| Claude AI plan | `docs/ai-plan.md` |

## 5. Rules

* Never ask Greg to paste secrets into chat. Secrets go in with `npx wrangler secret put`. Never print secrets, token ids or permission ids in notes, logs or commits. The Entra client secret is never repeated anywhere; rotate it if it appears.
* Keep all repos private.
* Cloudflare Access changes only when Greg asks; report exactly what changed. The measure app is a zone level Access app.
* Never delete data, buckets or files without asking and saying exactly what will be lost.
* Say before shipping anything that might break the live survey app.
* Never deploy if `wrangler.jsonc` lacks `"jurisdiction": "eu"` on SURVEYS.
* Design: brand PDFs and `design/` win. No new styles. Olive `#686D1E` buttons, Poppins headings, Lato body. All measurements in cm (one decimal).
* EliteFM: in the UI every delete is a soft delete, even for Greg; the only hard delete is the one Elite_Data cleanup process (Greg, 2026-12-10).
* UI builds must be viewed on screen (screenshots) before reporting, not only script tested (Greg, 2026-12-10 and 2026-12-16). Windows is the main client: all staff except Greg use Windows laptops (2026-12-16).
* Style: short and structured, no flattery, say plainly when something is wrong. Emails and documents for Greg: avoid hyphens, no sign offs. Times in UK local time.
* **When a later dated Greg decision conflicts with an earlier one, the later one wins.** Change the existing line; never add a competing one.

## 6. Keeping docs current (triggers)

1. **End of every build:** update the EliteFM area doc(s) touched (How it works, Open, Recent changes) and add one STATUS entry. Not done until this is pushed.
2. **Greg decides something:** write it into the area doc's Rules line that turn (dated). Memory alone does not count.
3. **Proposal agreed:** copy the decisions into the area doc; set the proposal's status line to Superseded.
4. **Cross app change** (Worker, Access, Graph, Xero app, infrastructure): update sections 7 or 8 here and add a change log line.
5. **Daily docs pass (18:00 UK):** merge docs PRs, list branches with work not on main, archive STATUS entries older than 7 days, run `tools/docs_check.sh` in EliteFM.

## 7. Infrastructure actions (open until Greg confirms)

Done items are in the archive copy.

| # | Action | Who | Status |
|---|---|---|---|
| 2 | Access for Scot Rigby (external measurer and fitter, emailed PIN): option A separate `fit.` address with its own Access app (recommended) or B same address with a second login method | Claude when Greg asks | Deferred until near his first job |
| 3 | Teams survey booking card: live test with a real booking | Greg | Open |
| 6 | Optional Google Places key for address lookup | Greg | Optional |
| 7 | Import jobs from FileMaker into the survey app? | Greg | Unanswered; superseded in practice by the survey link work (item 13) |
| 8 | Claude AI: company Anthropic Console account, key into Worker secret `ANTHROPIC_API_KEY` (docs/ai-plan.md section 8) | Greg | Open |
| 9 | 2026-12-09 security fixes: confirm FileMaker reminder create and delete, and private window sign in | Greg | Open |
| 10 | Quote reminders and email drafts via Graph: done and tested 2026-12-09. Diary the service token and Entra secret expiry (about 2027-12-09). Windows (Betsy) Outlook open untested | Greg | Diary and Windows test open |
| 11 | 2026-12-15 security review: staff policy is now an 8 email list (new staff or measurers must be added or they get 403). Still Greg's: remove Access Edit from the standing Cloudflare token, Entra single tenant check, FileMaker secret handling, rotate token at go live | Greg | Open |
| 12 | Xero link: connected and tested 2026-12-15. Add the apps. redirect URI in the Xero app | Greg | Open |
| 13 | Survey link, fit details and attachments: DONE 2026-12-17. Graph app has `Sites.Selected` write on `sites/Office68` only; test upload from FileMaker (S-000315) landed in Documents/EliteFM Attachments/Sales/S-000315. Graph Explorer consents for gregadmin revoked and gregadmin removed as site admin (2026-12-17). Write covers the whole Office68 site. Attachment DELETE moves files to a Removed subfolder (Worker f9cdd218). Site ID elitebedding.sharepoint.com,9625a339-c55e-41da-b1bd-4e51119d3e23,bcfdcc89-36d5-4416-bd71-680da7fe8674. Optional `TEAMS_ALERT_WEBHOOK_URL` | Greg | Done |
| 14 | Staff holidays route: deployed 2026-12-13. Greg may revoke the delegated Graph Explorer consent for gregadmin. Live data call untested until the first FileMaker pull | Greg | Open |
| 15 | Retire `measure.` hostname once phones and FileMaker use `apps.` | Greg and Claude | Open |
| 16 | FileMaker routes tidy: DONE 2026-12-17. Worker serves only `/api/fm/<reminders, drafts, files, survey, holidays, companieshouse, vat, teams, xero/...>`; old `/api/calendar/` removed (Worker 47c68018). Still Greg's: in the Access app "EliteFM calendar API" delete the two `/api/calendar` entries, and in the WAF skip rule drop the `/api/calendar/` path. FileMaker Cloud must use `/api/fm/` at go live | Greg | Cleanup open |
| 17 | Wall TV: Worker deployed 2026-12-17 (version b99b888c). Routes `/api/fm/wall/snapshot` and `/heartbeat`, pages `/wall/plan`, `/wall/supply`, `/wall/control`. Access app "Wall TV" on `apps.elitecontractfurniture.co.uk/wall` (1 month session, staff policy plus "Wall TV account" for wall@, made by Greg). Worker: its AUD is `WALL_AUD`, accepted on `/wall` only; wall@ is `WALL_EMAILS`, refused elsewhere. Left: Greg signs in once as wall@ on the TV computer and diaries a re-sign in at 3 weeks; FileMaker push built by the standing thread; sign in not yet seen working | Greg | Open |

## 8. Open cross app decisions

1. **Claude AI** (docs/ai-plan.md section 10): processing region, model, who uses it first. Business AI never uses Greg's own Claude account (Greg, 2026-12-07).
2. **Terms and conditions** (Claude Doc from 2026-12-04, draft v2 Word in project files): bracketed figures for Greg; needs a Scottish solicitor.
3. **Survey review and quoting** open items 1 to 3 (Curtainwise input format, Excel roller list, fabric roll width and repeat): [docs/survey-apps.md](docs/survey-apps.md) section 5.
4. EliteFM open items are in each area doc's Open section and in `Docs/QUEUE.md`, not here.

## 9. Gotchas that span apps

* `wrangler deploy` silently creates a missing R2 bucket in North America if the `jurisdiction: eu` line is lost.
* Survey tests: `./build.sh && npm test`. Browser tests need `npm install` and Playwright first; on a fresh cloud container the 12 browser test files fail with "module not found" until then.
* FileMaker Cloud blocks ADK schema access; ADK work needs local copies (Admin Console > Backups > Download Backup, then Backup Message Center).
* Local file "Log in using" is on for ADK; turn it off in both files before any Cloud upload.
* New Outlook ignores X-Unsent in .eml files, so email drafts go through Graph.

## 10. Change log (newest first; older lines in the archive copy)

| Date | Change |
|---|---|
| 2026-12-19 | Worker: survey PR 29 (measure jobs from FileMaker, measurer list) deployed from main (version 139965dd, 12:27 UK). Worker tests pass; browser tests could not run in the cloud container (Playwright browser mismatch). Endpoints not checked from the container (Cloudflare 403 challenge): Greg to confirm the quote Measure / survey pop up. |
| 2026-12-17 | Worker: wall TV routes and pages deployed (survey PR 27, version b99b888c). Snapshot in R2 `wall/snapshot.json`, latest only. New Access app Wall TV and kiosk account wall@ (item 17). |
| 2026-12-17 | Worker: FileMaker routes moved to `/api/fm/`, old `/api/calendar/` removed. Deployed (47c68018). |
| 2026-12-17 | EliteFM system review builds finished in local files (detail in EliteFM Docs/STATUS.md, Docs/QUEUE.md). Service visits and Elite items off POs handed to the standing FileMaker thread. |
| 2026-12-17 | Cleanup: 21 unmerged elite-shared branches and 17 EliteFM branches of notes merged; note rewritten to cross app only; survey history to docs/survey-apps.md; full previous note archived; EliteFM Docs/system/ area docs, QUEUE.md, docs check added. Survey PRs 22 to 24 deployed (version 5c361112). |
| 2026-12-17 | Survey link, fit details, SharePoint attachments and failure Teams cards live: survey PRs 22 to 26 merged and deployed, FileMaker side built and seen on screen (EliteFM PR 98). Graph app has `Sites.Selected` write on `sites/Office68`; Greg tested upload and Remove on S-000315. Left: a real fit send. |
| 2026-12-16 | Staff Access policy changed to an 8 email list (Greg approved). EliteFM system review builds, staged payments, invoicing blocks 5 and 6, delivery plan finished, Copy Quote modes (local files). |
| 2026-12-15 | Worker on apps. hostname; FileMaker moved to apps.; Xero link block 0 deployed; Worker security review end to end. |
| 2026-12-13 | Staff holidays route deployed; Companies House lookup; company groups; customer products blocks 4 to 6 (local files). |
