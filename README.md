# First-Year Faculty Command Center

A personal operating system for your first year as full-time faculty at a new
institution — built to be used with Claude Code, so the assistant can read your
notes, walk you through reviews, and help you prep for the moments that matter
(annual review, course planning, the mid-semester slump).

## Who this is for

You. Specifically: someone who has taught before (instructor roles, a one-year
appointment) and is now starting a **full-time, continuing position at a new
institution**. The teaching itself isn't the hard part this year — the new
parts are service, advising, institutional culture, and building a record for
your annual review. This system is weighted toward those.

## How it's organized

| Directory | What lives there |
|---|---|
| `roadmap/` | Month-by-month guide to the first year, starting summer 2026 |
| `courses/` | One folder per course, built from templates in `courses/_templates/` |
| `journal/` | Weekly reviews — 15 minutes every Friday |
| `people/` | Who's who at your institution: mentors, staff, allies |
| `service/` | Service commitments tracker + meeting notes |
| `students/` | Office hours log, letter-of-rec tracker (see FERPA note inside) |
| `career/` | Accomplishments log, annual review prep, teaching portfolio evidence |

## How to use it with Claude Code

Open this repo in Claude Code and use the built-in skills:

- **`/weekly-review`** — Friday ritual. Claude walks you through the week,
  files the entry in `journal/`, and moves anything notable to your
  accomplishments log.
- **`/new-course`** — sets up a course folder from the templates when you get
  a new assignment.
- **`/prep-annual-review`** — when review season arrives, Claude assembles a
  draft narrative from your accomplishments log and journal entries.

You can also just talk: "I got asked to join a committee, should I?" — Claude
will check your `service/commitments.md` and the roadmap's guidance before
answering.

## The three habits that make this work

1. **Log accomplishments the day they happen** (`career/accomplishments.md`).
   Future-you writing an annual review narrative will not remember March.
2. **Do the weekly review.** Fifteen minutes. It's the flywheel for everything
   else here.
3. **Write down what you learn about the institution** (`people/`,
   journal entries). Culture knowledge is the biggest gap between a one-year
   appointment and a continuing role, and it compounds.

## Privacy

Keep this repository **private**. It will contain notes about colleagues and
students. Never commit student grades, IDs, or disability/accommodation
details — see `students/README.md`.
