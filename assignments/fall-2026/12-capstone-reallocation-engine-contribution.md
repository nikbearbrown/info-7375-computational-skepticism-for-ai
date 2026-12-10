<!-- Source: Canvas export info7375-21966-st-computational-skepticism-sec-08-fall-2026-bos-1-tr-export.imscc. Rewritten 2026-12-10 at the instructor's direction: the final project can be any project, not only a Reallocation Engine contribution; repository access, process evidence and the no-API-key route were added. A Canvas copy-paste version was made from this text the same day. -->

> **Canvas assignment · 250 points · NOT PUBLISHED in Canvas yet · exported due date Sun Aug 16, 2026, 11:59 PM ET** (a summer 2026 date; reset it if this assignment is used this term)

# Final Project — A Working Professional Build (250 points)

## Executive summary

**What this is.** The course's final project: one real piece of software or research work, built to the standard a working professional would ship, run honestly, and packaged so a hiring manager can open it. **It can be any project.** A contribution to the Reallocation Engine is one option, not a requirement.

**What you hand in.** The project, in a working GitHub repository that Nik Bear Brown (GitHub user `nikbearbrown`) can open · the evidence of how you made it: your commit history, your `FRICTIONAL.md` log and your run logs · a verified-data attestation · an honest run · a pull request · a portfolio piece you can show an employer · an explainer video.

**How it is graded.** Doing the project, meeting every requirement below, earns up to 200 points (80%). The other 50 points (20%) are entirely relative: your work compared with everyone else's in the class.

