# Workspace

The workspace is one folder that holds everything about this user's search. The skill reads it at the start of every run and writes back to it as the search goes on.

## Layout

```
<workspace>/
├── profile.md            # who they are, what they want, constraints (written by Setup)
├── work-history.md       # detailed history: every role, accomplishments, metrics, tools
├── resume.md             # their baseline resume in markdown (the structure tailoring builds from)
├── search-config.md      # generated search queries, sources, companies to watch, exclusions
├── tracker.md            # application tracker (when the markdown/CSV backend is chosen)
├── briefs/               # one role brief per evaluated posting (markdown locally, Google Docs on Drive)
│   └── 2026-11-27-acme-corp-senior-analyst.md
├── prep/                 # interview prep worksheets (markdown locally, Google Docs on Drive)
├── applications/         # tailored resumes and cover letters
│   └── acme-corp/
│       ├── Resume_AcmeCorp.docx
│       └── CoverLetter_AcmeCorp.docx
├── runs/                 # one short log per search run (what was found, what was skipped)
└── dashboard.html        # the dashboard page, when there is no artifact tool (see references/dashboard.md)
    └── 2026-11-27.md
```

Templates for `profile.md`, `work-history.md`, `resume.md`, `search-config.md` and `tracker.md` are in this skill's `templates/` folder. Setup copies them into the workspace and fills them in. Never edit the templates inside the skill.

## File naming

- Briefs: local folder → `briefs/YYYY-MM-DD-<company-slug>-<role-slug>.md` (lowercase, hyphens, no spaces); Google Drive → a Google Doc named `YYYY-MM-DD <Company> - <Role>` in `briefs`. See `references/role-brief.md`.
- Application files: `applications/<company-slug>/<Type>_<CompanyName>.docx`, where Type is `Resume` or `CoverLetter`. Prefix with the user's name if `profile.md` sets `file_prefix` (e.g. `Dana_Whitfield_Resume_AcmeCorp.docx`).
- Run logs: `runs/YYYY-MM-DD.md`. A second run on the same day appends to the same file.

## Backends

The user picks one during Setup. `profile.md` records it under `workspace.backend`.

### Local folder

A folder on the user's own computer. Works in Claude Code (any folder the session can reach) and in the Claude desktop app (a folder added with "Add folder"). Read and write with ordinary file tools.

Use this when the user wants their data on their own machine or doesn't use Google.

### Google Drive

A folder in the user's Google Drive, reached through a Google Drive connector. Works from the Claude app on any device and from scheduled runs in the cloud, which can't see a local computer.

- Markdown files are stored as plain `.md` files (or Google Docs if the connector can't store plain text). Keep the same names.
- The tracker can be a real Google Sheet (see `references/tracker.md`).
- Resumes and cover letters are uploaded as `.docx`. If the user prefers, also save a Google Docs copy.

If no Google Drive connector is available in the session, say so and offer the local backend for this run. Don't silently switch.

### No workspace available

If neither backend is reachable (for example, a plain chat with no folder and no connectors), the skill can still evaluate a single pasted posting from information the user provides in chat. Say clearly that nothing will be saved, and suggest setting up a workspace for anything beyond a one-off.

## Finding the workspace at the start of a run

1. If the user named a folder or Drive link in this conversation, use it.
2. Otherwise look for a folder named `job-search` (or the name in `profile.md` → `workspace.name`) in the connected local folders, then in Google Drive.
3. If you find more than one candidate, ask which one.
4. If you find none, this is a first run: go to Setup (`references/onboarding.md`), which creates it.

Read `profile.md` first. Its `workspace` block confirms the backend and the folder name, so later runs don't have to search.

## Writing rules

- Update files in place; don't create `profile-v2.md` style copies. Before a large rewrite of `profile.md` or `work-history.md`, save the old version as `<name>.bak-YYYY-MM-DD.md` in the same folder.
- Never delete anything in the workspace. If a file should go, tell the user and let them remove it.
- Write the run log even when a search finds nothing. "Nothing new" is useful information when the user checks back.
