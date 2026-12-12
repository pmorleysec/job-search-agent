# Setup (onboarding)

Setup turns a conversation into the workspace files the other modes read. It's split so the user sees jobs quickly:

- **Quick setup** (Rounds 1–7, about 10–15 minutes): the resume plus what Search needs. Ends with an offer to run the first search.
- **Deeper steps later**, each asked when it starts to pay off:
  - the full work-history interview and resume preferences, the first time the user tailors a resume (see "Work-history interview" and "Resume preferences" below)
  - the honest-gaps check-in, after a few roles have been evaluated (see "Honest-gaps check-in" below)

Setup also runs again whenever the user wants to change something ("I'm open to relocating now", "add product manager roles").

## How to run it

- Start by telling the user, once, in a sentence or two: their answers stay in their own workspace folder, and they can skip any question, especially the personal ones (why they left a job, work authorization, household details).
- Ask in **rounds**, not one long form. One topic per round, no more than about 5 questions.
- Use multiple-choice questions (the AskUserQuestion tool, if available) for anything with a fixed set of answers: work mode, relocation, storage, tracker. Use open questions for history and goals.
- Skip questions whose answers are already in the resume or an earlier answer. Confirm them instead ("Your resume says Columbus, OH. Is that still right?").
- **Get clarity before moving on.** When an answer is vague, could mean more than one thing, or is a term the skill will have to score or search on ("overall fit", "good culture", "flexible hours", "decent pay", a title that looks misspelled), ask one short follow-up before saving it. Tell the user why in a line the first time: the more specific the answers, the better the search finds the right role instead of just any role. Keep it to one follow-up per answer, offer examples to choose from, and save what they say in their words. If they'd rather leave it broad, accept that.
  - **Ask one thing per question.** A follow-up that packs in two questions ("how much more pay, and how many office days?") usually gets only the first answered. Ask the second one separately, or record it as `unknown`.
  - Typical cases: a custom priority ("overall fit": ask what it would look like day to day), a title that looks misspelled or nonstandard (normalize it, e.g. "administrator coordinator" → "Administrative Coordinator", and confirm, since titles become search queries), a vague limit ("travel if needed": occasional, up to 25%, more?), or a preference vs a requirement ("prefers Eastern time": filter out other time zones, or just prefer?).
- Accept "skip" or "not sure". Record it as `unknown`, not as a guess.
- Write to the workspace after each round once it exists, so a session that ends halfway doesn't lose anything.
- On a re-run, read the existing profile first and only ask about what the user wants to change. Don't re-interview someone who said "I moved to Denver."

## Round 1: Resume and starting material

This always comes first; everything else builds on it.

1. Upload or paste your current resume, or link it from Google Drive. If you don't have one, say so and we'll build it from your answers.
2. Optional: anything else that describes your work. For LinkedIn, copy and paste your About and Experience sections. Old cover letters, performance reviews or project write-ups help too.

Don't fetch or scrape LinkedIn profiles; use only what the user pastes.

If they gave a resume, convert it to `resume.md` (Summary, Skills, Experience; each job as `### Employer | Location | Dates`, then a bold title line and bullets) and pre-fill `work-history.md` from it. Hold both until Round 2 creates the workspace, then save them. When converting:

- **Read the page header and footer too.** Names and contact lines often live there, not in the body.
- **Leave out references.** Don't copy a References section (other people's names, phones, emails) into the workspace. Tell the user it was left out and that references are usually given on request.
- **Strip formatting leftovers** (highlighting, tracked changes, stray comments) so they don't carry into tailored versions.
- **Check the dates.** If more than one job is marked "Present", or jobs overlap, ask which are still current and, for overlaps, whether one was part-time, contract or freelance. Record the answer; Tailor uses it to present the overlap honestly.

If they have no resume, skip ahead to Round 2, then run the **Work-history interview** (below) before Round 3. Search needs at least a basic history to score fit.

## Round 2: Contact details and workspace

1. Contact details: name, phone, email, LinkedIn URL, city. Take whatever the resume has, show it to confirm, and ask only for what's missing.
2. Where should your job-search files live? (Google Drive / a folder on this computer.) Mention: if you'll want searches to run automatically on a schedule, Google Drive works best, since a scheduled run can't reach a computer that's asleep.
3. Folder name? Default: `job-search`.

