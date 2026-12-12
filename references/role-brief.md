# Role brief

One brief per evaluated posting. It's written for the user to read in five minutes and decide. Lead with the verdict; put detail lower down.

Sections marked *(if applicable)* are left out entirely when they don't apply, rather than filled with "N/A".

## Format and where it's saved

The format follows `profile.md` → `workspace.backend`:

| Backend | Saved as | Name |
|---|---|---|
| Local folder | Markdown file in `briefs/` | `YYYY-MM-DD-<company>-<role>.md` |
| Google Drive | Google Doc in the `briefs` folder | `YYYY-MM-DD <Company> - <Role>` |

For a Google Doc, write the same content with real formatting: the title as the document title, `##` sections as Heading 2, tables as real tables, links as clickable links. Use the session's Google Docs or Drive connector (if a google-workspace skill is listed, follow it). If the connector can't create a Google Doc this run, save the markdown file to the Drive `briefs` folder instead, and say so.

Wherever the brief is saved, the tracker's Brief column links to it.

## Template

```markdown
# <Company> — <Job title>

**Verdict:** <Apply | Apply with caveats | Skip> · **Fit:** <Strong | Good | Marginal | Weak> (<NN>%)
**Location:** <Remote (US) | Hybrid, 3 days, Denver CO | On-site, Austin TX> · **Move needed:** <No | Yes, to <city>>
**Pay:** <posted range, or "not posted; market estimate $X–$Y"> · **vs your target:** <above | within | below | below your floor>
**Posting:** <URL> · **Posted:** <date> · **Legitimacy:** <Looks real | Some doubts | Likely not real>
**Evaluated:** <date>

<Two or three sentences: what the job really is, why it does or doesn't fit, and the one thing to know before applying.>

---

## The role
- What the job is day to day (3–5 bullets, plain language)
- Level, who it reports to (if stated), team

## The five problems they're hiring to solve
1. ...
2. ...

## Fit
| Requirement | Must-have? | Match | Evidence or gap |
|---|---|---|---|

| Dimension | Score (1–5) | Note |
|---|---|---|
| Requirements | | |
| Level | | |
| Location | | |
| Pay | | |
| Priorities | | |

**Gaps and how to handle them:** <for each real gap, one honest line on how to address it in the application or interview, or "no honest way around this">

## Location check *(if applicable)*
- **Confirm eligible states:** for a remote role limited to listed states or regions, list them and say whether the user's state is on the list. If it isn't, say so in the opening summary and suggest asking the recruiter before applying.
- **Over the commute or office-day limit:** say by how much and suggest the question to ask ("Is the three-day office requirement firm?").

## Pay
| | Amount | Source |
|---|---|---|
| Posted range | <range, or "not posted">; say "includes bonus/commission" if the posting does | posting |
| Market range for this title and location | <range> | <salary data source, date> |
| Your target / floor | <target> / <floor> | profile |

- One-line read: where this lands against the user's target and floor, and whether the posted range looks realistic for the level.
- If the posted range includes bonus or commission, say the base will be lower and suggest asking how base and variable pay split.
- Bonus, equity, commission or other pay if the posting or company states it. Benefits only if they match something the user listed as a must-have.
- If the role needs a move, whether the pay covers the cost-of-living difference (one line; detail is in Relocation).
- If pay isn't posted: the market estimate, and a suggestion for when and how to ask.

## The company
- What they do, size, ownership, where they're based
- Recent news (with dates)
- What it's like to work there, signals from the team this role sits on
- **Financial health** *(startups and smaller private companies)*: funding stage, last round (date, size, lead investor), total raised, time since the last raise, headcount trend, any layoffs, warning signs. End with a one-line read, labeled as a judgment: "Looks well funded", "Worth asking about runway" or "Real risk". Public companies get one line on revenue trend and layoffs.
- How this fits what the user said they care most about

## Relocation *(if applicable)*
<From references/relocation.md: bottom line, comparison table, assistance, questions for the recruiter, sources.>

## How to pitch yourself
- Which archetype this matches and what to lead with
- 2–3 accomplishments from work-history.md that map most directly to the top problems
- Keywords from the posting the resume should carry

## How to apply
- **Where:** the direct application link, preferably the company's own careers page or applicant system rather than an aggregator. Name the system if it's obvious (Workday, Greenhouse, Lever...), since it tells the user what the form will be like (Workday usually needs an account).
- **What it asks for:** resume, cover letter (required, optional or not accepted), portfolio or work samples, a salary-expectation field, screening or knock-out questions that are visible in the posting. Say "not visible until you start the application" when that's the case.
- **Deadline:** closing date if stated; otherwise how long it's been up, and a note that older postings fill fast.
- **History with this company:** earlier applications or contacts from the tracker (dates and outcomes), so the user doesn't apply twice by accident or miss a warm lead.
- **Suggested next step:** e.g. "Tailor the resume and apply this week", or "Ask the recruiter about eligible states first".

## Questions to ask
- Include one question for each priority that a posting can't show (e.g. "How does the manager like to work?" when the user cares about rapport).
- If the posting names a tool that's in the user's skills list but not tied to a job, add a note: be ready to say where you used it.
- 3–5 questions for the recruiter or hiring manager that get at the real unknowns (team size, why the role is open, on-site expectations, pay band)

## Legitimacy notes *(if any doubts)*

## Sources
- <every web source used, with date>
```

## Rules

- Every fit claim cites its evidence file. Every company fact and every number cites a source.
- Say "unknown" when something is unknown. Don't fill gaps with plausible guesses.
- The brief is about the job, not a pep talk. If it's a weak fit, the first paragraph says so.
- Don't paste the full posting into the brief. Link to it, and quote at most a short phrase where the exact wording matters.
- How to apply describes the application; it never starts one. Don't open the application form, create an account or fill in fields.
