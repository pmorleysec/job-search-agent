# Search

Search finds new postings that match the profile, drops the ones that can't work, ranks the rest and hands the best to Evaluate. It reads `profile.md` and `search-config.md` and writes a run log plus tracker rows.

## search-config.md

Setup generates this file; the user can edit it by hand. Format:

```markdown
## Queries
| name | query | enabled |
|---|---|---|
| ATS boards: primary titles | site:job-boards.greenhouse.io OR site:jobs.lever.co OR site:jobs.ashbyhq.com ("Operations Manager" OR "Program Manager") (remote OR "Denver, CO") | yes |

## Watched companies
| company | careers_url | enabled | notes |
|---|---|---|---|

## Job boards
| board | how to search | enabled |
|---|---|---|

## Title filters
positive: [titles and keywords a posting title should contain]
negative: [intern, junior, entry level, ...plus anything the user ruled out]

## Excluded companies
[names]

## Strictness
strong_and_good   # strong_only | strong_and_good | include_stretches
```

### Building the queries

Write 3–6 queries. Each one combines:

- **Where postings live.** Applicant-tracking-system domains are the most reliable sources because postings there are first-party: `job-boards.greenhouse.io`, `jobs.lever.co`, `jobs.ashbyhq.com`, `myworkdayjobs.com`, `jobs.smartrecruiters.com`, `apply.workable.com`, `careers.icims.com`. Add field-specific boards the user named (e.g. USAJOBS for US federal roles, a nursing or teaching board).
- **Titles.** The target titles and common variants (`"Operations Manager" OR "Manager, Operations"`). One query per archetype keeps results focused.
- **Location and work mode.** Build these from the `location` block:
  - Remote only: add `remote` and the country (`remote "United States"`).
  - Hybrid or on-site: add the home metro and nearby cities inside the commute limit.
  - Relocation targets: a separate query per target metro, so results don't drown the local ones.

Keep personal details out of queries. Titles, skills and places only.

**Two kinds of query.** The `OR` queries above are for web search. Job-board connectors and job-search tools usually want **one bare title per query** ("Executive Assistant", not `"Personal Assistant" OR "Remote Executive Assistant"`) and return nothing for combined queries. Pass location and remote as the tool's own filters, and run one call per title.

**Title filters for ambiguous titles.** Some titles pull in unrelated jobs. "Personal Assistant" returns personal-care aides, insurance "personal lines" roles, trust assistants and personal-injury legal assistants. "Assistant" alone returns medical, dental, teaching and research assistants. When a target title is ambiguous, add the obvious unrelated variants to the negative filter (e.g. `personal care, personal lines, personal trust, personal injury, caregiver, companion`). Filters match on **words**, not exact phrases, so "legal assistant" also catches "Legal Administrative Assistant".

## Running a search

0. **Re-check what's already tracked.** Before searching, re-check every tracker row still at `Found` or `Evaluated` (liveness check, step 4). Mark closed ones `Closed`. Roles in fast-moving fields can close within a week, and the user needs to know what's gone before seeing what's new.
1. **Collect.** Run every enabled query with web search. Check each watched company's careers page. Use any job-search connector available in the session (for example a job-board connector) with the same titles and locations. Collect title, company, location, work mode, posting URL, date posted and pay if listed.
2. **De-duplicate.** Drop postings already in the tracker (match on company + title, case-insensitive, or on URL) and postings already seen in earlier run logs. The same job is often posted on several boards; keep the first-party ATS link.
3. **Hard filter.** Drop anything that hits a hard constraint or a title filter, or comes from an excluded company. Apply the location rules below. Note what you dropped and why in the run log (counts plus a few examples), so the user can tell whether the filters are too tight.
4. **Liveness check.** For the postings that survive, open the posting URL and confirm it's still accepting applications. Drop closed ones.
   - A page with no posting on it (a login wall, a session-timeout page like "Are you still with us?", a careers home page) isn't proof either way. Check a second copy (the same posting on another board). If neither can be read, keep the posting and mark it `unverified`.
   - **Don't trust job boards' "remote" flag.** Aggregators often mark roles remote that the employer's own page lists in a city. Treat the flag as a hint; the work mode counts as confirmed only when the posting text or the employer's page says so.