**Validation is the point.** This course is about validating AI, so the question this project must answer is: *why do you believe its output?* A web app that works but shows no validation gets close to 200 at best. The rest is earned by showing how you know it works, and where it does not. See [Why do you believe it?](#why-do-you-believe-it-validation-is-the-point)

**How it is checked.** The instructor's auditing tool, [Frictional](https://github.com/nikbearbrown/frictional), runs on every final-project repository. It reads the project, its commit history and your `FRICTIONAL.md`, and it can install and run the project on a clean Linux machine. It reports evidence; it does not grade. People grade, against the table at the end.

**What you do not need.** An API key, and none may appear in your project. See [No API key needed](#no-api-key-needed).

> *"Can the model verify this against reality, or only against itself? If only against itself, it's yours."* — *The Reallocation Engine*, Ch 16, The Build and the Honest Run
>
> This is the project that turns the course's skepticism into a résumé line. You are not writing about a system. You are building something that runs, that a maintainer could merge, and that a hiring manager could open.

------------------------------------------------------------------------

## No API key needed

An API key only gives your code access to a language model, and every call made with it is billed to whoever owns the key. Northeastern does not pay for API keys. It does give you Claude through your Northeastern account, so you do not need a key for any part of this project:

- **Use Claude Code with your Northeastern account.** The Claude desktop app's Code tab, or the `claude` command in a terminal, works in a folder on your computer. For scripted or batch work, call it headless: `claude -p "your prompt"`. At Northeastern, Claude Code comes with a Claude Premium seat, which you request. Step-by-step setup: [Claude Desktop with your Northeastern account: no API key needed](https://github.com/nikbearbrown/info-7375-computational-skepticism-for-ai/blob/main/prerequisites/claude-desktop/README.md).
- **Or run an open-weights model on your own computer**, for example through Ollama, if your project needs a model inside its own code.

The app, your files and the commands Claude runs are on your computer; Claude itself answers from Anthropic's servers, through Northeastern's plan and within its usage limits. Every `claude -p` call counts against your limit, so run five and read the answers before you run a thousand.

**No API key anywhere.** Do not put an API key in your code, a notebook, a config or `.env` file, your repository or GitHub, and write your code so it never reads `ANTHROPIC_API_KEY`. Model calls go through `claude -p`. If `ANTHROPIC_API_KEY` is set on your computer, `claude -p` uses it instead of your Northeastern login; the setup page shows how to remove it.

Your project is run two ways. The instructor runs it on their own computer, signed in to Claude the same way, with no API key: code that needs a key will not run there. The Frictional audit's clean-machine run is not signed in to any model, so make sure your tests run without one (recorded or mocked model responses are fine), and say in your README which steps need a model and an internet connection.

------------------------------------------------------------------------

## What every submission must include: the repository and the evidence

These are entry conditions. Without them, the project cannot be graded.

1. **A working repository Nik Bear Brown can open.** Public, or private with GitHub user `nikbearbrown` added as a collaborator (read access is enough). "Working" means a reader on a clean machine can follow your README to install the project and run its tests. We have to be able to run the code.
2. **The evidence of your work.** Your real commit history, not one squashed upload at the end · `FRICTIONAL.md` with dated entries written as you worked (the course's [Frictional log rubric](../../prerequisites/frictional.md)) · `RUN_LOG.md` · the audit and test outputs your gates produce.
3. **Nothing private.** No credentials, API keys, personal data or private conversation transcripts in the repository or its history.

Run the same audit yourself before you submit, and fix what its **Next steps** list, most urgent first. It needs Python 3.10+ and Git, and nothing to install:

```bash
git clone https://github.com/nikbearbrown/frictional
cd frictional
./frictional audit /path/to/your-project --out ~/frictional-report-1
```

Then open `report.md` in the report folder. Add `--run` to have it install and test your project in a container (needs Docker or Podman).

------------------------------------------------------------------------

## Why do you believe it? Validation is the point

Every grader and every audit agent asks one question of your project: **why do you believe its output?** A web app that works but shows no validation gets close to 200 of 250 points (80%) at best.

Answer the question at the top of your README, in four parts. A README that explains your thinking is what makes the project easy for the audit agents, and for people, to check:

1. **What it is**, in one or two sentences.
2. **How to run it**: the exact commands, from a fresh clone, to install it, run it and run its tests.
3. **How you validated it**: the tests, the cases with known right answers, the comparison against an existing tool or a human check, and the results, with the commands that reproduce them.
4. **Why you made the decisions you made**: the choices, the alternatives you rejected, and your reasoning. `FRICTIONAL.md` holds the dated record; the README gives the summary.

**Ask yourself: "If I wanted to validate this, how would I do it?" Then do it.** For example, take a tool that reviews AI-generated code, says whether it is right or wrong, and labels the security bugs it finds by OWASP category and CWE number. Its validation could look like this:

- **Known answers.** Run it on code with documented vulnerabilities and known CWE labels, such as the NIST Juliet test suites or the OWASP Benchmark, and on clean code that has none.
- **Count both kinds of error.** Per CWE: how many of the real bugs it caught (recall), and how many of its flags were real (precision). A checker that flags everything catches every bug and is useless.
- **Compare against a baseline.** Run an existing static analyzer (for example Semgrep, Bandit or CodeQL) on the same files. Where do they disagree, and which one was right?
- **Check the labels, not just the flags.** Is the OWASP category and CWE number it names the right one for each finding?
- **Say what it cannot know.** A clean report is not proof of safe code. Name the bug classes your test set never covered.

Every number in that section comes from your own runs, never from a dataset's or a tool's own claims.

**Questions.** You can ask the instructor questions during the week before the deadline: about scope, your validation plan, or anything else. Ask early.

------------------------------------------------------------------------

## Step 1 — Choose your project (and clear the bar before you start)

Your final project is the one you pitched in the [Final Project Pitch Film](05-final-project-pitch-film.md). You may change it; log the change and the reason in `FRICTIONAL.md`. Any domain and any stack are fine. Name them.

Two shapes work:

- **Your own project:** a tool, pipeline, test harness, agent workflow, dataset or analysis in your own repository. For example: a Claude Code workflow for a specific profession, with tests and an evaluation log · a document-question-answering tool with a source-grounded test set and an honest failure analysis · a prompt-contract library with a test harness for one domain, built on synthetic data · a small tool plus a write-up of where Claude's output was wrong and how you caught it.
- **A contribution to an existing project:** a real, mergeable change to someone else's open repository, including the Reallocation Engine (below).

**If you contribute to the Reallocation Engine.** The engine ([`github.com/nikbearbrown/the-reallocation-engine`](https://github.com/nikbearbrown/the-reallocation-engine/)) is an evidence-first job-search system for international students and early-career technical workers. Its floor is the verified-data contract: *"Run the script and read the audit before you prompt. Never invent a count, a rate, or a coverage number."* Governance lives in `SNICKERDOODLE.md`, `DOMAIN.md`, `DATA_CONTRACT.md` and `recipes/_shared.md`. Gaps the book names, with their chapters:

- **Connectors:** a new ATS provider (Workday, iCIMS, SmartRecruiters, embedded Greenhouse, an Ashby variant; Ch 8), zero-token, writing to the unified postings schema, separating EMPTY from ERROR · employer-name entity resolution joining DOL ↔ USCIS ↔ SEC names (Ch 5, 7), with before/after join-coverage counts, a sample of rescued rows, and no fuzzy matching without human sign-off · an H-1B lottery-calendar / USCIS processing-time connector for the visa-timeline gate (Ch 10) · a metro wage-adjustment layer over BLS OEWS national numbers (Ch 9).
- **Scorers and harnesses:** a gate-behavior test harness proving liveness and timeline zero the composite (Ch 11, 16) · an ATS paste-test / parse harness with per-field PASS/FAIL (Ch 13) · a calibration-curve harness for the sponsorship scorer (Ch 5) · a provenance inspector or recipe↔card drift checker (Ch 14, 4) · a one-question-test / verb-taxonomy output linter (Ch 3, 5).
- **Modes, ledgers, dashboards:** a draft recipe promoted to runnable (`apply`, `followup`, `interview-prep`) · an override ledger + weights-profile switcher (Ch 11) · a skip-rate dashboard read against the ≥50% target, or a ghost-job prevalence dataset (Ch 15, 8), both respecting the `data/ats/` privacy rule.

**The bar every project must clear — read this before you commit to one:**

1.  **Every number traces to a record**: a file, a script output, a dataset row, a test result. Otherwise it is explicitly labeled *model-judgment* or *your-input*.
2.  It ships as a **two-customer pair**: an AI-facing instructions file (a recipe, `SKILL.md`, `AGENTS.md` or `CLAUDE.md`) with the nine required sections, **and** a human-facing card (`.card.md` or a README section) with **≥4 named failure modes**, including drift and contract-violation.
3.  It declares its **phase gates, each with a failure path** — *"if a gate has no failure path, it is not a gate, it is decoration."*
4.  It writes an **audit** and a **`RUN_LOG.md`** entry every run.
5.  It prefers **"not implemented yet"** to fabrication.
6.  It keeps **all private data uncommitted**, and **never self-certifies honesty**: a human signs the attestation.
7.  **No finding-shaped output without a script behind it.** Output that looks like a finding but has no code or record behind it is the failure this course exists to prevent, and is graded as such.

If your project can't meet all seven, pick a smaller one that can. A tight, correct test harness is worth more than an ambitious tool that fabricates coverage.

------------------------------------------------------------------------

## Step 2 — Build it (code + the two-customer pair) (72 pts)

Give the repository a clear structure: code under `scripts/` or `src/`, the instructions file and card under `recipes/` or `docs/`, data under `data/` (private data gitignored), reports under `reports/`, generated artifacts under `output/`. It is judged as a working professional's work, on two axes:

- **It works (48).** The code runs, does what it claims, and clears its own **testable handoff conditions**: *"the scan returns real records with provenance,"* never *"it looks done."* A connector pulls real data and separates EMPTY from ERROR. A harness fails on the bug it targets and passes when that bug is fixed. A matcher or resolver reports real before/after coverage on real data. A model-backed step shows what the model was given and what came back.
- **The two-customer pair (24).** The **AI instructions file**: complete, explicit, imperative, read-first order, verbatim commands, stop conditions, log template, with the **nine required sections** (executive summary, required reads, phase gates, primary stored tools *or* "no stored script exists," workflow, output contract, verification checks, logging rules, stop conditions). The **human card**: purpose, what it can and can't verify, dependencies, annotated commands, what it produces, and **≥4 failure modes**, including **drift** and **contract-violation**. Update both in the same commit.

------------------------------------------------------------------------

## Step 3 — The verified-data attestation (28 pts)

Prove the contract holds for your project:

- **The verified-vs-inferred boundary table** — the "Give to AI / Keep for yourself" split, applied to your project: every field and number it emits, labeled *record* / *script-output* / *local-evidence* / *external-source* / *model-inference* / *your-input* / *missing*.
- **Every number traces.** For each figure your project reports (a coverage count, a rate, a score, a PASS/FAIL), name the script and the record it came from. A model judgment is labeled as one, not printed as a fact.
- **The ethics gate, passing:** (a) **Privacy**: no private file, credential or personal data staged for commit, and your privacy check clean. In the Reallocation Engine that is `npm run doctor`; in your own repository it is a check you write or adopt (for example a secret scan plus `git status` against your `.gitignore`). Show its output. (b) **Honesty**: nothing your project generates misrepresents status or invents a metric. *If either fails, the run does not happen.* Show the gate passing.

------------------------------------------------------------------------

## Step 4 — The honest run (28 pts)

Run your project for real and report it:

- **A plausibility audit before you trust the output.** Sanity-check a batch with the checks your domain needs. Does a zero in a hard constraint collapse the result, or only lower it? Does an out-of-range input get rejected, or quietly scored? (In the Reallocation Engine: does a ~0 sponsorship collapse the composite; does a role past the OPT window get gated, not merely down-weighted?) Catch the failure that *"ran, looked reasonable, and was wrong in exactly the way fluency hides."*
- **Real terminal output, pasted, not described** — the actual commands and their actual output.
- **A deliberate break attempt.** Try to make your own project produce a wrong answer: a false match, a stale record scored as current, a gate that behaves like a vote, a model answer accepted without its source. Report what you found. *The break attempt is worth more than a clean run.*
- **The metric readout, if your project touches decisions**: coverage before/after, PASS rate, error rate, calibration error, skip rate.
- **A "what the machine could not know" account**: the judgment your project cannot make, the record it cannot see, the human call it hands back.

------------------------------------------------------------------------

## Step 5 — The repository and the PR (20 pts)

Ship it where a maintainer would review it:

- The repository meets the [entry conditions](#what-every-submission-must-include-the-repository-and-the-evidence): `nikbearbrown` can open it, and the evidence is in it.
- Work on a branch named `contrib/<first-name-last-initial>-<component>` and open a pull request: into your own repository's main branch, or, for a contribution to someone else's project, from your fork into theirs. If the upstream repository doesn't accept outside pull requests, open it against your fork with the full diff and a maintainer-ready description; the discipline, not the merge, is what's graded.
- **Run your project's own checks (tests, lint, verify; in the Reallocation Engine, `npm run verify` and `npm run doctor`) before you push.** A PR that fails its own checks or leaks private data **is not gradeable**.
- No PII, no private data, nothing generated committed as the source of truth.
- The PR description names: the gap it closes, the course chapters it draws on, the verified-vs-inferred boundary, and the one limitation it cannot verify.

Submit in Canvas: the repository URL, the PR link, the final commit hash, the portfolio link, and the video. As with every assignment, add `fall-2026/first-name-last-initial/final-project/README.md` to the course repository with the same links and hash.

------------------------------------------------------------------------

## Step 6 — The portfolio piece (28 pts)

The artifact you show an employer. A professional case study (2–4 pages or a clean single-page site), written for a technical hiring manager, not for the grader:

- **The problem**: the specific information gap, cost or risk your project attacks, for a specific person.
- **What you built**: the project in plain professional language, with the architecture in a diagram or a few sentences.
- **The measurable improvement**: the number that makes it real, such as coverage before/after, cases rescued, a PASS rate, error or calibration reduced, a bug the harness now catches. One honest metric beats three vague claims.
- **Verified vs. inferred**: the boundary, stated plainly, because *that* is the professional signal: you know what your system does and does not know.
- **The failure modes and the one limitation it cannot verify.** Naming what it can't do is the strongest thing on the page.
- **A demo**: a short screen capture, the linked PR, or a runnable snippet. Something a reader can open.

Portfolio-grade writing: calibrated verbs, no fabricated metrics, no `[ASK ME]` placeholders left in. This is the piece that outlives the course.

------------------------------------------------------------------------

## Step 7 — The explainer video (16 pts)

3–6 minutes. Its graded core is **at least one unscripted, uncut segment showing a live terminal run**: the real command, the real output appearing in real time, no cut inside the take. Arc:

- The domain and the problem (~45s).
- **The uncut live run**: your project executing, or its test and verify commands, on a **fictional scenario and public or synthetic data — never real PII on screen**. If it errors on camera, **leave it in and narrate the fix**; that is the most honest footage you can submit.
- **One thing you learned** from running or failing to run it, and **one honest limitation** it cannot verify.

You may build the video with the Brutalist explainer pipeline (the same one used for the 25-point progress report), but the uncut run must be real screen capture, not a slide of pasted output.

------------------------------------------------------------------------

## Grading (250 points: 200 for the project, 50 relative)

| Component | Pts | What earns full marks |
|----|----|----|
| Project works | 48 | Runs, does what it claims, clears its testable handoff conditions; connectors separate EMPTY from ERROR; harnesses fail on the target bug and pass when fixed. |
| Two-customer pair | 24 | AI instructions file with all nine sections + human card with ≥4 failure modes incl. drift and contract-violation; both updated together. |
| Verified-data attestation | 28 | Every emitted number traces to a record or is labeled a judgment; the verified/inferred boundary table is complete; the privacy + honesty ethics gate is shown passing. |
| The honest run | 28 | Real pasted output, a real plausibility audit, a real break attempt, the relevant metric readout, and a genuine "what the machine could not know" account. |
| Repository + PR | 20 | `nikbearbrown` can open the repository; the evidence is in it (real commit history, `FRICTIONAL.md`, `RUN_LOG.md`); correct branch and PR; the project's own checks clean; no PII; a maintainer-ready description naming the gap and the limitation. |
| Portfolio piece | 28 | Employer-ready: the problem, the build, **one honest measurable improvement**, the verified/inferred line, the failure modes, and an openable demo. |
| Explainer video | 16 | 3–6 min with a real uncut live-terminal-run segment; one lesson, one honest limitation; no real PII on screen. |
| Honesty overlay | 8 | Nothing self-certified; verbs calibrated throughout; a fabricated metric or a finding with no script behind it forfeits this and caps the run/attestation components. |
| **Project subtotal** | **200** | Doing the project: every requirement above, met. |
| Relative Quartile | 50 | Your work compared with everyone else's in the class (below). |
| **Total** | **250** | |

**Relative Quartile (50).** Assigned after every final project has been reviewed. It compares specificity, refinement, demonstrated understanding, inspectable execution evidence, validation and honest limits, and professional communication across the whole class. Meeting every requirement above earns the 200 project points; it does not guarantee any of these 50. Top 25%: 40–50 · Second 25%: 25–39 · Third 25%: 13–24 · Bottom 25%: 0–12. It is never ranked by commit counts, hours, presumed effort or tool spending, and placement alone does not imply misconduct.

**Validation and the ceiling:** a working app with no validation gets close to 200 at best. The points above it are for showing why the output can be believed.

**Entry conditions:** no repository access for `nikbearbrown`, or no process evidence (commit history and `FRICTIONAL.md`), means the project cannot be graded.

**The zero condition (non-negotiable, from the verified-data contract):** any number your project prints that did not come from a record and is not labeled as a judgment — an invented coverage rate, a fabricated status, a made-up calibration figure — is not a deduction. It is the exact failure this course exists to prevent, and it caps the affected components at zero. *"Prefer 'not implemented yet' over pretending the system can do more than it can verify."*

------------------------------------------------------------------------

## How this connects to the rest of the course

The two 100-point Computational-Skepticism assignments teach the instruments: auditing a system you didn't build, and breaking one you did. This final project is where those instruments earn money: a real project, attested to the verified-data contract, run honestly, and packaged as something a professional would ship and a hiring manager would open. The **25-point progress report** (the Brutalist explainer milestone) sits between kickoff and this final submission. It is your `/v0` gate, your phase-gate plan, and your first honest run, on the record, before the full build is due.
