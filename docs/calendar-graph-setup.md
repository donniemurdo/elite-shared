# Quote reminders in Outlook: setup (Greg, 2026-12-09)

EliteFM asks the Worker to put a follow up event in the sales rep's own Outlook calendar. The Worker code is written and tested but NOT deployed. Nothing below has been done yet. Each step needs Greg or a Microsoft 365 admin.

## What the Worker does
`POST /api/calendar/reminders` with JSON: rep (mailbox), subject, chaseDate (YYYY-MM-DD), body, optional startTime (09:00), durationMinutes (30), reminderMinutes (15), eventId (to move the event). Returns eventId; FileMaker stores it on the quote. `DELETE` with rep and eventId removes it. Events are 09:00 to 09:30 Europe/London, category "Quote chase", shown as free.

## Steps
1. **Entra app registration** (Entra admin centre, App registrations, "EliteFM calendar"). Single tenant. No redirect URI. Create a client secret (24 months, diary the expiry). **Do not grant Calendars.ReadWrite in Entra.** With RBAC for Applications the permission is granted in Exchange, scoped to the reps. An Entra grant is organisation wide and is added to the Exchange one, so it cancels the scope. If it was already granted, remove it (API permissions, remove, or revoke consent).
2. **Scope it to the reps** (Exchange Online PowerShell, Organization Management role). Group: a mail enabled security group "EliteFM reps" (direct members only, no nested groups): betsy, greg, jackie, kirsti and marni, all @elitecontractfurniture.co.uk (the FileMaker logins for some use the older simplyelite.co.uk addresses, but the mailboxes are elitecontractfurniture.co.uk, so FileMaker must send the mailbox address).
   ```
   Connect-ExchangeOnline
   $dn = (Get-Group "EliteFM reps").DistinguishedName
   New-ManagementScope -Name "EliteFM reps scope" -RecipientRestrictionFilter "MemberOfGroup -eq '$dn'"
   # IDs from Entra, Enterprise applications, EliteFM calendar: Application ID and Object ID (not the App registrations values)
   New-ServicePrincipal -AppId <application id> -ObjectId <enterprise app object id> -DisplayName "EliteFM calendar"
   New-ManagementRoleAssignment -App <enterprise app object id> -Role "Application Calendars.ReadWrite" -CustomResourceScope "EliteFM reps scope"
   Test-ServicePrincipalAuthorization -Identity "EliteFM calendar" -Resource <a rep mailbox>      # InScope True
   Test-ServicePrincipalAuthorization -Identity "EliteFM calendar" -Resource <someone not in the group>   # InScope False
   ```
   Changes can take 30 minutes to 2 hours to apply.
3. **Worker secrets** (never in chat): `npx wrangler secret put GRAPH_TENANT_ID`, `GRAPH_CLIENT_ID`, `GRAPH_CLIENT_SECRET`.
4. **Worker vars** in wrangler.jsonc: `CALENDAR_REPS` (the rep mailboxes, comma separated) and `CALENDAR_CLIENT_IDS` (the Access service token client id, step 5). The Worker refuses a mailbox not on this list even if Microsoft would allow it.
5. **Cloudflare Access change (Greg must approve):** create a service token "EliteFM FileMaker". Create an Access application for `measure.elitecontractfurniture.co.uk/api/calendar` with one Service Auth policy allowing only that token. Add the new application's AUD to `POLICY_AUD` (comma separated list is supported). The existing Microsoft login application is unchanged.
6. **FileMaker:** Insert from URL to `https://measure.elitecontractfurniture.co.uk/api/calendar/reminders`, POST, headers `CF-Access-Client-Id` and `CF-Access-Client-Secret` (stored in an admin only AppSettings field, not in scripts), JSON body. Replaces the .ics step.
7. **Deploy** only after steps 1 to 5, checking `wrangler.jsonc` still has `"jurisdiction": "eu"`. Run `./build.sh && npm test`.

## Not yet decided
Quote email as an Outlook draft with HTML and Aptos font would need `Mail.ReadWrite` scoped the same way. Separate decision.
