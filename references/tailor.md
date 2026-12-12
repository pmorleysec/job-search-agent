# Tailor: resume and cover letter

Tailoring rewrites the baseline resume for one posting and writes a cover letter. It starts from the role brief and the user's ranked list of the five problems. If there's no brief yet, run Evaluate first.

**First-time check.** If `profile.md` → `setup.work_history` is `resume_only`, run the **Work-history interview** from `references/onboarding.md` before tailoring; tell the user it's a one-time step. If `setup.resume_prefs` is `not_asked`, ask the optional **Resume preferences** question from the same file. In an unattended run, skip both and don't tailor.

Read `resume.md`, `work-history.md` and the brief in full. `work-history.md` is the most valuable source: it holds the metrics and stories the baseline resume doesn't have room for.

**Re-check the brief after the interview.** If the work-history interview just ran, re-read the brief's fit table against what it turned up. The interview often turns gaps into strengths (a "remote experience: Missing" that turns out to be a current fully remote job). Update the brief and tracker if the fit band changes, and tell the user.

## 1. Plan the changes

**Summary.** Rewrite it for this role. Open with the framing the posting is looking for, name the domain, and point to the 2–3 strengths that matter most for the top-ranked problems. 3–5 sentences.

**Skills / tools.** Reorder so the ones the posting names come first. Add skills from `work-history.md` that the posting asks for and the user really has. Never add one they didn't list. If `profile.md` → `resume_rules.always_include` lists items (a skill line the user always wants kept), keep them in every version.

**Experience.** For each role: put the bullets most relevant to the top problems first; pull in accomplishments or numbers from `work-history.md` that fit this posting better than the current bullets; use the posting's terms where they honestly describe the same work. Don't force keywords.

**Don't change:** contact details, employers, titles, dates, the order of jobs, or any fact. Don't add sections the user chose to omit (`profile.md` → `resume_sections`) or anything in `resume_rules.never_mention`.

**Tense and timing.** Describe past jobs in past tense, and don't let the summary make past work sound current ("runs leadership meetings" when that was a job that ended in 2023). Say where the experience came from ("At the university, managed...").

**Overlapping jobs.** If jobs overlap and `work-history.md` doesn't explain why, ask the user (part-time? contract? a shift to remote?) before finishing. Then show it honestly on the resume, e.g. a line under the job: "Kept on remotely after relocating; moved to part-time." Unexplained overlaps are one of the first things a hiring manager asks about.

**Tools without a home.** If a tool the posting wants is in the skills list but not tied to a job, ask where it was used. Add that only as stated ("used SAP and Concur at the university"), without attaching it to tasks the user didn't name.

## 2. Keyword check

Compare the draft with the posting. Show a table in chat:

| Keyword or phrase | In resume? | Note |
|---|---|---|
| vendor management | Yes | Summary and role 1 |
| Salesforce | No | Not in work history; real gap |

Include every skill, tool, certification and role-specific verb the posting uses. Work in any important missing term that can go in honestly; list the rest as gaps.

## 3. Authenticity pass

Read every bullet and the summary again with one goal: it should sound like the user describing their own work, not a resume generator.

- Cut buzzwords: "leveraged", "spearheaded", "synergized", "results-driven", "demonstrated ability to", "fast-paced environment", "passionate". Use plain verbs: ran, built, cut, fixed, hired, shipped, trained.
- Make vague bullets specific with a detail from `work-history.md`, or cut them.
- Lead with action and result: "Cut invoice errors 40% by adding a two-person review" beats "Implemented a review process that improved invoice accuracy."
- One sharp bullet beats three smooth forgettable ones.

## 4. Independent review

The writer of a draft is the worst judge of it. If the session can start a subagent (an Agent or Task tool), give a fresh one, with no other context, the posting text, the ranked problems, the full draft resume and cover letter, **and the source material (`work-history.md` and the original resume)**, either inline in the prompt or as files it can read. Without the source files it can't do the grounding check. Ask it to act as the hiring manager and return:

1. Requirements and keywords from the posting the draft misses
2. Generic or filler phrasing that could describe anyone
3. Whether the cover letter sounds like a real person
4. A grounding check: any claim, number or scope it can't tie to the source material, or that looks inflated. Ask it to be strict about verbs and scope words ("managed", "led", "built", "end to end"), present tense for past work, and words the source doesn't use (e.g. "patients" when the source says "clients")

Apply what's accurate. If the grounding check flags something, verify it against `work-history.md`; if it isn't there, cut or soften it.

If no subagent is available, do this review yourself as a separate, deliberate pass, and tell the user it wasn't independent.

## 5. Build the resume file

Default format is `.docx` (most applicant systems read it cleanly). Use the `docx` skill if available; otherwise python-docx. Save to `applications/<company-slug>/` using the naming in `references/workspace.md`.

Default layout, unless `profile.md` → `resume_style` says otherwise:

```
[Name: 16pt bold, centered]
[Contact line: 11pt, centered, one line: city/state, phone, email, LinkedIn]
──────────
PROFESSIONAL SUMMARY
──────────
SKILLS            (single line or two, items separated by " | ")
──────────
PROFESSIONAL EXPERIENCE
Employer | Location                                   (bold)
Job Title                                Start – End   (bold italic, dates right-aligned)
• bullet
──────────
EDUCATION / CERTIFICATIONS   (only if the user includes them)
```

One font throughout (Calibri by default), section headings in bold caps, body 11pt, 6pt after paragraphs, margins about 0.5–0.75 inch. Keep to the page count in `profile.md` (default: 2 pages for 10+ years of experience, otherwise 1). If it runs long, cut content rather than shrinking the type below 10.5pt.

Then open the file and check it: page count, nothing cut off, headings in the right order.

## 6. Write the cover letter

Use the top 2–3 ranked problems as the spine.

- **Opening.** A specific, real observation about this company or role from the brief: something that shows the user paid attention. Never "I am excited to apply" or "I am writing to express my interest."
- **Body, 2–3 short paragraphs.** Each takes one top problem and shows, with a concrete example and number from the work history, that the user has solved something like it.
- **Close.** A forward-looking line that sets up a conversation. Not "I hope to hear from you" or "Thank you for your consideration."

Short paragraphs, no bullets, one page. Same font and margins as the resume, with the name and contact line as a header, then the date (the day the file is built, not the day the role was evaluated), company and hiring manager (if known), then the body, then "Sincerely," and the name.

## 7. Hand it over

Give the user both files, then a short change summary:

- **What changed:** summary framing and why, bullets pulled in from the work history, wording matched to the posting
- **Authenticity edits:** phrases cut and what replaced them
- **Keyword coverage:** how many of the posting's terms are covered, which important ones are missing and why
- **Gaps:** anything the posting asks for that the user doesn't have, and how the letter or interview can handle it honestly

If the work history holds something important that the baseline resume lacks, say so: the user may want it in `resume.md` permanently.

## 8. Record it

Update the tracker row: status `Drafted`, links to the brief and both files. Status becomes `Applied` only when the user says they submitted it.
