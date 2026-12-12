# Spring 2027 · The six one-session days

**Summary.** In spring 2027, six course weeks get one 100-minute class day instead of two: weeks 1, 2 and 6 (because of the first day of term, Martin Luther King Jr. Day and Presidents Day), weeks 13 and 14 (two course weeks share the week of Apr 12), and week 15 (Patriots Day). Each of those days must fit a 100-minute lecture and a 100-minute lab into one meeting. The plans below are defaults. Each keeps the lab's prediction, the deck slides that carry the lab's claim, and the lab steps that produce the record. The rest of the deck goes with the chapter reading, and any step left over becomes practice after class. Slide numbers are the order in each week's deck. Change any of it; the [schedule](README.md) and Canvas are unaffected.

Drafted by Claude on 2026-12-11 for the instructor to edit. No plan has been timed in a real room.

## Week 1 · Thu Jan 14 · A claim you can try to break

The first class of the term, so ten minutes go to starting the course.

| Minutes | What | From |
| --- | --- | --- |
| 0–10 | Course start: the five stages (predict, build, use, ship, verify), Claude Code on the Northeastern account (no API key), the course repository, Canvas for every date | — |
| 10–15 | Write the three predictions about the run record, each with a confidence and what would prove it wrong | Lab: predict, step 1 |
| 15–40 | Lecture: slides 2, 4, 7, 8, 10, 12, 13, 19, 22, 25, 29, 31, 32 | [Deck](<../../decks/Chapter 1_ The Skeptic's Toolkit.html>) |
| 40–90 | Lab steps 3–4, keeping the claim ledger as a table for now: check each claim against the run record, then ask Claude Code for the strongest counterexample and test it against the files | [Run sheet](../../labs/01-skeptics-toolkit.md) |
| 90–100 | Lab step 5: compare the statuses with your predictions; one sentence on what changed your mind | Run sheet |

**After class:** lab step 2 (the claim ledger in Python, with its refusals), then load your table into it; slides 3, 5–6, 9, 11, 14–18, 20–21, 23–24, 26–28 and 30, with Chapter 1.

## Week 2 · Thu Jan 21 · Confidence has to earn its number

Assignment 1 covers weeks 1 and 2 and is due ten days after this class.

| Minutes | What | From |
| --- | --- | --- |
| 0–5 | Write the predictions: the two forecasters' accuracy and Brier scores, and how many of the 25 mapped scores clear 0.5 | Lab: predict, step 1 |
| 5–30 | Lecture: slides 2, 3, 11, 12, 13, 15, 20, 23, 24, 30, 31 | [Deck](<../../decks/Chapter 2_ The Confidence Illusion.html>) |
| 30–90 | Lab steps 2–4: `brier()` with its input checks and reliability bins, the four-row example by hand and in code, the 25 scores against the rule and the base-rate forecast | [Run sheet](../../labs/02-probability-and-calibration.md) |
| 90–100 | Lab step 6: what each number measures, agreement with the rule or anything about Aarav | Run sheet |

**After class:** lab step 5 (Claude's stated confidence for the 7 kept postings, recorded as a statement, not a probability); slides 4–10, 14, 16–19, 21–22 and 25–29, with Chapter 2.

## Week 6 · Thu Feb 18 · Find the decision that produced the disparity

| Minutes | What | From |
| --- | --- | --- |
| 0–5 | Write the prediction: at which step the biggest gap between the two groups appears, and in which direction | Lab: predict, step 1 |
| 5–30 | Lecture: slides 2, 3, 6, 9, 12, 20, 21, 22, 25, 28, 33, 35, 37 | [Deck](<../../decks/Chapter 6_ Bias.html>) |
| 30–90 | Lab steps 2–4: the grouping rule, each group's count and rate after every step, the hard-location rerun on the same rows | [Run sheet](../../labs/06-bias-in-the-pipeline.md) |
| 90–100 | Lab step 5: Claude Code's other explanations for the gap; mark which ones these rows can tell apart | Run sheet |

**After class:** slides 4–5, 7–8, 10–11, 13–19, 23–24, 26–27, 29–32, 34 and 36, with Chapter 6. The lab fits whole because every step counts the same 25 rows.

## Week 13 · Mon Apr 12 · Try to defeat your own conclusion

Weeks 13 and 14 share this calendar week, one day each.

| Minutes | What | From |
| --- | --- | --- |
| 0–5 | Write the three predictions, dated: held-out case, changed assumption, second implementation | Lab: predict, step 1 |
| 5–30 | Lecture: slides 2, 3, 4, 6, 7, 16, 21, 25, 26, 27, 28 | [Deck](<../../decks/Chapter 13_ The Limits of AI.html>) |
| 30–90 | Lab steps 2–3: the replication runner over frozen cases, then a planted shared-error case | [Run sheet](../../labs/13-limits-and-replication.md) |
| 90–100 | Lab step 4: Claude Code's strongest counterargument to your week 5 conclusion; name the part you can measure | Run sheet |

**After class:** finish step 4's measurement; lab step 5 (redo the week 2 calibration and compare); slides 5, 8–15, 17–20 and 22–24, with Chapter 13.

## Week 14 · Thu Apr 15 · Build something worth auditing

Assignment 9 covers weeks 13 and 14 and is due ten days after this class.

| Minutes | What | From |
| --- | --- | --- |
| 0–5 | Pick two instruments and write one measurable prediction for each | Lab: predict, step 1 |
| 5–30 | Lecture: slides 2, 5, 6, 7, 10, 11, 15, 19, 21, 22, 23, 25 | [Deck](<../../decks/Chapter 14_ Build Something Worth Auditing.html>) |
| 30–55 | Lab step 2: the demonstration on the case, the explanation audit and the synonym probe | [Run sheet](../../labs/14-build-and-break-studio.md) |
| 55–90 | Lab step 3: start your own build, logging accepted, changed and rejected Claude suggestions | Run sheet |
| 90–100 | Lab step 4: a classmate critiques your instrument choice, or you record that no peer took part | Run sheet |

**After class:** slides 3–4, 8–9, 12–14, 16–18, 20 and 24, with the week 14 chapter.

## Week 15 · Thu Apr 22 · Ship a contribution another person can verify

The last class. Assignment 10 is due ten days after it, on May 2, in finals week; see [instructor decisions](../../docs/instructor-decisions.md).

| Minutes | What | From |
| --- | --- | --- |
| 0–5 | Write the predictions: which baseline outputs will be byte-identical across two fresh directories, and where a classmate's reproduction of your capstone will fail | Lab: predict, step 1 |
| 5–25 | Lecture: slides 2, 4, 6, 7, 9, 12, 17, 19, 21, 22 | [Deck](<../../decks/Chapter 15_ Ship a Contribution Another Person Can Verify.html>) |
| 25–65 | Lab steps 2–3: the baseline in two fresh directories, every output hashed, the two run records diffed field by field | [Run sheet](../../labs/15-capstone-and-transfer.md) |
| 65–100 | Lab step 5: a classmate reproduces your headline result from a fresh clone; record who, when and what happened | Run sheet |

**After class:** lab step 4 (Claude Code checks your capstone README against your files); slides 3, 5, 8, 10–11, 13–16, 18 and 20, with the week 15 chapter. Step 5 stays in class because it needs a classmate in the room.
