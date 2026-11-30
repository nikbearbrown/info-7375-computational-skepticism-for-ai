# What is on the exam: INFO 7375 Computational Skepticism for AI, Fall 2026

**Updated 2026-11-30.** This page lists what Professor Bear has said is on the exam and what is not, from his exam notes of 2026-11-16, 2026-11-19 and 2026-11-30. If he says something different in class, what he says in class wins.

## Executive summary

- **On the exam:** Chapters 1 to 9, the calibration half of Chapter 11, one point from Chapter 12 (the AI is not accountable, you are), and what observability means.
- **Not on the exam:** Chapter 10 (visualization), the reliability diagram, the communicating half of Chapter 11, the rest of Chapter 12, and Chapter 13 (to be confirmed in class).
- **In the glossary to study, not on the exam:** FWER versus FDR; ECE versus MCE; aggregate versus subgroup calibration; MCAR / MAR / MNAR; Cohen's kappa; causal graphs.
- **Ideas, not techniques:** you need to know what explainability and robustness mean. You do not need to know how SHAP, LIME or particular attacks work.
- **Format:** 100 points on paper. Five cases at 10 points each, and ten multiple-answer questions at 5 points each. The format, the scoring and how to practise are in the [README](README.md).
- **One page of the terms:** the [cheat sheet](https://github.com/nikbearbrown/interview-bank/blob/main/info-7375-computational-skepticism-for-ai/ma-exams/CHEAT-SHEET.md).

## Chapter by chapter

| Chapter | On the exam | Not on the exam |
|---|---|---|
| The two opening agent chapters | What observability is: measuring and recording what a running model or agent does, so you can investigate it. Observability is not evaluation | The rest |
| 1. The Skeptic's Toolkit | All of it, including the five supervisory capacities, Goodhart's law, falsifiability and the fluency trap | |
| 2. The Confidence Illusion | Probability and likelihood, base rates, Bayes, calibration, overconfidence, detecting distribution shift | The reliability diagram; FWER versus FDR; ECE |
| 3. Data Validation | The rest of the chapter. Why exploratory data analysis matters can be a multiple-answer question | A case about exploratory data analysis; the missingness types MCAR, MAR and MNAR |
| 4. Robustness | What robustness is, what an adversarial example is, what a perturbation is; prompt injection; natural adversarial examples | The other attack classes (gradient-based, query-based, transfer, patch). For later, to be confirmed: FGSM and the budget, PGD, adversarial training, randomized smoothing, verification |
| 5. Model Explainability | What explainability, interpretability and transparency mean; faithful versus plausible; counterfactual explanation | How LIME, SHAP and the other attribution methods work |
| 6. Bias | The ten ways bias gets in; whether it lives in the sample, the labels or the structure; bias of an estimator; inverse probability weighting; Pearl's ladder, rungs 1 and 2 | Cohen's kappa and causal graphs (both stay in the glossary to study) |
| 7. Fairness Metrics | The fairness criteria and the impossibility theorem | |
| 8. Validating Agentic AI | All of it: prediction system versus consequence system, and the named agent failures | |
| 9. Delegation and Trust | All of it: the delegation map, handoff conditions, verification cost against stakes, what not to delegate | |
| 10. Visualization Under Validation | Nothing | The whole chapter |
| 11. Communicating Uncertainty | The chapter opening and the section "Metrics and measures of trust calibration": the Brier score, temperature scaling, conformal prediction, what calibration cannot see | ECE versus MCE; aggregate versus subgroup calibration; the reliability diagram; the verb taxonomy; two readers, one document; saying you do not know in writing; the peer critique sections |
| 12. Accountability | One point: the AI is not accountable, you are. When you sign off, it is as if you did the work | The rest of the chapter |
| 13. The Limits of AI | Nothing | The whole chapter (to be confirmed in class) |

## Questions you can expect

**In the cases (Part A):**

- **One case is about an accuracy claim.** Ask first how it was calculated. Look for a small dataset, settings adjusted until the number came out right, the other runs not shown, no confidence interval and no power calculation.
- **One case is a bias case.** It asks which kind of bias it is, using Chapter 6's ten ways in. "It is biased" is not an answer.
- **In every case, every adjustment must be recorded.** Inverse probability weighting, reweighting, imputing missing values, dropping rows, changing a threshold: each one with the assumption it rests on. An adjustment nobody recorded is a real defect.
- **In every case, ask who checks what.** Are the checks there, are they the right checks, and is the right party, AI or human, doing each one? A check that cannot fail checks nothing.

**In the multiple-answer questions (Part B):**

- **One question shows a fitted model**, such as a regression line through data points, and asks whether there is bias and where. Bias here is systematic error: the line misses in one direction over a stretch of the data or for one group.
- **One question gives short examples and asks rung 1 or rung 2.** Did anyone set X, or only watch it?
- **Probability questions use both probability and likelihood**, with dice, a 52-card deck or coins.
- **Why exploratory data analysis matters** is fair game: nobody can read ten thousand rows, people are good at seeing patterns in pictures, and summary numbers can hide the shape of the data.

## Where to study

| What | Where |
|---|---|
| The terms on one page | [Cheat sheet](https://github.com/nikbearbrown/interview-bank/blob/main/info-7375-computational-skepticism-for-ai/ma-exams/CHEAT-SHEET.md) |
| The priority terms, by theme | [Exam terms: the compact list](../docs/Exam%20terms%20-%20compact%20list.md) |
| The questions to ask of any case | [Case checklist](../glossary/CASE-CHECKLIST.md) |
| Every term, by chapter | [Glossary](../glossary/GLOSSARY.md) |
| Format, scoring and the two case practice exams | [README](README.md) |
| A study plan | [How to prepare](HOW-TO-PREPARE.md) |
| Multiple-answer practice | [Six practice exams](https://github.com/nikbearbrown/interview-bank/tree/main/info-7375-computational-skepticism-for-ai/ma-exams/practice-exams) and the [question bank](https://github.com/nikbearbrown/interview-bank/blob/main/info-7375-computational-skepticism-for-ai/ma-exams/question-bank/INDEX.md) |
| A practice coach you can run yourself | [Exam generator prompt](EXAM-GENERATOR-PROMPT.md) |

## Three things to know about the practice material

- **The two case practice exams in this folder are older.** They have seven cases and six multiple-answer questions, and they include cases from chapters that are not on the exam, such as the Chapter 10 chart case in practice exam 01. They are still good practice for the method.
- **The multiple-answer bank covers Foundations and Chapters 1 to 7 only.** There are no practice multiple-answer questions yet for Chapters 8, 9, 11 and 12, so study those from the chapters, the cheat sheet and the case checklist.
- **The cheat sheet is a draft.** It was written from the glossary, the term list and the exam notes, and Professor Bear has not signed it off.

## Not settled yet

- **Rung 3 of Pearl's ladder** (counterfactual). Rungs 1 and 2 were named for the exam; rung 3 was not.
- **How much of Chapter 4 beyond the required terms** is for later.
- **Chapter 13** is marked not on the exam, to be confirmed in class.
