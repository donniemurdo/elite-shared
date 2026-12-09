# Quote reminders in Outlook: setup (Greg, 2026-12-09)

EliteFM asks the Worker to put a follow up event in the sales rep's own Outlook calendar. The Worker code is written and tested but NOT deployed. Nothing below has been done yet. Each step needs Greg or a Microsoft 365 admin.

## What the Worker does
`POST /api/calendar/reminders` with JSON: rep (mailbox), subject, chaseDate (YYYY-MM-DD), body, optional startTime (09:00), durationMinutes (30), reminderMinutes (15), eventId (to move the event). Returns eventId; FileMaker stores it on the quote. `DELETE` with rep and eventId removes it. Events are 09:00 to 09:30 Europe/London, category "Quote chase", shown as free.

## Steps
1. **Entra app registration** (Entra admin centre, App registrations, "EliteFM calendar"). Single tenant. No redirect URI. Add Microsoft Graph application permission `Calendars.ReadWrite` and grant admin consent. Create a client secret (24 months, diary the expiry).
2. **Limit it to the sales reps.** Application permissions reach every mailbox until scoped. In Exchange Online PowerShell, use RBAC for Applications (the old application access policy is legacy): create a service principal for the app, a management scope covering a mail enabled security group "EliteFM reps", and a role assignment of `Application Calendars.ReadWrite` limited to that scope. Reps: betsy, greg, jackie, kirsti (simplyelite.co.uk) and marni (elitecontractfurniture.co.uk). Check each rep can still be reached after setup with one test event.
3. **Worker secrets** (never in chat): `npx wrangler secret put GRAPH_TENANT_ID`, `GRAPH_CLIENT_ID`, `GRAPH_CLIENT_SECRET`.
4. **Worker vars** in wrangler.jsonc: `CALENDAR_REPS` (the rep mailboxes, comma separated) and `CALENDAR_CLIENT_IDS` (the Access service token client id, step 5). The Worker refuses a mailbox not on this list even if Microsoft would allow it.
5. **Cloudflare Access change (Greg must approve):** create a service token "EliteFM FileMaker". Create an Access application for `measure.elitecontractfurniture.co.uk/api/calendar` with one Service Auth policy allowing only that token. Add the new application's AUD to `POLICY_AUD` (comma separated list is supported). The existing Microsoft login application is unchanged.
6. **FileMaker:** Insert from URL to `https://measure.elitecontractfurniture.co.uk/api/calendar/reminders`, POST, headers `CF-Access-Client-Id` and `CF-Access-Client-Secret` (stored in an admin only AppSettings field, not in scripts), JSON body. Replaces the .ics step.
7. **Deploy** only after steps 1 to 5, checking `wrangler.jsonc` still has `"jurisdiction": "eu"`. Run `./build.sh && npm test`.

## Not yet decided
Quote email as an Outlook draft with HTML and Aptos font would need `Mail.ReadWrite` scoped the same way. Separate decision.
