# Team Capacity (GitHub Pages)

Static dashboard of sprint capacity vs commitment, load per person, epic allocation, and upcoming leave.
Jira provides sprints/issues; a Confluence page provides leave. A scheduled GitHub Action refreshes and commits `data/data.json`; Pages republishes automatically.

## Setup
1. Settings > Pages > Source: **Deploy from a branch** > `main` / `(root)`.
2. Settings > Secrets > Actions: add `ATLASSIAN_EMAIL` and `ATLASSIAN_TOKEN` (API token from id.atlassian.com).
3. Edit `config.json`: site URL, Jira board ID, Confluence page ID, story-points field ID, team roster and points per sprint.
4. Confluence leave page needs a table: `Person | Start | End | Note` with dates as `YYYY-MM-DD`; Person must match the Jira display name.
5. Run the workflow manually (Actions > Update capacity data > Run).

`data/data.json` currently holds SAMPLE data. Capacity = points_per_sprint x (workdays - leave days) / workdays.
Epics are read from the issue's parent; adjust in `scripts/fetch_data.py` if needed.
Local preview: `python3 -m http.server`, open localhost:8000.