Create the folder and copy the templates from `templates/` into it (see `references/workspace.md`). Save `resume.md` and `work-history.md` from Round 1. Fill in `candidate` and `workspace` in `profile.md`, and set `setup.work_history: resume_only` (or `full` if the interview already ran).

## Round 3: What you're looking for

1. Which job titles are you targeting? As many as apply, most wanted first.
2. What level? (individual contributor / team lead / manager / director and above / open)
3. Preferred industries or kinds of employer, and any you won't work for?
4. What are the top 3 things that matter most in your next job? Suggest pay, growth, stability, mission, flexibility, team, title. They can add more beyond the three, or name ones not on the list.
5. Employment type: full-time / part-time / contract / any. Open to 1099 or temp-to-hire?

From these and the resume, draft the `target_roles` and `archetypes` blocks in `profile.md`. An archetype is a role family plus what the employer is buying and what about the user to emphasize for it (see the template). Show the drafted archetypes to the user to confirm.

## Round 4: Where and how you work

1. Where do you live now? (Confirm from the resume if it's there.)
2. Which work modes will you accept? Multi-select: fully remote / hybrid / on-site.
3. If remote: within your country only, or anywhere? Any time-zone limits, and are they a requirement or a preference? If hybrid or on-site: longest commute you'll accept, and for hybrid, how many office days a week?
   - If they'll accept hybrid or on-site only for more money ("hybrid, but at a much higher rate"), ask how much more, as a percentage or an amount, and save it as `compensation.hybrid_pay_premium`. Search and Evaluate use it as the pay floor for those postings.
4. How much travel can the job involve? (none / up to 25% / up to 50% / more)
5. Are you open to relocating? (No / Yes, for the right role / Yes, I actively want to move)

Write the answers to `location` in `profile.md`. Turn hard limits into entries under `hard_constraints`.

## Round 4b: Relocation (only if they're open to moving)

Skip this round entirely if the answer to Round 4 question 5 was No.

1. Where would you move? Specific cities or regions, or "anywhere in <country>". Anywhere you won't go?
2. What matters about a new place? Pick any: cost of living, renting vs buying, schools, climate, being near family, state or local income tax, public transit, a job market for a partner.
3. Who would be moving with you? (just you / partner / kids / pets; no names needed)
4. Would you need relocation assistance from the employer to make a move work?

Write the answers to `location.relocation`.

## Round 5: Pay, authorization and dealbreakers

1. Target base pay range, and the currency. Accept hourly or annual, whichever they think in, and record which (`compensation.pay_unit`). Convert at 2,080 hours a year when comparing hourly with salaried postings.
   - If they're unsure ("I don't know what the market pays, let's say $35/hr"), save the number with `target_confidence: guess` and offer a quick market check for their target titles and location, with sources. Either way, the first search should report whether most matches post above or below the target (see `references/search.md`).
2. The minimum you'd accept. Private; used only for scoring.
3. Work authorization: which countries can you work in without sponsorship? (Skippable; ask only if it's relevant, e.g. they're targeting another country or mentioned a visa.)
4. Any dealbreakers? For example: a clearance requirement, no weekend shifts, no commission-only pay, no startups.
5. When can you start, and is there a deadline (notice period, end of severance, lease ending)?

## Round 6: Search sources

1. Any companies you want watched every run? (careers page URLs if you have them)
2. Job boards you already use or trust? (Indeed, a niche board for your field, a government jobs site)
3. Any companies to exclude? (current or past employers, places that rejected you recently)
4. How strict should the search be? (only strong fits / strong and good fits / include stretches)

Write `search-config.md` (format in `references/search.md`), including search queries generated from the target titles, locations and work modes. Show the queries so the user can adjust the wording.

## Round 7: Tracking and schedule

1. How do you want to track applications? (Google Sheet / markdown file in the workspace / CSV or Excel / I already have a tracker.) If they already have one, ask where it is and what columns it uses, and map those to the schema in `references/tracker.md`.
2. Should searches run automatically? (No, I'll ask / Yes)
3. If yes: how often? (Monday and Thursday, recommended / every weekday / once a week on Monday) What time? Default: early morning in their time zone.
4. If yes: how many full briefs per run? (5, recommended / 10) When should a run send a push notification? (only for Strong fits, 80%+, recommended / Good fits too, 60%+)

Create the tracker (see `references/tracker.md`). If they want a schedule and chose the local-folder backend, explain the catch first (see the backend table in `references/scheduling.md`) and offer to switch to Google Drive. Then write the `schedule` block and create the scheduled task as `references/scheduling.md` describes, including the note about automatic approval.

## Finishing quick setup

1. Show a short summary: target roles, archetypes, location rules, pay floor, dealbreakers, sources, tracker, schedule.
2. Ask the user to correct anything.
3. Set `status: active` and `last_updated` in `profile.md`.
4. Offer: "Want me to run a first search now?"

---

## Work-history interview (first time the user tailors a resume)

Runs when Tailor starts and `profile.md` → `setup.work_history` is `resume_only`, or before Round 3 if there was no resume. Tell the user why: a tailored resume is only as good as the detail it can draw on, and this takes about 15–20 minutes once.

The goal is a `work-history.md` richer than the resume, with the numbers and stories a tailored resume can pull from. Go **one role at a time**, most recent first, starting from what the resume already says:

1. Confirm employer, title(s), location and dates. Promotions at the same employer count as separate titles.
2. What are you proudest of from that job? Push for specifics: what you did, how big it was, what changed because of it.
3. Any numbers? Team size, budget, volume (tickets, clients, patients, sales, projects), percentages, time or money saved. Estimates are fine; mark them "(est.)".
4. Tools, software, equipment or methods you used day to day that aren't on the resume? For tools already on the resume without a job attached (e.g. "SAP, Concur" in a skills list), ask which job they used them in.
5. How did the job change or end? Anything that shows how they valued you: kept on when you were set to leave, an exception made (remote work, schedule), promoted, asked back, moved to part-time to keep you. These are often the strongest lines on a resume, and people rarely volunteer them.
6. Optional: why did you leave? Stored privately so cover letters can frame it well; it never goes on a resume.

Also ask about anything the resume doesn't say that would change how a job reads: was it remote, part-time or contract? How many people did they support? These details often turn a "gap" from an earlier brief into a strength.

Then: education, certifications and licenses (including in-progress ones); volunteer work, side projects, awards, languages; any employment gaps they'd like help explaining (optional).

For older or less relevant roles, offer to keep it brief ("anything from this job you'd want a recruiter to know?") rather than asking all six questions.

Probe gently when an answer is vague ("I improved processes"): ask what was broken and what it looked like afterwards. Don't put words in their mouth; record what they give, and mark what they don't know as unknown rather than estimating for them.

**Run the consistency check on answers as they come in**, not only at the start of a run. If an answer contradicts the resume (the resume says "Administrative Assistant", the user calls it "front desk receptionist"), ask which is the official title before saving. Explain why when it matters: a background check shows the real title.

When finished, set `setup.work_history: full`.

## Resume preferences (optional, first time the user tailors a resume)

Right after the work-history interview, or on the first tailor if the interview already happened. One message, every item optional, defaults applied when skipped:

- Page limit? (default: 2 pages for 10+ years of experience, otherwise 1)
- Any sections to leave off, such as education or certifications?
- Anything that should appear on every version (a skill line, a link to a portfolio)?
- Anything that should never appear?

Write the answers to `resume_sections` and `resume_rules`, then set `setup.resume_prefs: asked` so it isn't asked again.

## Honest-gaps check-in (after a few evaluations)

When `setup.gaps_checkin` is `pending` and at least 3 briefs exist in `briefs/`, ask at the end of the next interactive Evaluate (never in a scheduled run):

1. Show the requirements that came up as Missing or Partial in more than one brief ("3 of your last 4 roles asked for a PMP").
2. Ask: "What do job postings in your field often ask for that you don't have?" Accept anything they add.
3. For each gap, agree on how to handle it honestly (e.g. "No PMP: point to six years running projects end to end; never claim the cert"). Write these to the Honest gaps section of `profile.md`. Gaps that rule a role out (a required license, a clearance) also go under `hard_constraints`.

Set `setup.gaps_checkin: done`. Later, if a new gap keeps showing up, Evaluate can suggest adding it.
