# Elite Apps and Systems: handover note

Last updated: 17 December 2026 (cleanup: note slimmed, survey history moved out, EliteFM area docs added).

Read this first. It holds cross app facts only: how we work, where things live, rules, infrastructure and open decisions that span apps. EliteFM detail lives in EliteFM `Docs/system/`. The full note as it stood before the cleanup is kept verbatim in [docs/archive/HANDOVER-full-2026-12-17.md](docs/archive/HANDOVER-full-2026-12-17.md) (grep it, do not read it whole).

## 1. How we work

* **GitHub is the link** between this project (claude.ai) and Claude Code on Greg's Mac. No live sync. Pull before, push after.
* **The repos are the record.** Claude Code on the Mac cannot see the project chat or its memory, so every decision must end up in a repo doc. Project memory holds pointers only.
* **Where work happens:** FileMaker work in the local Elite_UI and Elite_Data copies on Greg's Mac (ADK, agentic-fm, Remote Control). App, Worker and Cloudflare work in the cloud project.
* **Local FileMaker files: one session at a time.** Two sessions at once crashed FileMaker (2026-12-16). Order of work is in EliteFM [Docs/QUEUE.md](https://github.com/donniemurdo/EliteFM/blob/main/Docs/QUEUE.md). Worker, Xero API, docs and planning run in parallel because they do not touch the files.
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
| 13 | Survey link, fit details and attachments: SharePoint site `sites/Office68` chosen 2026-12-17; Greg grants the Graph app `Sites.Selected` write on that site only (docs/attachments-graph-setup.md). Optional `TEAMS_ALERT_WEBHOOK_URL` | Greg | Open |
| 14 | Staff holidays route: deployed 2026-12-13. Greg may revoke the delegated Graph Explorer consent for gregadmin. Live data call untested until the first FileMaker pull | Greg | Open |
| 15 | Retire `measure.` hostname once phones and FileMaker use `apps.` | Greg and Claude | Open |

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
<<<<<<< HEAD
| 2026-12-16 | System review docs tidy: section 3 table repaired (two change log rows moved here), section 7 pointer, EliteFM STATES.md, glossary, day one reports, GDPR steps, device table, accountant questions, training plan, STATUS archived to 53 KB. |
| 2026-12-10 | EliteFM Send SOC delivery, TBC fabric and ex works blocks, Order without SOC removed, sale lock after PO sent with Admin reopen (local files only, Cloud not touched, no infrastructure actions). See section 7. |
| 2026-12-09 | Security review of the elite-apps Worker (docs/worker-security-review.md). Fixed and deployed from survey repo [PR 13](https://github.com/donniemurdo/elite-softfurnishing-survey/pull/13) branch claude/worker-security-fixes (version 22958687): calendar PATCH and DELETE only touch events in category Quote chase; CSRF check on all /api/ changes (foreign Origin or cross site Sec-Fetch-Site refused, JSON content type required); CSP, X-Frame-Options, HSTS on all pages. Not changed: Access policy and rate limit (infra item 9, Greg). Remaining low findings 4 to 8 open. |
| 2026-12-13 | EliteFM head office billing, who pays filled in on existing quotes and sales, and group KPIs (local files only; Cloud, Worker and Xero not touched, no infrastructure actions). |
| 2026-12-11 | Central warnings and oversight proposal written (EliteFM PR 59, docs only). Folds into Sales overview, Home, wall TV and Teams. No infrastructure actions yet. |
| 2026-12-11 | EliteFM order chain plan after PO sent: Docs/ORDER_CHAIN_PLAN.md ([EliteFM PR 55](https://github.com/donniemurdo/EliteFM/pull/55)). Build blocks A to H (Transport and Book in, ack and chasing, special receipts, delivery planner, fit scheduling, delivery and uplift notes, customer invoicing, Xero), first build is Transport and Book in straight after PO send. Greg answered 2026-12-11: part deliveries included; faulty goods tracked through a CS- case (customer still invoiced, Admin decides new PO); delivery notes no prices, one click email, digital signing in the warehouse, separate carrier Collection Note; invoice on delivery, part invoices say part invoiced, customer PO on the invoice; Xero invoices pushed as Draft, Greg approves and emails from Xero (never FileMaker). Also answered: everyone can book Out and Fit rows with Admin oversight of changes; fit designed per party and day (mixed sales, supplier make and fit, Elite soft furnishing fits and measures go to the Worker app); printing is the default for all notes; Xero invoice number should come from Xero on Draft push (build full final feature first time, test after); customer PO via a Requires PO tick on the customer; replace the word maker with Fabric supplier, Product supplier, Fitting supplier. D15 (two linked rows for carrier uplift), D17 (role names), D18 (Teams alert via warnings register) yes; Xero link build order left to Claude: invoicing built final first, Xero contact link and Draft push straight after, must work before go live. Still to confirm: D1, D2 (build order, ready to deliver rule). Planning only, nothing built, no infrastructure change. |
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
| 2026-12-11 | Proposal written for AI supplier price list entry ([EliteFM PR 62](https://github.com/donniemurdo/EliteFM/pull/62)): flow, dated CostPrices, matching rules and confidence bands, review screen, privacy, cost, 6 build blocks, 11 questions. Doc only. |
| 2026-12-11 | EliteFM lists: one Filter button, code and name with pills below, row shading and dividers (local only). New global UIGlobal::g_ListType. |
| 2026-12-11 | All EliteFM browse lists use one row look (Number: Name, pills below). Local only, EliteFM branch umhygi pushed, no PR yet. Greg to click through. |
| 2026-12-11 | GitHub sync (evening): merged EliteFM PRs 64 to 70 (order changes docs and first blocks, order changes Teams routing, go live decisions D9 D10, price list proposal, COM FR checks and menu, price list block 1) and elite-shared PR 28; softfurnishing survey PR 16 merged (orders@ added to PO_MAILBOXES, already live). STATUS.md conflicts resolved by keeping every entry. No open PRs in any of the four repos. Merged branches could not be deleted from the cloud session (GitHub proxy blocks branch deletion); about 55 merged or empty branches remain, Greg or a Mac session to clear. XML not touched. |
| 2026-12-13 | EliteFM docs sync: PR 71 merged 14 branches of build notes into main (see Open after GitHub sync). |
| 2026-12-13 | EliteFM company groups and sites: blocks 1 and 2 and Home search built in the local files (Cloud and Worker not touched). |
| 2026-12-13 | EliteFM lists: the empty list message sits centred under the headings on every list (local files). |

**Stock take build plan (2026-12-10):** EliteFM Docs/STOCK_TAKE_BUILD_PLAN.md ([PR 49](https://github.com/donniemurdo/EliteFM/pull/49)). Planning only, no local file touched. Build queued after item 5 of the local file queue (list screens, Home redesign, price flags block 2, COM FR certificates, PO acknowledgement and chasing); Wall TV and Sales overview wait until 2026-12-11. Phases: schema, snapshot script, take page, adjustments and export, scheduled run, dry run. Scheduled run spike (desk research): FileMaker Cloud supports script schedules but in UTC, so plan is a daily 22:00 UTC schedule where the script checks the UK date is a quarter end; schedule runs as the creator's Claris ID (Greg). Still to confirm on the real Cloud plan at phase 5.

**Stock take built locally (2026-12-11):** phases 1 to 4 in local Elite_UI and Elite_Data (Cloud and Worker not touched), docs on EliteFM branch claude/project-thread-ojf9r8 (no PR yet). Admin > Stock takes list and take page, run snapshot (STOCK_GenerateSnapshot), exceptions cleared one by one, adjustments (late bills, credits, write downs), Reviewed by Admin, Completed by Greg only (locks), post completion variances, Excel export (.xls), Admin banners. Tested on dummy data (912.00 + 500.00 - 30.00 - 50.00 = 1,332.00). Backups: "Backup 2026-12-11 0953 before stock take", "Backup 2026-12-11 1000 before stock take screens". Open: nothing fills Customer invoice date yet (billed items count as unsold until it does); automatic quarterly run, Teams message and Cloud schedule check; dry run against the accountant's last figure; privileges on the new tables; Greg to click through pop ups, bottom buttons and Excel open. Choices to confirm: surcharge wording (carriage, fuel, delivery) excluded; surcharge shared across PO items by value; Price differs over 5%.

**Open after GitHub sync (2026-12-13, replaces the 2026-12-11 evening note):** all EliteFM feature branches with docs were merged into main by [PR 71](https://github.com/donniemurdo/EliteFM/pull/71) (Transport and Book in, order reopen and revisions, Send PO and Cuts box, stock take phases 1 to 4, rights and privilege sets, Home navigation and redesign, Copy Quote extras, saved products, money checks, 13 Dec walkthrough fixes). Conflicts were in STATUS.md, inventory.md, HOME_NAVIGATION_PROPOSAL.md, STOCK_TAKE_BUILD_PLAN.md and ui-design-core.md: both sides kept, so STATUS entries are not in strict date order. Docs only, no XML, no Worker deploy. No branches deleted: Greg decides (all merged branches can go).

**Companies House lookup live (2026-12-14):** survey [PR 18](https://github.com/donniemurdo/elite-softfurnishing-survey/pull/18) merged to main and deployed to elite-apps (version 2b45b126, main also holds the calendar, draft and holidays routes). Routes `GET /api/calendar/companieshouse?number=` or `?q=` (secret COMPANIES_HOUSE_API_KEY set by Greg) and `GET /api/calendar/vat?vrn=` (disabled, answers 503 until HMRC_CLIENT_ID and HMRC_CLIENT_SECRET are set). Same Access service token and 30 a minute limit as the other EliteFM routes. Checked: unauthenticated calls get 403 from Access; fake API tests pass. Not tested live (no service token in the cloud env): Greg or FileMaker to call with a real company number. Playwright based test files fail in the cloud container (package missing), same before and after this PR.

**Link survey app and add attachments, Worker side built, not deployed (2026-12-16):** survey repo branch `claude/project-thread-gwd5gf`, design and setup in [docs/attachments-graph-setup.md](docs/attachments-graph-setup.md). New service token routes `GET/POST /api/calendar/survey` (job number, status pill and link by Q- or S- ref; fit details to the job, creates a fit only job if none), `GET/POST /api/calendar/attachments` (SharePoint, link kept in FileMaker), admin deep link `/admin/?job=<id>`, and Teams failure cards (5xx on FileMaker routes, survey API errors, nightly holiday job; one per area per hour). Test file `tests/tatt.mjs` passes; the browser test files (ta, t2, t3 and others) already failed before this change in the cloud container. **To do:** (1) Greg's go to deploy; (2) Greg picks the SharePoint site and grants Sites.Selected write (infra item 11 below); (3) FileMaker side (survey pill and button on quote, fit details push from the sale, attachment buttons on quote, sale and PO) needs a local files slot from the coordinator; (4) FileMaker should check HTTP status on every Insert from URL. Also removed the account email from the address lookup User-Agent.

**Deployed 2026-12-17 (Greg's go):** elite-apps Worker version 5c361112 from survey main a39fde5, which holds survey PRs 22, 23 and 24 (Teams route, Xero contact link routes, survey link, fit details, SharePoint attachments, failure cards, `/admin/?job=` deep link). Previous live version was from 2026-12-16 08:43. Unauthenticated calls to `/api/me` and `/api/calendar/survey` return 403. Attachments still fail until Greg grants Sites.Selected write on `sites/Office68` (infra item 11); the FileMaker side of the survey link and attachments is not built. Mistake logged: PR 22 was merged into its stacked Teams branch, and that branch (PR 24) into main, before the scope was confirmed; Greg then cleared the deploy.
=======
| 2026-12-17 | EliteFM system review builds finished in local files (detail in EliteFM Docs/STATUS.md, Docs/QUEUE.md). Service visits and Elite items off POs handed to the standing FileMaker thread. |
| 2026-12-17 | Cleanup: 21 unmerged elite-shared branches and 17 EliteFM branches of notes merged; note rewritten to cross app only; survey history to docs/survey-apps.md; full previous note archived; EliteFM Docs/system/ area docs, QUEUE.md, docs check added. Survey PRs 22 to 24 deployed (version 5c361112). |
| 2026-12-17 | Attachments SharePoint site set to `sites/Office68` (survey PR 23, not merged). |
| 2026-12-16 | Staff Access policy changed to an 8 email list (Greg approved). EliteFM system review builds, staged payments, invoicing blocks 5 and 6, delivery plan finished, Copy Quote modes (local files). |
| 2026-12-15 | Worker on apps. hostname; FileMaker moved to apps.; Xero link block 0 deployed; Worker security review end to end. |
| 2026-12-13 | Staff holidays route deployed; Companies House lookup; company groups; customer products blocks 4 to 6 (local files). |
>>>>>>> origin/main

**FileMaker side of survey link and attachments built (2026-12-17, local EliteFM files only, not on Cloud):** quote has a Survey pill, Open survey button and Files button; sale Delivery tab has a booked fit visit (with Fit time) and Send fit details to survey app; Files window on quote, sale and PO (Add, Open, Try again, Remove as soft delete). EliteFM branch `claude/project-thread-0hzmb2`. Waiting on the Office68 write grant (infra item 11). Tested by script against a local reply server and a read only lookup on the live Worker; a real fit send, a real upload, the file picker, opening a SharePoint link, the Remove confirm and non admin logins are not yet tested, and screens were checked from saved PDFs, not live. The Worker returns no job number, only its internal job id (shown in the pill tooltip).
