---
status: draft            # draft | active  (Setup sets active when finished)
last_updated: YYYY-MM-DD

workspace:
  backend: google_drive  # google_drive | local
  name: job-search

setup:                   # tracks the deferred onboarding steps
  work_history: resume_only   # resume_only | full  (full after the work-history interview)
  resume_prefs: not_asked     # not_asked | asked
  gaps_checkin: pending       # pending | done  (asked after 3+ briefs exist)

candidate:
  full_name: ""
  email: ""
  phone: ""
  linkedin: ""
  file_prefix: ""        # e.g. "Dana_Whitfield" → Dana_Whitfield_Resume_AcmeCorp.docx; blank for none

target_roles:
  primary: []            # titles, most wanted first
  fallback: []
  level: ""              # ic | lead | manager | director_plus | open
  employment_types: [full_time]   # full_time | part_time | contract | temp_to_hire
  industries_preferred: []
  industries_excluded: []

priorities: []           # ranked: pay, growth, stability, mission, flexibility, team, title

location:
  current: ""            # "Columbus, OH, United States"
  work_modes: []         # remote | hybrid | onsite
  remote_scope: ""       # "United States only" | "anywhere" | "US or Canada"
  time_zone_limits: ""   # "must overlap 9-5 Eastern" or blank
  max_commute: ""        # "45 minutes"
  max_office_days: null  # for hybrid, days per week
  travel_max: ""         # none | 25% | 50% | more
  relocation:
    open: no             # no | for_right_role | actively_want
    targets: []          # cities/regions, or ["anywhere in United States"]
    excluded: []
    needs_assistance: unknown
    household: ""        # "two adults, one child, a dog" (no names)
    factors: []          # cost_of_living, housing_rent, housing_buy, schools, climate, family, taxes, transit, partner_job_market
  work_authorization: [] # countries the user can work in without sponsorship
  needs_sponsorship: []  # countries where they'd need it
  clearance: ""          # held clearance, or blank

compensation:
  currency: USD
  pay_unit: annual       # annual | hourly (compare at 2,080 hours a year)
  target_range: ""
  target_confidence: firm   # firm | guess (guess = user unsure; first search reports where the market is)
  hybrid_pay_premium: ""    # e.g. "20%": hybrid/on-site postings must pay target + this
  minimum: ""            # private, scoring only
  must_have_benefits: []

hard_constraints: []     # each one a plain sentence; any posting that hits one is a blocker

timeline:
  available_from: ""
  deadline: ""

resume_sections:
  education: include     # include | omit
  certifications: include
  page_limit: 2

resume_rules:
  always_include: []     # lines the user wants on every version
  never_mention: []      # things to leave off every version

resume_style:
  font: Calibri

interview_prep:
  always_ask:            # questions added to every prep worksheet; edit freely
    - "How do I compare to other candidates you are considering?"
    - "What would a typical day in this role look like for me?"
    - "What are some of the challenges this role might face?"
    - "What's one thing the best people in this role do that separates them from people who are just good at it?"

tracker:
  backend: google_sheet  # google_sheet | markdown | csv | xlsx | custom
  location: ""           # sheet URL or file path
  mapping: {}            # for custom trackers: schema column → their column

dashboard:
  url: ""               # the private dashboard page, once made (see references/dashboard.md)

search:
  strictness: strong_and_good

schedule:
  enabled: no
  cadence: mon_thu       # weekdays | mon_thu | weekly
  time: "06:40"          # early morning, local time
  time_zone: ""          # e.g. America/New_York
  brief_limit: 5         # 5 | 10
  notify_min_fit: 80     # push only at or above this fit %; 80 = Strong only, 60 adds Good
  pause_after_weeks_inactive: 4
  task_id: ""
---

# Profile

## Archetypes

Role families this person targets. Setup drafts these from the answers; the user confirms them. Evaluate matches every posting to one.

| Archetype | What the employer is buying | What to emphasize | Proof points (from work-history.md) | Fit |
|---|---|---|---|---|
| | | | | primary / secondary / adjacent |

## Story

Why they're looking, in two or three sentences, framed the way they'd say it in an interview. Used for cover letters and briefs; never put on the resume.

## Strengths

The 3–5 things they're best at, each with the accomplishment that proves it.

## Honest gaps

Things postings often ask for that they don't have, and how to handle each one honestly (e.g. "No PMP: point to 6 years running projects end to end; don't claim the cert"). Filled in by the honest-gaps check-in after a few evaluations (see references/onboarding.md).

## What the search has taught so far

Patterns from earlier applications: what got responses, what didn't. Updated as the search goes on.