5. **Quick score.** Give each remaining posting a quick fit read from title, level, location and the visible requirements: Strong / Good / Marginal / Weak (same bands as `references/evaluate.md`). This is a triage pass. Don't write a full brief yet. Quick scores lean on the title, so a full evaluation can move a posting down a band (an "Administrative Coordinator" title on what's really an entry-level compliance job). Say so when it happens.
6. **Shortlist.** Keep postings at or above the strictness level in `search-config.md`. Rank by quick score, then by the user's priorities from `profile.md` (pay, growth, flexibility...).
7. **Report.** Lead with what's changed: postings that closed since the last run, then the new shortlist, then still-open postings from earlier runs. Show the shortlist as a table: company, title, location/work mode, pay if listed, quick score, one-line reason, link.
   - **Group repeats.** Several near-identical openings at one company (three "Executive Assistant" roles at GitLab) go on one line with a count, not three.
   - **Flag what's unconfirmed.** Mark postings whose work mode isn't stated (put them in their own group, e.g. "Denver, work mode not stated") and postings that couldn't be confirmed open, so the user can tell confirmed from unconfirmed at a glance.
   - **Pay reality check, first search only.** Compare the user's pay target with the posted ranges of the matches. If most post well above it, say so plainly ("most remote EA roles here post $75K–$115K; your $35/hr target is about $72.8K, so it may be low"). If most post below it, say that too. Then ask which ones to evaluate in full. In an unattended run, don't ask: write full briefs for the top `schedule.brief_limit` postings (5 by default, or 10) as `references/scheduling.md` describes.
8. **Record.** Add every shortlisted posting to the tracker with status `Found` (see `references/tracker.md`). Write `runs/YYYY-MM-DD.md`. Update the dashboard (`references/dashboard.md`).

## Location rules

Read `profile.md` → `location`. A posting's location is one of: remote (with any country or time-zone limits it states), hybrid (with office location and days), on-site (with location), or unclear.

| Posting | Passes when |
|---|---|
| Remote | User accepts remote, and the posting's country/time-zone limits include the user. "Remote, US only" fails for a user outside the US who lacks US work authorization. |
| Remote, limited to listed states or regions | Keep it, whether or not the user's state is on the list. Mark `eligible_states` with the list and whether the user's state appears on it. The brief carries a "confirm eligible states" note (see `references/role-brief.md`). If the user's state isn't listed, the location score is 2. |
| Hybrid / on-site, near home | User accepts that mode, the office is within the commute limit, and the office days are within their limit. Estimate commute from the home city; say it's an estimate. |
| Hybrid / on-site, a little outside the limits | Keep it with a lower location score and a note when the commute is up to 1.5× the user's limit, or the posting asks for one more office day a week than they accept. Flag the extra day as a question for the recruiter. Beyond either margin, it fails. |
| Hybrid / on-site, in a relocation target | User is open to relocating and the city is in their target list (or they said "anywhere"). Flag `relocation: yes`. |
| Hybrid / on-site, elsewhere | Fails unless the user said they'd move anywhere. If they said "for the right role", keep it only if the quick score is Strong (80%+), flag `relocation: yes`, and say so in the report. |
| Unclear | Keep it, mark `location: unclear`, and check during Evaluate. |

Remote postings that require travel beyond the user's travel limit fail. Postings that require work authorization or sponsorship the user doesn't have fail.

**Pay premium for hybrid or on-site.** If `compensation.hybrid_pay_premium` is set, a hybrid or on-site posting must reach the user's target plus that premium (e.g. $35/hr + 20% = $42/hr, about $87.4K) to pass. If its pay range straddles the line, keep it and note that only the top of the range clears it. If pay isn't posted, keep it and check during Evaluate. Compare hourly and annual pay at 2,080 hours a year.

## Run log format

```markdown
# Search run, 2026-11-27

Closed since last run: 3 (Acme – Executive Assistant, ...)
Queries run: 5 · Companies checked: 12 · Raw results: 64
Duplicates removed: 18 · Already tracked: 7 · Closed: 4
Filtered out: 21 (location 9, title 6, constraint 4, excluded company 2)
Shortlisted: 14 (Strong 3, Good 8, Marginal 3)

## Shortlist
| # | Company | Title | Location | Pay | Fit | Why | Link |
|---|---|---|---|---|---|---|---|

## Filtered out (examples)
- <Company> – <Title>: on-site in Austin, not a relocation target

## Notes
- The Workday query returned mostly expired postings. Consider disabling it.
```

## Keeping the search healthy

After each run, look for signs the config needs tuning and mention them in the log's Notes: a query that returns nothing three runs in a row, a filter that removes most results, a watched company whose careers page moved, lots of postings in one location the user hasn't considered. Suggest the change; don't edit `search-config.md` without asking.
