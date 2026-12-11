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
8. **Weeks 14 and 15 have no lecture deck.** The draft leaves them as template slot pages.
9. **Spring logistics not in the repo.** SYLLABUS.md still says Fall 2026 and names the GitHub folder `fall-2026/first-name-last-initial/assignment-XX/`; office hours, late work, resubmission, grade aggregation and the quartile tie rule are left to Canvas. The catalog title is "ST: Computational Skepticism".
10. **The repo's validator already fails.** `python3 scripts/validate_course.py` stops because `course.json` points at `assignments/fall-2026/assignment-01.md`, removed on 2026-10-18. The files added for the blueprint (`course.draft.json`, `fixtures/job-search-agent/`, `syllabus-policies.md`, `terms/spring-2027/`) are not in `course-layer-manifest.json`.
