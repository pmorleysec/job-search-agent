# Dashboard

A single private page that shows the search at a glance. It opens on **This week** (dated next steps with buttons, new matches from the last search, a status funnel, the schedule, one pattern worth noticing) and has an **All applications** tab with the full tracker as a sortable, filterable table.

The page is a snapshot: the skill rebuilds it from the tracker, so the tracker stays the one source of truth. Buttons on it can't run Claude; each one copies the exact request ("Prep me for my Acme interview.") for the user to paste into a chat.

## When to update it

- At the end of every search, interactive or scheduled
- After any tracker change (status, next step, a new evaluation)
- When the user asks ("show my dashboard", "update the dashboard")

Skip it in a run that couldn't read the tracker.

## How to build it

1. Copy `templates/dashboard.html`. Never edit the template inside the skill.
2. Replace everything inside `<script id="dashboard-data" type="application/json">…</script>` with the user's data in the shape below. Leave the rest of the page as it is.
3. Write it as JSON with `<`, `>` and `&` escaped as `\u003c`, `\u003e` and `\u0026`, so text from a posting can't close the script tag. The page itself only ever inserts values as text.
4. Deliver it:
   - **Artifact tool available:** update the same private page each time. Record its URL in `profile.md` → `dashboard.url` the first time, and republish to that page afterwards rather than making a new one. Mention the link at the end of the run in one line.
   - **No artifact tool, local workspace:** save it as `dashboard.html` in the workspace folder. It opens in any browser.
   - **No artifact tool, Google Drive:** Drive doesn't display HTML pages, so save `dashboard.html` there for download and say it opens in a browser after downloading.

## Data shape

```json
{
  "generated": "2026-12-30",
  "name": "Dana Whitfield",
  "schedule": "Mondays and Thursdays at 6:40 AM",
  "lastRun": {"date": "2026-12-28", "label": "Mon Dec 28, 6:40 AM", "newCount": 2, "closed": ["Juniper Health Partners"]},
  "nextRun": "Thu Dec 31",
  "pattern": "One sentence, or null",
  "rows": [
    {"company": "", "role": "", "location": "", "move": "", "pay": "", "fit": "Strong", "fitPct": 84,
     "status": "Applied", "dateFound": "2026-12-10", "dateApplied": "2026-12-18",
     "nextStep": "Follow up", "nextDate": "2027-01-05",
     "brief": "link or relative path", "resume": "link or relative path", "posting": "URL"}
  ]
}
```

- One row per tracker row, using the tracker's statuses exactly (`Found`, `Evaluated`, `Drafted`, `Applied`, `Interviewing`, `Offer`, `Rejected`, `Closed`, `Skipped`, `Withdrawn`, `No response`).
- Dates are `YYYY-MM-DD`. `generated` is today's date in the user's time zone. "This week" shows any active row whose `nextDate` falls in the next 7 days or is past due.
- `nextStep` is short ("Phone screen, 10 AM", "Submit application"); put the date in `nextDate`, not in the text.
- Leave a field out rather than filling it with a guess. Links: full `https://` URLs, or paths relative to the page for local files.
- `pattern`: the same kind of one-line observation as the tracker's status summary (see `references/tracker.md`), only when there's a real one. Otherwise `null`, and the box is hidden.
- Remove the template's `"sample": true`. With it present the page shows a "Sample data" note and the paste-your-own panel.

## What never goes on the page

- The user's pay floor, private "why I left" notes, or anything from `work-history.md`
- Tracker Notes (they can hold recruiter names and private remarks)
- Contact details beyond the user's name

The page is private to the user, but they may share its link, so it holds only what they'd show a friend helping with the search.
