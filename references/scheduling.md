# Scheduled searches

A scheduled search runs Search on a timer, writes briefs for the best matches, and leaves a summary for the user. Nobody is watching when it runs, so it does less than an interactive run and never waits for an answer.

Settings live in `profile.md` → `schedule`. Setup Round 7 fills them in; the user can change them at any time ("move my search to Tuesdays", "turn off the schedule").

## Settings

| Setting | Default | Options |
|---|---|---|
| `enabled` | `no` | `yes` / `no` |
| `cadence` | `mon_thu` | `weekdays` (Mon–Fri), `mon_thu`, `weekly` (Mon) |
| `time` | early morning in the user's time zone, e.g. `06:40` | any time; prefer a minute that isn't :00 or :30, when scheduled runs bunch up |
| `time_zone` | from `profile.md` → `location` | IANA name, e.g. `America/Chicago` |
| `brief_limit` | `5` | `5` or `10`: how many full briefs one run writes |
| `notify_min_fit` | `80` | the fit % at or above which a run sends a push notification. 80 = Strong only; 60 also includes Good |
| `pause_after_weeks_inactive` | `4` | weeks without any user activity in the tracker before the schedule pauses itself |

Why these defaults: a Monday run catches what was posted Friday and over the weekend, a Thursday run catches the Tuesday–Wednesday wave, and an early-morning run leaves results ready at the start of the day. Applying in a posting's first few days matters more than running more often. `weekdays` is for people searching hard; `weekly` for people looking casually.

## How the run reaches the workspace

This depends on the backend in `profile.md` → `workspace.backend`. Explain it during Setup before the user picks one.

| Backend | Where the scheduled task runs | Catch |
|---|---|---|
| Google Drive | Claude app scheduled task in the cloud | None; this is the recommended choice for scheduled runs |
| Local folder, Claude app | Scheduled task set to require the user's computer | The computer must be on, awake and running the Claude desktop app at run time, or the run is missed |
| Local folder, Claude Code | cron (or another scheduler) running `claude -p` headless in the workspace's parent directory | The user maintains the cron entry; Setup gives them the line to paste |

## Creating the schedule

Use the session's scheduling tool (a scheduled-task tool in the Claude app). If none is available, say so and, for Claude Code users, give them the cron line instead. Never put the schedule somewhere that disappears when this session ends.

Give the task a clear name (`Job search: Mon & Thu`) and a self-contained prompt, since every run starts with no memory of this conversation:

```
Run a scheduled job search with the job-search-agent skill.
Workspace: <backend> folder "<name>".
Follow references/scheduling.md "What an unattended run does".
Do not tailor resumes, apply, or send anything.
```

After creating it, tell the user:

1. When it will run, in their time zone.
2. That a scheduled run stops whenever an action needs approval and usually nobody is there to give it. If the task doesn't already approve automatically, they should turn on **Automatically approve** in the task's settings (if their organization allows it), or runs will stall.
3. How to change or stop it: ask in chat, or edit the task directly.

Record the task name or ID in `profile.md` → `schedule.task_id` so later runs can find and update it.

## What an unattended run does

1. **Check it should run.** Read `profile.md`. Stop quietly if `schedule.enabled` is `no`. Pause the schedule and tell the user if the tracker shows an accepted offer, or if no tracker row has changed status in `pause_after_weeks_inactive` weeks.
2. **Check the workspace.** If the workspace or the tracker can't be reached, write nothing, and send the user a message saying the run failed and why (e.g. "Google Drive connector wasn't available"). Don't fall back to another location.
3. **Search.** Run `references/search.md` steps 0–6: re-check tracked postings and mark closed ones, then collect, de-duplicate, hard-filter, check liveness, quick-score, shortlist.
4. **Limit the work.** Quick-score at most 40 postings per run; if more survive the filters, keep the 40 with the best title and location match and note how many were left unscored. Write full briefs (`references/evaluate.md`) for the top `brief_limit` shortlisted postings, highest quick score first. Skip the pause in evaluate.md step 9.
5. **No tailoring.** Tailoring needs the user to rank the five problems, so it waits for them.
6. **Record.** Tracker rows: `Evaluated` for postings with a brief, `Found` for the rest of the shortlist. Write the run log and update the dashboard (`references/dashboard.md`); the summary message links it.
7. **Report.** See below.

## Telling the user

Every run leaves a short summary message (through the session's message or notification tool, if there is one; otherwise the run log is the summary):

```
Job search, Thu Dec 3: 2 tracked roles closed, 11 new matches, 5 briefs written.
Top: Acme Corp, Operations Program Manager: Strong (84%), remote
     Harbor & Pine, Program Manager: Good (72%), hybrid Denver (move)
     ...
Briefs: <workspace>/briefs/  ·  Full log: runs/2026-12-03.md
```

- **Push notification** only when at least one posting scores at or above `notify_min_fit`. Nobody wants a buzz for a list of Marginal fits.
- **Monday runs** also include the tracker items needing attention: next-step dates this week, and applications with no update in 14+ days (follow-up candidates). See the status summary in `references/tracker.md`.
- A run that finds nothing new still sends a one-line message, so the user knows it ran.

## Guardrails

- Never apply, submit a form, send a message to an employer, or create an account, scheduled or not.
- Never change `profile.md` or `search-config.md` in an unattended run. Suggested changes go in the run log's Notes for the user to approve.
- One run at a time. If a run finds the previous run's log for today still marked `in progress`, it stops.
