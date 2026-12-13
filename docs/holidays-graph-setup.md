# Staff holidays on the Team calendar: setup and FileMaker spec (Greg, 2026-12-13)

Approved by Greg 2026-12-13. Source: HR SharePoint site https://elitebedding.sharepoint.com/sites/HR, Documents library `Holidays/Holiday_Tracker.xlsx`, sheet Requests, table `LeaveLog` (filled by Power Automate, approved by Betsy). Holiday stays in Microsoft. The Worker shows only who is off.

## What the Worker does
`GET /api/calendar/holidays` (optional `from` and `to`, YYYY-MM-DD; `refresh=1` forces a re read, at most every 5 minutes). Same Access service token as the reminders (the existing Access app on /api/calendar already covers it, no Access change). Returns:
```
{ "generated": "2026-12-13T03:00:01Z", "stale": false,
  "days": [ { "date": "2026-12-17", "name": "Kirsti", "part": "Off" }, { "date": "2026-12-18", "name": "Marni", "part": "Half" } ] }
```
* Approved rows only. Pending, rejected and cancelled never appear. Leave type is never read into the output.
* One entry per person per working day (Monday to Friday). Bank holidays are not in it (FileMaker handles those).
* Half applies to a single day request flagged half day (column with Half, AM or PM, or Days = 0.5). Multi day requests are Off for every day.
* First name only, taken from the name or email column.
* A copy is kept in R2 (key `holidays/cache.json`). A nightly cron (03:00 UTC) refreshes it. If Microsoft cannot be reached, the last copy is served with `"stale": true`.
* Reads table LeaveLog. Uses Employee (first name), Start date, End date, Half day, Days and Status (only Approved). Request ID, Leave type, Email, Notes and the rest are never used. Days override is ignored.

## Steps for Greg (Claude cannot do these)
1. **Entra** (App registrations, "EliteFM calendar", AppId 84fa15f3-b3f9-4a2f-b9e8-a6c5f394a24a): API permissions, Add a permission, Microsoft Graph, Application permissions, **Sites.Selected** only. Grant admin consent. This gives no access to any site until step 2. Do not add Sites.Read.All.
2. **Grant the app Read on the HR site only** (SharePoint admin, PowerShell with PnP):
   ```
   Connect-PnPOnline -Url https://<tenant>-admin.sharepoint.com -Interactive
   Grant-PnPAzureADAppSitePermission -AppId 84fa15f3-b3f9-4a2f-b9e8-a6c5f394a24a -DisplayName "EliteFM calendar" -Site https://<tenant>.sharepoint.com/sites/<HR site> -Permissions Read
   ```
   Read, not Write.
3. **Tell Claude both are done.** Config is already set in wrangler.jsonc (`HR_SITE` elitebedding.sharepoint.com:/sites/HR, `HR_FILE` Holidays/Holiday_Tracker.xlsx, `HR_TABLE` LeaveLog). Claude then deploys.
4. Allow up to an hour for the grant to apply, then test: `GET /api/calendar/holidays?refresh=1` with the service token headers.

Nothing is deployed until step 3. The `<tenant>` in the PnP commands is `elitebedding`, site `https://elitebedding.sharepoint.com/sites/HR`.

## FileMaker side (for the local files thread, after the calendar redesign)
* Script `CAL_PullHolidays`: Insert from URL, GET `https://measure.elitecontractfurniture.co.uk/api/calendar/holidays?from=<first visible day>&to=<last visible day>&refresh=0`, headers `CF-Access-Client-Id` and `CF-Access-Client-Secret` from the same admin only AppSettings fields the reminders use. No body, no cURL secrets in the script.
* Parse with JSONListValues or a loop over `days`. Store in a small table `StaffOff` (Date, Name, Part, FetchedAt), wiped and refilled each pull. No Staff table link needed, first name is display only.
* Run on opening `UI_TeamCalendar` and when the month or week changes (Worker answers from its R2 copy, so it is cheap and under the 30 calls a minute limit). A Refresh button may pass `refresh=1`.
* Show at the top of each day cell: `Off: Kirsti, Marni ½` (Part Half gets ½). Weekend dates are never returned. If the call fails or `stale` is true, show a small "Holidays may be out of date" note, never block the calendar.
* Never show leave type. Visible to everyone who can open the calendar (View only included), since it carries first names and Off or ½ only.
