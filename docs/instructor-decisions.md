# Section setup and editorial record

Fall 2026 is the working term inferred from the current date and the request for this semester. Existing summer-2026/ records are historical and are excluded from the new course layer.

The implemented teaching decisions are the five-stage sequence; Claude Code and Python; ungraded Assessments; ten-day 100-point Assignments; 60/10/10/20 scoring; Canvas plus GitHub submission; optional explainers; and relevant companion notes only.

Before issuing dated deadlines, the instructor supplies in Canvas: section and meeting information, the first deadline and holiday adjustments, overall course grade formula, institutional boilerplate, late/resubmission rules, and quartile rules for ties and uneven cohorts. These are administrative fields, not blockers to using the lessons or drafting submissions.

The published course reading map selects exact files among duplicate chapters. It documents conflict markers and conceptual cautions rather than changing the narrative manuscript. No human rewrite gate or manuscript fact-check has been signed by the agent.

The directory had no Git association when inspected on 2026-09-06. A future publication must deliberately select teaching materials and exclude student submissions and grade records. No GitHub push is part of this conversion's completed state.


## 2026-12-11 Course Blueprint (spring 2027)

Spring 2027 is CRN 40015, section 13, Mondays and Thursdays 11:45 am to 1:25 pm, Boston. The new course template's draft is `course.draft.json`; `course.json` is unchanged because `scripts/neu_courseloop.py`, `scripts/test_neu_courseloop.py` and `scripts/validate_course.py` read it. Everything in the draft below the course-wide fields was drafted by Claude and is unapproved. These conflicts between the course's published documents are left open for the instructor:

1. **Which graded set.** The draft grades the ten 100-point Assignments listed in `course.json` and in the briefs removed on 2026-10-18 (`git show ea1b0fd:assignments/fall-2026/assignment-NN.md`), as AGENTS.md and SYLLABUS.md describe. Fall 2026 Canvas ran a different set: twelve items including two videos, the Boondoggle Report, the Reallocation Engine sequence and a 250-point final project (`assignments/fall-2026/README.md`). If the ten stand, their briefs need restoring; nothing was restored.
2. **Ten-day cadence against week-anchored due dates.** AGENTS.md says Assignments occur every ten days. The template dates each one ten days after its week's lab session, so the intervals run from 7 to 14 days: Jan 31, Feb 7, Feb 21, Mar 7, Mar 14, Mar 28, Apr 11, Apr 18, Apr 25 and May 2.
3. **Dates that land badly.** Assignment 10 falls due Sun May 2, inside the final exam period (Apr 26 to May 2). Assignment 5 falls due Sun Mar 14, the last day of spring break.
4. **Fifteen weeks in 24 class days.** The calendar gives 24 Monday and Thursday meetings. Weeks 1, 2, 6, 13, 14 and 15 meet once (lecture and lab in one session); weeks 13 and 14 share the week of Apr 12. `terms/spring-2027/term.json` records the rule.
5. **Week 1 load.** `docs/reading-map.md` puts chapters 00a and 00b before Chapter 1, so week 1 reads about 20,000 words.
6. **One shared case.** The lessons ask students to apply each instrument to their own small system. The draft adds one shared audit case for the labs (the job-search agent, `fixtures/job-search-agent/`); assignments still accept the student's own approved system. Lessons 6 and 7 ask for synthetic groups A and B; the labs use the case's location groups, labelled as teaching groups.
7. **No reference programs.** No lesson has `code/main.py`. Every worked outcome in the draft's labs was computed by Claude's scratch functions written from each lesson's Build It, and is labelled that way.
8. **Weeks 14 and 15 lecture decks (resolved 2026-12-11).** Both decks were built in the course's own deck style: `decks/Chapter 14_ Build Something Worth Auditing.html` and `decks/Chapter 15_ Ship a Contribution Another Person Can Verify.html`.
9. **Spring logistics not in the repo.** SYLLABUS.md still says Fall 2026 and names the GitHub folder `fall-2026/first-name-last-initial/assignment-XX/`; office hours, late work, resubmission, grade aggregation and the quartile tie rule are left to Canvas. The catalog title is "ST: Computational Skepticism".
10. **The repo's validator already fails.** `python3 scripts/validate_course.py` stops because `course.json` points at `assignments/fall-2026/assignment-01.md`, removed on 2026-10-18. The files added for the blueprint (`course.draft.json`, `fixtures/job-search-agent/`, `syllabus-policies.md`, `terms/spring-2027/`) are not in `course-layer-manifest.json`.

## 2026-12-11 Policy drafts (`syllabus-policies.md`)

Every `[NEEDS HUMAN INPUT]` marker stays, so gate C5 still waits on you. This repository has no policy text of its own, so the collapsed drafts under six markers are copied unchanged from your Prompt Engineering fall 2026 syllabus (`docs/original-syllabus.txt` in that repository), with line numbers. "Grading details" has no draft. Check three things:

1. **AI use.** The draft is the Prompt Engineering rule; this course's SYLLABUS.md has its own ("AI and academic practice"). Where they differ, this course's should win.
2. **Late work.** That syllabus says 5% per day in one place (line 206) and 10% in another (line 167).
3. **Attendance.** The registrar lists CRN 40015 as Traditional (in person) in Boston, so the on-ground wording applies.

## 2026-12-11 Lab rehearsal (`course.draft.json`)

Claude ran all 15 labs offline against the case files and the engine's `judge()` and script at `522711d`. These are agent runs, not dry runs: no `lab.dry_run` was written, and the "Ask Claude Code" steps, hand labels, role-plays, the peer critique and the classmate reproduction were left for a person. Every worked-outcome figure matched after the fixes.

**Fixed, to make the text match the files:** the persona's skill list (labs 1 and 4); lab 2 has fourteen skipped postings at −1.0, not fifteen; lab 3 notes the board file's trailing space in job 8184174's title; lab 5's rule summary includes +0.25 for a skill listed as familiar, and its worked outcome names the two other postings that drop; lab 7's claim that no threshold equalises the rates was false (both are 0 above 6.0), fixed in the text and the deck; lab 12 names the exact JSON keys behind its hash and says it is the first 16 hex digits; lab 15 adds the second fresh run and no longer expects the state files to hash the same (`last_run_at` differs). Labs 4, 8, 13, 14 and 15 now give the two commands that fetch the engine at `522711d`. `assignment_defaults.stuck` now reads "Office hours are on Zoom by appointment.", your wording from the Prompt Engineering syllabus; confirm it here.

**For you:**

1. **`learning-artifacts/` is git-ignored** (the `.gitignore` allow-list), so lab 14's "first commit" and lab 15's fresh-clone reproduction have nowhere to live in this repository. Decide where students commit.
2. **Lab 7** asks students to hand-label "5 skipped" postings but does not say which five.
3. **Lab 11** calls sentence 4 true by counting 3 machine-learning titles plus 2 data-science titles; that count is a judgement.
4. **Lab 13's F-1 STEM OPT claim:** "open to remote, F-1 STEM OPT" is in the fixture README, not the résumé file.
5. **The run record's "why" lines** sum to the recorded score for none of the 7 kept postings; re-scoring by the written rule matches all 7. The record is a byte-for-byte copy of the engine's own example output.
