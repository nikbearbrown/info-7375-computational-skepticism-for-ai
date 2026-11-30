# Computational Skepticism exam notes, 2026-11-30

**Executive summary.** Professor Bear made one scope call today: the reliability diagram (also called the calibration curve) is not on the exam. It is a chart, and visualization is not on the exam. Calibration itself stays, with its numbers: the Brier score, Expected Calibration Error, Maximum Calibration Error, subgroup calibration, temperature scaling and conformal prediction. Bear's priority terms go from 116 to 115. Three questions are open for him and are listed at the end.

## Bear's words

Bear asked whether visualization is on the exam, and what is on the cheat sheet. Then: *"So what specifically about uncertainty is required? Because we're not really communicating uncertainty through visualization anymore."*

Claude answered that the required half of Chapter 11 is what uncertainty is and calibration, and pointed out that one required item, the reliability diagram, is a chart. Claude asked: "Does the reliability diagram stay on the exam now that visualization is out?" Bear: *"Drop it"*.

## Scope call

| Topic | On this exam? |
|---|---|
| Calibration: stated confidence matches how often the model is right | **Yes** |
| Overconfidence and miscalibration | **Yes** |
| Brier score, Expected Calibration Error, Maximum Calibration Error | **Yes** |
| Subgroup calibration, temperature scaling, conformal prediction, what calibration cannot see | **Yes** |
| The reliability diagram (calibration curve): drawing one or reading one | **No** (Bear, today) |
| Chapter 10 visualization, and the communicating half of Chapter 11 | No (already decided) |
| Why exploratory data analysis matters | Yes, multiple-answer only (decided 2026-11-16) |

## What changed today

- `docs/Exam terms - compact list.md`: calibration curve moved from Bear's priority terms to "Not on the exam"; the plain-words lines for overconfidence and miscalibrated no longer lean on the diagram; counts updated (priority terms 115, calibration group 10).
- `docs/Exam terms - shortlist.md`: the calibration curve entry moved from Part A to Part D under a new heading; the Chapter 11 section split now says the reliability diagram is out.
- `glossary/CASE-CHECKLIST.md`: the Chapter 11 note says the reliability diagram is not on the exam.
- `fall-2026-exam/EXAM-GENERATOR-PROMPT.md`: the practice coach is told not to test the reliability diagram or ask students to read one.

## Later the same day: four pairs moved to the glossary

Bear pasted four rows from the cheat sheet's look-alike table and wrote: *"same for this in glossary ... not exam"*.

| Pair | On this exam? |
|---|---|
| FWER versus FDR (family-wise error rate, false discovery rate) | No: glossary, to study |
| ECE versus MCE (Expected and Maximum Calibration Error) | No: glossary, to study |
| Aggregate versus subgroup calibration | No: glossary, to study |
| MCAR / MAR / MNAR (the missingness types) | No: glossary, to study |

- **Already in the course glossary** (`glossary/GLOSSARY.md`): ECE, MCE, Subgroup ECE, MCAR, MAR and MNAR. **Not in it:** FWER and FDR. That glossary is generated from the chapter decks, and no deck has those two terms; they are in the jargon glossary in the interview-bank repository.
- **Changed:** the compact term list (ECE, Expected Calibration Error and Maximum Calibration Error moved out of the priority terms, which go from 115 to 112), the shortlist (the three entries moved to Part D), the case checklist (three checks marked), the practice prompt (do not test the four pairs), `fall-2026-exam/WHAT-IS-ON-THE-EXAM.md`, `HOW-TO-PREPARE.md` (the MAR / MNAR look-alike row removed) and the student cheat sheet (v0.3).
- **Claude's reading, for Bear to confirm:** the call covers the named terms. The ideas next to them stay: that running many tests raises the chance of a false positive (multiple comparisons, p-hacking, the Bonferroni correction); that dropping rows with missing values can bias a result; and calibration parity across groups in Chapter 7, which the impossibility theorem needs.
- **Also today:** a page listing what is on the exam, `fall-2026-exam/WHAT-IS-ON-THE-EXAM.md`; the student cheat sheet rewritten to the scope; and the multiple-answer question bank cut to the scope (questions on off-exam topics moved to a `not-on-exam` folder in interview-bank).

## Not changed

- The student cheat sheet in the interview-bank repo still names the reliability diagram in its Chapter 2 line. It is draft v0.1 and stops at Chapter 7.
- `fall-2026-exam/practice-exam-01.md` still has a Chapter 10 visualization case (a truncated-axis bar chart), and `EXAM-PREP-GUIDE.md` and `HOW-TO-PREPARE.md` still list visualization as something to study.
- The case checklist's Chapter 11 block still has two items on verbs, although the verb taxonomy is not on the exam.
- The answer key of practice exam 02 and the older Chapter 9 case mention a reliability diagram as evidence to ask for. Left as they are.

## Still open

- **Epistemic and aleatoric uncertainty.** The case checklist asks students to name which kind it is. Aleatoric is only a secondary candidate on the compact list and epistemic is not on it. If "what uncertainty is" means this distinction, both should be priority terms.
- **Exam format.** The 2026-11-08 notes say 7 cases and 6 multiple-answer questions; the 2026-11-19 notes say five cases and ten multiple-answer questions.
- **Pearl's ladder, rung 3**, and what "explainability" means on the exam: both still open from 2026-11-19.
