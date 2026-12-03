# Notion AI agents

Final project for Python for MBAs at Columbia Business School. Three Jupyter notebooks that help a small team run its tasks and events in Notion.

## The three agents

- **Notion Task Agent** (`notion_task_agent/`): adds, edits, and lists tasks in a Notion task database. It asks for each field one at a time, finds people and events by name, and confirms before it writes anything.
- **Notion Summary Agent** (`notion_summary_agent/`): read-only. Builds a weekly summary of urgent tasks, upcoming events, and meetings, plus an optional Google Sheet preview. See its [README](notion_summary_agent/README.md) for setup and scheduling.
- **Notion AI Agent** (`notion_ai_agent/`): loads the other two and lets you ask for things in plain English. Claude decides which tools to call, such as adding a task or running the summary.

## Setup

1. Install the packages in `notion_summary_agent/requirements.txt`, plus `requests` and `anthropic` for the Task and AI agents.
2. Create a Notion integration and share your databases with it (steps are in each notebook).
3. Create a `.env` file in this folder. It is ignored by git. Fill in:

   ```
   NOTION_API_KEY=
   NOTION_TOKEN=
   NOTION_DATABASE_IDS=
   NOTION_TASKS_DATABASE_ID=
   NOTION_EVENTS_DATABASE_ID=
   NOTION_TEAM_OPTIONS=Leadership,Finance,Operations
   CALENDAR_MONTHS_AHEAD=1
   GOOGLE_SHEET_URL=
   ANTHROPIC_API_KEY=
   ```

4. Open a notebook from its own folder and run the cells top to bottom.

The code expects certain property names in the task database (Task Name, Status, Team, Assignee, Time Direction, Weeks Offset, Related Event, Deliverable Link) and an Event title property in the events database.
