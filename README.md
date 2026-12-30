# Job Search Agent

A Claude skill that runs a job search for one person: it interviews you once to learn your history and what you want, then finds postings, tells you honestly which ones are worth your time, writes a brief on each role (including the company and, if you'd have to move, what the move looks like), tailors your resume and cover letter, and keeps your tracker up to date.

It never invents experience, and it never applies or sends anything for you.

> Status: draft.

## What it does

| You | It |
|---|---|
| "Set me up" | Asks a few rounds of questions (work history, target roles, location and relocation, pay, sources, tracker) and writes your profile to a workspace folder |
| "Find jobs" | Searches job boards and company career pages, drops anything that breaks your rules, checks postings are still open, and shortlists the best matches |
| Pastes a posting | Scores the fit against your real history, flags dealbreakers, researches the company and writes a role brief |
| "Tailor my resume for this" | Rewrites your resume and drafts a cover letter for that posting, runs an independent review for made-up claims, and produces .docx files |
| "Prep me for my Acme interview" | Builds a worksheet: a 60-second intro, your real stories for the role's top problems, likely questions with talking points, honest answers for your gaps, the pay answer, and your questions for them |
| "Show my dashboard" | Opens a private page: a This week view of what needs doing, with buttons that copy the request to paste into Claude, and an All applications table you can sort and filter |
| "I applied to Acme" | Updates the tracker; "where do things stand?" gives a status summary |
| "Search for me twice a week" | Sets up a scheduled search that writes briefs for the top 5 (or 10) matches and pings you when something scores Strong |

See [`examples/sample-brief.md`](examples/sample-brief.md) for what a role brief looks like.

## Install

**Claude app (claude.ai or desktop):** make sure code execution is on (Settings → Capabilities), then go to Customize → Skills, click **+**, choose **Create skill → Upload a skill**, and upload the ZIP. The ZIP must contain the `job-search-agent` folder itself, not just the files inside it. Connect Google Drive if you want your files and tracker there.

**Claude Code:** copy the folder to `~/.claude/skills/job-search-agent/` (or your project's `.claude/skills/`).

Then say "set up my job search."

## Where your data lives

Nothing about you is stored in the skill. Setup creates a workspace folder, either in Google Drive or on your computer, and everything goes there:

```
job-search/
├── profile.md         # your targets, location rules, pay floor, dealbreakers
├── work-history.md    # your full history, richer than your resume
├── resume.md          # your baseline resume
├── search-config.md   # the queries and companies it searches (edit freely)
├── tracker.md         # or a Google Sheet / CSV / your own tracker
├── briefs/            # one brief per role
├── applications/      # tailored resumes and cover letters
└── runs/              # a log of every search
```

Your history is sent to the AI model when the skill runs, like anything else you type to Claude. If you keep the workspace inside a git repo, don't commit it: the included `.gitignore` excludes `job-search/`.

## How it's built

`SKILL.md` is a short router: find the workspace, check the files agree with each other, pick a mode. Each mode lives in its own file under `references/`, loaded only when needed:

- `onboarding.md`: the Setup interview, round by round
- `workspace.md`: folder layout and the Google Drive / local backends
- `search.md`: query building, location rules, de-duplication, liveness checks
- `evaluate.md`: fit scoring, blockers, posting legitimacy, company research
- `relocation.md`: cost of living, housing, taxes, commute and assistance for roles that need a move
- `role-brief.md`: the brief template
- `tailor.md`: resume and cover letter, keyword check, authenticity pass, independent grounding review
- `interview-prep.md`: interview worksheets and the follow-up after
- `tracker.md`: one schema, several backends
- `dashboard.md` + `templates/dashboard.html`: a private dashboard page rebuilt from the tracker after every search and update
- `scheduling.md`: optional scheduled searches (Mon & Thu by default), with run limits and notifications

A few design choices worth calling out:

- **Postings are treated as untrusted input.** Job descriptions and web pages are read for facts only; instructions hidden in them are ignored.
- **A second agent checks for fabrication.** Before a resume is finalized, a fresh subagent with no other context reviews it as a hiring manager and flags any claim it can't tie to the source material.
- **Dealbreakers are hard stops.** A role that needs a clearance you don't have or an on-site office in a city you ruled out is never recommended, however good the rest looks.
- **The files check each other.** Every run compares your profile, work history and resume for contradictions (an old job still shown as current, mismatched dates) and stops to ask before building on a stale fact.

## How it was tested

The draft was run end to end on a real job search for executive and administrative assistant roles. The run covered onboarding from an uploaded resume, two live searches eight days apart, five role briefs, the work-history interview, and a tailored resume and cover letter checked by the independent reviewer. It produced 39 findings, all folded into this version. A few of them:

- Three of the first search's best matches had closed within eight days, so every search now re-checks tracked postings first and leads with what closed.
- Job boards' "remote" flag was wrong often enough that the skill now confirms work mode on the employer's own page.
- The independent reviewer caught about ten overclaims in the first resume draft (past work written in present tense, scope words the source didn't support), and now always gets the source files.
- The deferred work-history interview turned two "gaps" from earlier briefs into strengths (an already-remote job, supporting several executives at once), so Tailor now re-checks the brief after the interview.

## Acknowledgments

Some ideas here (a first-run onboarding interview, role archetypes, posting legitimacy and liveness checks, a single application tracker) were inspired by [career-ops](https://github.com/career-ops-hq/career-ops) by Santiago Fernández de Valderrama (MIT). This project shares no code with it.

## License

MIT. See [LICENSE](LICENSE).
