# Notion Summary Agent

Read-only script (and matching notebook) that connects to your Notion
workspace and prints/saves four sections:
- **Tasks** -- only urgent items (overdue or due-soon), from databases that
  track urgency themselves (e.g. an "Urgency/Alert" formula)
- **Events** -- true events (not meetings) in the next N months, from
  databases without urgency tracking (e.g. a plain calendar)
- **Meetings** -- items in that same window whose type/category property
  contains "Meeting" (e.g. Team Meeting, Planning Meeting), split out from
  Events
- **Portfolio Overview** -- first rows/columns of a linked Google Sheet,
  if `GOOGLE_SHEET_URL` is configured

Plus a random inspirational quote up top (ZenQuotes) and a random cat picture
at the very bottom (TheCatAPI).

It does not modify Notion -- see "Next steps" below for adding write/update
behavior later.

## Setup

1. **Install dependencies**

   ```bash
   cd path/to/notion_summary_agent
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Create a Notion integration**
   - Go to https://www.notion.so/my-integrations -> "New integration"
   - Give it a name (e.g. "Summary Agent"), select your workspace, create it
   - Copy the "Internal Integration Secret"

3. **Share your databases with the integration**
   - Open each database in Notion you want summarized
   - Click the `•••` menu -> "Connections" -> add your integration

4. **Get each database ID**
   - Open the database as a full page, copy the URL:
     `https://www.notion.so/myworkspace/<DATABASE_ID>?v=...`
   - The 32-character `<DATABASE_ID>` (before the `?`) is what you need

5. **Configure**

   This agent shares one `.env` file with the other agents in the project,
   at the project root (`../.env` from this folder), not a local one.

   Edit that `.env` and fill in:
   - `NOTION_TOKEN` -- the secret from step 2
   - `NOTION_DATABASE_IDS` -- comma-separated database IDs from step 4
   - `CALENDAR_MONTHS_AHEAD` -- optional, defaults to 1 (how far ahead to
     pull events/meetings from databases without urgency tracking, through
     the end of that final month)
   - `GOOGLE_SHEET_URL` -- optional, a Google Sheets URL to preview. The
     sheet must be set to "Anyone with the link" -> Viewer (Share button in
     Google Sheets) -- the preview is pulled via its public CSV export, no
     Google API credentials needed

## Run it

```bash
source venv/bin/activate
python notion_summary.py
```

Or open `Notion Summary Agent.ipynb` in Jupyter and run all cells (run it
from this folder so the shared `../.env` resolves).

Either way, it prints the summary to the console/notebook and saves it as
`output/summary_<today>.md`.

## How it works

For each database, the script auto-detects:
- the title property
- a date property (prefers one named "Due", "Deadline", or "Date"; falls
  back to any formula property, e.g. a "Calculated Deadline")
- a status/select property (used to skip items marked Done/Complete/Cancelled)
- an urgency property (any property with "urgency" in its name)
- an assignee property (a "people" property, e.g. "Assignee")
- a type/category property (a multi-select property, e.g. "Event Type")

A database's own urgency property (if present) determines whether its items
land in **Tasks** (kept only if urgent) or get split into **Events**/
**Meetings** (databases without one, kept if due within
`CALENDAR_MONTHS_AHEAD`; an item is a Meeting if any of its type labels
contains "Meeting"). Each item links back to its Notion page.

The **Portfolio Overview** section is independent of Notion -- it fetches
the sheet's CSV export directly (first 10 rows, first 8 columns) and renders
it as a markdown table, with a note + link if the sheet is larger than that.
If the sheet isn't publicly viewable, or the URL is missing/invalid, the
section shows an explanatory message and a link instead of failing the whole
run.

Note: Notion's native "Google Drive" embed block (the kind you get from
Notion's built-in Drive integration, as opposed to a generic link/embed) does
not expose its underlying file URL through Notion's API -- this is a gap in
Notion's API, not a permissions issue. That's why `GOOGLE_SHEET_URL` is
configured directly in `.env` rather than being auto-discovered from the
Notion page it's embedded on.

The quote and cat picture are both fetched fresh on every run (ZenQuotes'
`/api/random` endpoint and TheCatAPI's `/v1/images/search`), need no API
keys, and fail gracefully -- if either service is down, that piece of the
report is just omitted rather than breaking the run.

## Scheduling

The script runs automatically every **Monday at 10:00am** via a macOS
`launchd` LaunchAgent (`~/Library/LaunchAgents/com.example.notion-weekly-summary.plist`).
It writes each run's summary to `output/summary_<date>.md`, and logs to
`logs/stdout.log` / `logs/stderr.log`.

Useful commands:

```bash
# Run it right now, outside the schedule
launchctl start com.example.notion-weekly-summary

# Check status (state, last run, next trigger config)
launchctl print gui/$(id -u)/com.example.notion-weekly-summary

# Pause it (keeps the plist, stops it from firing)
launchctl bootout gui/$(id -u)/com.example.notion-weekly-summary

# Resume after pausing
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.notion-weekly-summary.plist
```

Note: `launchd` only fires while you're logged in. If your Mac is **asleep**
at 10am Monday, it catches up and runs the job as soon as it wakes (this is
the main advantage over `cron`, which has no such catch-up). If your Mac is
**fully powered off** at 10am Monday, that run is skipped and it waits for
the next Monday.

## Next steps (not built yet)

- **Writing to Notion**: to update statuses or add rows, add calls to
  `client.pages.update(...)` or `client.pages.create(...)` in
  `notion_summary.py`. Start read-only until you trust what it detects.
- **Emailing the summary**: swap or add to the file-save step in `main()`.
