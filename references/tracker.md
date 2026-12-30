# Tracker

One row per posting, from the moment Search finds it to the final outcome. Every mode that touches a posting updates its row, so the user never has to enter anything by hand.

## Schema

The same columns in every backend:

| Column | Meaning |
|---|---|
| ID | Running number, never reused |
| Date found | When Search found it or the user pasted it |
| Company | |
| Role | Job title as posted |
| Location | Remote / Hybrid <city> / On-site <city> |
| Move needed | No / Yes: <city> |
| Pay | Posted range, or "est. $X–$Y" |
| Fit | Strong / Good / Marginal / Weak, with % |
| Status | See below |
| Date applied | Filled when status becomes Applied |
| Next step | Free text with a date: "Follow up 12/08", "Phone screen 12/03 2pm" |
| Brief | Link or path to the brief |
| Resume | Link or path to the tailored resume |
| Posting | URL |
| Notes | Short: what was emphasized, why skipped, who the recruiter is |

### Statuses

`Found` → `Evaluated` → `Drafted` → `Applied` → `Interviewing` → `Offer` / `Rejected` / `Withdrawn`

Side exits: `Skipped` (user decided not to apply), `Closed` (posting came down before applying), `No response` (applied 45+ days ago with no reply; set only after asking the user, or in a scheduled run's summary as a suggestion).

Only the user moves a row to `Applied`, `Interviewing`, `Offer`, `Rejected`, `Withdrawn` or `Skipped`, by telling you. The skill never assumes an application was sent, and a brief's "Skip" recommendation leaves the row at `Evaluated` until the user decides.

The skill sets `Closed` itself when a liveness re-check finds the posting gone (every search re-checks rows still at `Found` or `Evaluated`; see `references/search.md`). Add the date to Notes ("Posting closed by 12/10 re-check").

When a row moves to `Interviewing`, offer an interview prep worksheet in one line (see `references/interview-prep.md`). Link it in Next step once made.

## Updating rows

- Match an existing row on Company + Role (case-insensitive) or on Posting URL. Update it in place; don't add a duplicate.
- When the user says "I applied to Acme" and there are two Acme rows, ask which.
- After any update, confirm the row in one line: "Acme Corp, Senior Analyst → Applied (12/01)." Then update the dashboard (`references/dashboard.md`).

## Backends

`profile.md` → `tracker.backend` says which one. Setup creates it.

### Google Sheet

A Google Sheet named `Job Search Tracker` in the workspace folder, one tab `Applications` with the schema columns as the header row. Make the Posting, Brief and Resume cells links.

Read and write it through whatever Google connector the session has (a Sheets connector, or a Drive connector that can update the file). If the connector can't edit cells directly, rewrite the sheet from a CSV that includes every existing row, after reading the current contents first so nothing the user typed by hand gets lost. Keep any extra columns or tabs the user added.

If no Google connector is reachable in this run, don't skip the update. Write the change to `tracker-pending.md` in the workspace and tell the user; apply pending rows the next time the sheet is reachable.

### Markdown

`tracker.md` in the workspace: one markdown table with the schema columns. Easy to read in any editor and in GitHub; good for Claude Code users.

### CSV or Excel

`tracker.csv` or `tracker.xlsx` in the workspace. Use the `xlsx` skill if available, else openpyxl. If an Excel lock file (`~$tracker.xlsx` or `.~lock.tracker.xlsx#`) sits next to it, the file is open and saving will fail: tell the user and give them the row to add by hand.

### The user's own tracker

If they already have a tracker (a Notion database, an Airtable base, a spreadsheet with different columns), record its location and a column mapping in `profile.md` → `tracker.mapping`. Write to their columns; put schema fields they don't have into Notes. If the skill can't reach it this run, use `tracker-pending.md` as above.

## Status summary

When the user asks "where do things stand?", read the tracker and give:

- Counts by status
- Anything with a Next step date in the past or the next 7 days
- Applications with no update in 14+ days, as candidates for a follow-up
- One pattern worth noticing if there is one (e.g. "every Marginal-fit application so far has been rejected without a screen")

Keep it short. No pep talk.
