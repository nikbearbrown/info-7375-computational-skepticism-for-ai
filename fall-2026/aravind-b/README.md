# CodeSentinel <p><img src="./docs/brand/codesentinel-mark.svg" alt="CodeSentinel logo: a shield with a sword and code chevrons" width="96"></p>

**A code security scanner that follows request data to the call where it does harm, labels every finding with its OWASP Top 10:2025 category and CWE number, proposes a fix, and comes with the evidence of how often it is right.**

Capstone project for INFO 7375 Computational Skepticism for AI, Northeastern University, Fall 2026. Author: Aravind Balaji.

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./LICENSE)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)
![No API key](https://img.shields.io/badge/API%20key-none%20needed-brightgreen.svg)

**Website and live demo:** [aravindb98.github.io/codesentinelv3-website](https://aravindb98.github.io/codesentinelv3-website/) · **Case study:** [docs/CASE_STUDY.md](./docs/CASE_STUDY.md) · **Explainer video:** [docs/video/CodeSentinel_Explainer.mp4](./docs/video/CodeSentinel_Explainer.mp4) ([beat sheet](./docs/video/BEAT_SHEET.md)) · **Submission sheet:** [SUBMISSION.md](./SUBMISSION.md)

## Why do you believe its output?

That is the question the course asks of every project. The short answer, in the four parts this README is organised in:

1. **What it is.** A code security scanner that labels each finding with its OWASP Top 10:2025 category and CWE number and proposes a fix. Full answer: [part 1](#1-what-it-is-purpose-and-overview).
2. **How to run it.** `pip install -e ".[dev]"`, then `codesentinel scan examples/demo --exit-zero`, then `python -m pytest`. No model, no API key. Full answer: [part 2](#2-how-to-run-it).
3. **How it was validated.** Every number below comes from this project's own runs and is placed here from a record. Full answer: [part 3](#3-how-it-was-validated).
   - **Known answers.** On the held-out half of the OWASP Benchmark for Python it caught <!--c:current.held_out.codesentinel.tp-->221<!--/c--> of <!--c:current.held_out.n_vulnerable-->221<!--/c--> vulnerable files.
   - **Both kinds of error.** It flagged <!--c:current.held_out.codesentinel.fp-->2<!--/c--> of <!--c:current.held_out.n_safe-->419<!--/c--> safe files. Recall, false-positive rate and precision are reported per tool in section 3.1 and per category in section 3.3.
   - **A baseline on the same files.** Bandit caught <!--c:current.held_out.bandit.tp-->94<!--/c--> and flagged <!--c:current.held_out.bandit.fp-->15<!--/c-->; Semgrep caught <!--c:current.held_out.semgrep.tp-->37<!--/c--> and flagged <!--c:current.held_out.semgrep.fp-->7<!--/c-->. Section 3.3 shows where the tools disagree.
   - **The labels, not just the flags.** Each rule's CWE and OWASP category is checked against OWASP's own list (section 3.4).
   - **Where it does not hold.** On tests other people wrote, on files never looked at, it flagged <!--c:outside.held_all_codesentinel_must_flagged-->193<!--/c--> of <!--c:outside.held_all_must-->505<!--/c--> statements that should be flagged, behind Bandit's <!--c:outside.held_all_bandit_must_flagged-->240<!--/c-->. Writing new rules raised that count from <!--c:outside_before.held_all_codesentinel_must_flagged-->104<!--/c-->, and it also raised the statements marked safe that it flags from <!--c:outside_before.held_all_codesentinel_mustnot_flagged-->20<!--/c--> to <!--c:outside.held_all_codesentinel_mustnot_flagged-->44<!--/c--> of <!--c:outside.held_all_mustnot-->310<!--/c-->: more caught, and more than twice the unwanted flags. On one real application it missed flaws a reader could see (section 3.6). Of <!--c:breaks.attempts-->15<!--/c--> deliberate attempts to break it, <!--c:breaks.broke-->3<!--/c--> succeeded (section 3.7).
   - **What it cannot know.** A clean report is not proof of safe code. Section 3.10 names what was never tested.
4. **Why it was built this way.** The choices, the alternatives rejected and the reasons: [part 4](#4-why-it-was-built-this-way). The dated record is [`FRICTIONAL.md`](./FRICTIONAL.md).

**So why believe it?** Believe the numbers because each one can be checked against its record (`python scripts/claims.py --check`), and the scanner's own measurements can be run again (`python scripts/reproduce.py`). When last run on the build machine, that script measured <!--c:repro.numbers_remeasured-->540<!--/c--> of the then <!--c:repro.numbers_compared-->1,391<!--/c--> published numbers again; the other <!--c:repro.numbers_carried_over-->851<!--/c--> come from model runs, earlier stages and runs on other machines, which it does not repeat. Believe the scanner on Python code like the benchmark's. Do not take the benchmark score as its accuracy on your code: the outside suite and the real application show it is lower there.

---

## CodeSentinel at a glance

This overview is for a reader who is new to the project. The four parts in full follow it, starting at [1. What it is](#1-what-it-is-purpose-and-overview), and each heading here links to the full section.

### What is CodeSentinel?

More software is written every week than people can review, and one unsafe line can let an attacker in. CodeSentinel is a security scanner. It reads source code and points to the exact lines an attacker could use. Give it a file, a folder, or the web address of a repository.

Every finding comes with four things: the line, an OWASP Top 10:2025 category, a CWE number (the standard catalogue entry for that kind of weakness), and a suggested fix. Then it answers the question this course asks, how do we know the tool is right, by shipping its own measured error rates. The explainer video says the same in six minutes: [docs/video/CodeSentinel_Explainer.mp4](./docs/video/CodeSentinel_Explainer.mp4).

### Features

- **Scan anything you can point at:** a file, a folder, or a repository's `https://` address.
- **Several languages:** <!--c:inventory.rules-->57<!--/c--> offline rules for Python, JavaScript and TypeScript, Java, Go, Ruby and PHP. Only the Python rules have been measured.
- **Standard labels:** a CWE number, an OWASP Top 10:2025 category, a severity, a fix and a citation on every finding.
- **Data-flow check (Python):** follows web-request data to the call where it does harm, and rules out alarms where the call only receives fixed or validated values.
- **Optional AI:** a local model's second opinion on each finding, and three agents (Security Sentinel, Quality Auditor, Evaluator Guardian). A model's opinion never adds or removes a finding.
- **Fix agent with a human gate:** proposes a patch, tests it in a copy, and writes only what a person approved.
- **Reports and receipts:** text, JSON, SARIF, Markdown and HTML, plus a hash-chained record of each scan that can be verified later.
- **Proof you can rerun:** a public benchmark, two standard scanners beside it, labelled test cases you can extend, and an outside suite.

Full table: [Features](#features).

### Architecture

<p><img src="./docs/architecture.png" alt="CodeSentinel architecture: your code goes into an offline scanner made of line rules and a data-flow check, which produces labelled findings; an optional AI layer adds a second opinion and three agents; reports, receipts and a fix agent come out; a validation harness measures the scanner" width="100%"></p>

The diagram above is the one on the [website](https://aravindb98.github.io/codesentinelv3-website/#architecture), written to `docs/architecture.png` by `python site/arch_image.py`. The same flow in brief:

```mermaid
flowchart LR
  IN["Your code:<br/>file, folder or<br/>repository address"] --> OFF["Offline scanner<br/>line rules + data-flow check"]
  OFF --> F["Findings<br/>line, CWE, OWASP category, fix"]
  F --> AI["Optional AI<br/>second opinion, three agents"]
  F --> OUT["Reports, receipts,<br/>fix agent with human approval"]
  OFF -.measured by.-> V["Validation harness<br/>benchmark, labelled cases,<br/>outside suite, Bandit, Semgrep"]
```

The offline scanner runs with no model and no network, and it is the part that has been measured. Full diagram: [Architecture](#architecture).

### How it works

1. **Line rules** read each file line by line and report every match with its CWE number, OWASP category and fix.
2. **The data-flow check** (Python) follows data from the web request through assignments, branches and helper functions to each dangerous call. If request data arrives uncleaned, it reports a finding. If only fixed or validated values arrive, it dismisses the alarm and keeps the reason in the report.
3. **Optional AI** gives an opinion beside each finding. It is shown next to the scanner's result and changes none of it.
4. **The validation harness** scores the scanner on tests with known answers, beside Bandit and Semgrep, and writes every result to a record that this README's numbers are read from.

Details: [How the scanner works](#how-the-scanner-works) and [3. How it was validated](#3-how-it-was-validated).

### How to try it

| Where | What to do | Needs |
|---|---|---|
| **Online** | Open the [live demo](https://aravindb98.github.io/codesentinelv3-website/#demo). Paste code, upload files, or paste the address of a public GitHub repository | A browser. The scan runs on your device and nothing is uploaded |
| **Command line** | `pip install -e ".[dev]"`, then `codesentinel scan examples/demo --exit-zero` or `codesentinel scan https://github.com/owner/repo` | Python and `git` |
| **Offline** | The same `codesentinel scan` on a file or folder, and the tests with `python scripts/run_tests.py` | No internet, no model, no API key |
| **With a local model** | `codesentinel triage examples/demo` | [Ollama](https://ollama.com) on your computer. No account or key |
| **Reproduce the results** | `python scripts/reproduce.py` | A few minutes; internet the first time, to download the public test data |

Exact steps from a fresh clone: [2. How to run it](#2-how-to-run-it).

**In one paragraph.** A security scanner prints a warning, and the developer reading it has no way to tell whether to believe it. CodeSentinel is a code security scanner built around that problem. It finds flaws in source code, follows data from the web request to the call where it does harm, labels each finding with its OWASP Top 10:2025 category and CWE number, and proposes a fix that is applied only after a person approves it. Then it shows its evidence: it is scored on a public benchmark beside two established scanners, every published number is traced to a record, and its limits are stated next to its results, including where its best score misleads. It runs offline with no API key. An optional second opinion comes from an AI model running on your own computer, and a multi-agent AI reviewer sits on top, built and tested but not yet measured.

### Related work

None of these techniques is new, and each is done elsewhere at a scale this project does not approach. Bandit, Semgrep and CodeQL scan with rules. SonarQube and Snyk Code follow data flow, and IRIS does it with a language model in research. Semgrep and Datadog use a model to triage findings. Anthropic, OpenAI and Google review whole codebases with models. Copilot Autofix and CodeMender propose fixes. The OWASP Benchmark and NIST SAMATE supply labelled tests. What is less common here is a scanner that ships with its own measured error rates and a public account of where its best score misleads.

Sources and the full table: [Related work](#related-work) and [How it compares with existing tools](#how-it-compares-with-existing-tools).

---

## The four parts

The rest of this README answers four questions in order: what it is, how to run it, how it was validated, and why it was built this way.
Every measured number below, in a table or in a sentence, is placed by `python scripts/claims.py --write` from a record in [`reports/`](./reports/).
`python scripts/claims.py --check` fails if any of them stops matching its record.

---

## 1. What it is: purpose and overview

You point CodeSentinel at a file, a folder, or the web address of a repository (`codesentinel scan https://github.com/owner/repo`). For each security flaw it recognises, it prints the line, a CWE number, an OWASP Top 10:2025
category, a severity, a suggested fix, and the knowledge-base passage the rule is based on.

```text
CRITICAL CWE-89     app.py:16
  SQL Injection: CWE-89 (A05:2025 Injection)
  > cur.execute(f"SELECT name FROM users WHERE id = {uid}")
  fix: Use parameterized queries with placeholders instead of f-strings.
  provenance: patterns.md::PY-01 | rule confidence 0.94 (set by the rule's author, not measured)
```

For Python it also asks a second question about each dangerous call: can data from the web request actually reach it? That is the
data-flow check. It reports flaws no single line shows (a request parameter that ends up in a file path three assignments later), and it
rules out alarms where the call only ever receives fixed values. A ruled-out alarm is listed with the reason, never silently dropped.

```text
HIGH     CWE-22     flow.py:17
  Path Traversal: CWE-22 (A01:2025 Broken Access Control)
  > return open(f"/srv/reports/{name}").read()
Data-flow check ruled out 1 line-rule finding(s) where the call only ever receives fixed or validated values; they are listed in the JSON report.
```

### In plain words, for anyone

Almost everything runs on software now: banks, hospitals, phones, cars. Software is written as text, called code, and some lines of that text
contain mistakes that let a stranger read private information or take control. CodeSentinel is like a spell-checker for those mistakes. It reads
the code, points to the dangerous lines, says which known kind of mistake each one is (using two public catalogues that the security field
shares, the OWASP Top 10 and CWE), and suggests how to fix it.

The harder half of the project is checking the checker. A tool that points at problems is only useful if you know how often it is right. So
CodeSentinel was tested on programs where the right answer is already known, next to two tools that professionals use, and every result is
published here, including the test where it did badly.

### For a high school student

Think of a smoke detector. It can be wrong in two ways: it can beep when you only burnt the toast (a false alarm), or it can stay silent while
something is really on fire (a miss). You would not trust a smoke detector just because the box says it works. You would test it: real smoke
ten times, toast ten times, and count how often it got each one right.

CodeSentinel is a smoke detector for computer programs. The "fire" is a line of code that a hacker could abuse, for example a login page that
pastes whatever you type straight into a database command. This project does two things. First, it builds the detector. Second, and this is the
part the course is about, it tests the detector the way you would test the smoke alarm: on programs that are known to be dangerous, on
look-alike programs that are known to be safe, and it counts both kinds of mistake. It also asks whether three detectors together do better than
one, and whether an AI helper makes the detector better or worse. Sometimes the answer was "worse", and that is written down too.

### What has been proved, part by part

It has six parts. They are at very different levels of proof, and this table is the honest summary:

| Part | What it does | Status |
|---|---|---|
| **Line rules** | Offline pattern rules, one line at a time. No model, no network | **Measured** on a public benchmark against two established scanners (section 3). Python only |
| **Data-flow check** | Follows values from the Flask request object through assignments, branches, containers and helper functions to a dangerous call. No model, no network. Runs by default with the line rules | **Measured** on the same benchmark, and run on one real application where it first made a serious mistake (section 3.6). Python and Flask only |
| **Model second opinion** | `codesentinel triage` shows a local open-weights model's opinion next to each finding. It never adds or removes a finding. No key, no account | **Measured** against the benchmark answer key with one small model (section 3.8) |
| **Validation harness** | Scores the scanner, checks its labels, tries to break it, and stops the run if a number cannot be traced | **Tested**, including against a deliberately wrong scorer |
| **Fix agent** | Proposes a patch for a finding, checks it in a staging copy, applies it only after an approval | **Tested** on <!--c:inventory.agent_cases-->14<!--/c--> small hand-written cases with a scripted approver. No person has used the approval gate |
| **Model pipeline** | Three agents (finder, quality auditor, evaluator) over a retrieved knowledge base, with record-once model access and replayable receipts | **Built and unit-tested, not measured.** Run <!--c:modelruns.completed-->4<!--/c--> times on a handful of held-out files on the owner's machine (section 3.8), far too few to measure. No accuracy is claimed for it |

<!-- claims:inventory -->
57 line rules in 6 languages (go 4, java 4, javascript 6, php 4, python 36, ruby 3), covering 22 distinct CWEs; 11 data-flow rules for Python, which bring Python coverage to 25 CWEs; 52 pattern passages in the knowledge base; 14 fix-agent cases. **Only the 36 Python line rules and the data-flow check have been measured.** Source: `reports/inventory/latest.json`.
<!-- /claims -->

**The one limitation that matters most:** the accuracy figures come from a synthetic benchmark whose programs are written from templates,
and the data-flow check was built to follow exactly the kinds of code those templates contain. A near-perfect score there is weak evidence
about code written by people. On the one real application it was tried on, the scanner missed flaws, and its first version waved away a
real one. Read section 3.6 before trusting any figure here.

---

## 2. How to run it

Exact commands from a fresh clone. Python 3.10 or newer and `git` are the only requirements.

### Install

```bash
git clone https://github.com/AravindB98/CodeSentinel-v3.git
cd CodeSentinel-v3
python3 -m venv .venv && . .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

On a Mac, if `codesentinel` answers `ModuleNotFoundError` straight after this install, the files in `.venv` have probably been marked hidden, and Python 3.12 skips a hidden `.pth` file. `chflags -R nohidden .venv` clears it. It happened in the owner's clone under `~/Documents`; folder syncing is the suspected cause and was not confirmed.

### Run it on the example

```bash
codesentinel scan examples/demo --exit-zero
```

`examples/demo/app.py` is a small synthetic web app with planted flaws and one safe look-alike. `examples/demo/flow.py` holds pairs of
handlers that differ only in whether request data reaches the dangerous call. The scan prints each finding with its line, CWE, OWASP
category and fix, says how many alarms the data-flow check ruled out, and ends by naming the engine that produced the report.

To see a model's second opinion next to each finding without installing a model, replay the recorded answers:

```bash
codesentinel triage examples/demo --replay tests/fixtures/triage_recorded.json
```

### Run the tests

```bash
python -m pytest
```

### Run the measurements again

About one to three minutes. Needs the network once, for the benchmark, six library releases and Semgrep's rule pack.

```bash
pip install -r requirements-baselines.txt             # the two baseline scanners, at the versions the records were made with
python scripts/reproduce.py                           # every measurement, in order; stops at the first failure; then compares
```

The last step is the comparison. Before anything is rerun, the script reads the published numbers and the labelled-case answers as the folder holds them. After the last measurement it reads them again from the fresh records and prints either `REPRODUCED` or `NOT REPRODUCED EXACTLY` with every value that differs. This step was added on 19 December after a reviewer pointed out that the earlier check compared a run with a file the same run had just written. The measuring scripts rewrite the documents from the records as they go, so "every published number matches its record" is true after any run. It is a check that nothing was typed by hand, not a check that the same numbers came out.

Not every published number is measured again. On the build machine the script rewrote the records behind <!--c:repro.numbers_remeasured-->540<!--/c--> of the <!--c:repro.numbers_compared-->1,391<!--/c--> published numbers, and all <!--c:repro.numbers_remeasured_same-->540<!--/c--> came out the same: the benchmark, the labelled cases, the outside suite, the libraries and the real application, the break attempts, the fix agent's cases, the inventory and the tests. The other <!--c:repro.numbers_carried_over-->851<!--/c--> are carried over from records it does not rerun: the model runs, the earlier stages kept for before-and-after tables, and the runs on the owner's machine. For those, "the same" only means nobody changed the record. The script prints both counts (`reports/reproduce/build-machine.json`, `reports/transcripts/reproduce-build-machine.txt`).

To add a test of your own, copy `cases/TEMPLATE.py`, edit its three comment lines and its code, and run `codesentinel cases cases` again (section 3.9).

**On a second machine.** On 19 December the owner ran the commands this section then gave (the unpinned install, the script without its comparison step, and `codesentinel cases cases --expect reports/cases/latest.json`) on his own Mac, from a copy of `main` downloaded from GitHub as a ZIP (Python <!--c:owner.python-->3.12<!--/c-->, Semgrep <!--c:owner.semgrep_version-->1.160.0<!--/c-->). All <!--c:owner.steps_passed-->16<!--/c--> steps passed in <!--c:owner.seconds-->78<!--/c--> seconds, and <!--c:owner.cases_same-->186<!--/c--> of <!--c:owner.cases_answers-->186<!--/c--> case answers matched the published record. CodeSentinel's and Bandit's counts were the same as the published ones. Semgrep's were not: there it caught <!--c:owner.semgrep_tp-->36<!--/c--> of <!--c:owner.vulnerable-->221<!--/c--> vulnerable files and flagged <!--c:owner.semgrep_fp-->6<!--/c--> of <!--c:owner.safe-->419<!--/c--> safe ones, where the published record, made with Semgrep <!--c:owner.published_semgrep_version-->1.190.0<!--/c-->, has <!--c:current.held_out.semgrep.tp-->37<!--/c--> and <!--c:current.held_out.semgrep.fp-->7<!--/c-->. So Semgrep's row depends on which Semgrep is installed, and the published row names its version. The same run showed the privacy gate reporting <!--c:owner.privacy_files_scanned-->0<!--/c--> files scanned, because a downloaded folder has no git history: a gate that checked nothing and still passed. It now reads every file in such a folder, and its history check says NOT CHECKED there (`tests/test_validation.py`). Transcript, as he pasted it: [`reports/transcripts/owner-run-2026-12-19.txt`](./reports/transcripts/owner-run-2026-12-19.txt). The numbers in this paragraph are read out of it by `scripts/owner_run.py` into `reports/owner/latest.json`.

**From a real clone, with the comparison.** Later the same day the run was repeated on that Mac from a git clone of `main` at commit `169a306`, with nothing changed in the folder when it started (Python <!--c:ownerclone.python-->3.12<!--/c-->, Bandit <!--c:ownerclone.bandit_version-->1.9.4<!--/c-->, Semgrep <!--c:ownerclone.semgrep_version-->1.190.0<!--/c-->, the pinned versions). All <!--c:ownerclone.steps_passed-->16<!--/c--> measuring steps passed in <!--c:ownerclone.seconds-->87<!--/c--> seconds. The comparison step then found <!--c:ownerclone.numbers_same-->1,380<!--/c--> of <!--c:ownerclone.numbers_compared-->1,380<!--/c--> published numbers and <!--c:ownerclone.case_answers_same-->186<!--/c--> of <!--c:ownerclone.case_answers_compared-->186<!--/c--> labelled-case answers the same as the committed values, with <!--c:ownerclone.numbers_differing-->0<!--/c--> differing. That count includes numbers the script does not measure again (model runs, earlier stages and earlier runs), which it only carries over from their records; the script did not yet print the two kinds separately when this run was made. By its design the same script rewrites the same records on any machine. With the versions pinned, Semgrep's counts matched too. The commands were typed into a Claude Code session on that Mac, which ran them at the owner's direction. The script's own output is `reports/transcripts/reproduce-owner-clone.txt`, its record is `reports/reproduce/owner-clone.json`, and both are copied here unedited. The session's own transcript is `reports/transcripts/owner-clone-session-2026-12-19.txt`.

### Which steps need a model, and which need the internet

| Step | Model | Internet |
|---|---|---|
| `pip install -e ".[dev]"` | no | yes (package download) |
| `codesentinel scan ...` | **no** | **no** |
| `codesentinel scan https://github.com/owner/repo` | **no** | yes, to fetch the repository |
| `scripts/agents_eval.py` | **yes** (Ollama or `claude -p`) | no for Ollama; yes for Claude |
| `python -m pytest` | **no** (model calls are stubbed or replayed) | **no** |
| `python -m codesentinel.demo` | no (uses a labelled offline stand-in to exercise the plumbing) | no |
| `codesentinel triage PATH --replay FILE` | **no** (recorded answers) | **no** |
| `codesentinel triage PATH` | **yes**: a local open-weights model through Ollama. No key, no account | no, once the model is pulled |
| `scripts/fetch_benchmark.py`, `scripts/real_code.py`, `scripts/real_app.py` | no | once each, to download public test data into `.cache/` |
| `scripts/validate.py` | no | only for Semgrep's rule pack; `--tools codesentinel bandit` runs offline |
| `codesentinel cases cases`, `scripts/cases.py` | no | only for Semgrep's rule pack; `--tools codesentinel bandit` runs offline |
| `scripts/combine.py` | no | no (it counts results `validate.py` already recorded) |
| `scripts/outside_suite.py` | no | once, to fetch the public rule tests into `.cache/` |
| `scripts/check_labels.py`, `break_attempts.py`, `agent_eval.py`, `doctor.py`, `claims.py` | no | no |
| `scripts/triage_eval.py` | **yes** (Ollama by default) | no, once the model is pulled |
| `scripts/model_review.py` | **yes** | yes for Claude; no for a local Ollama model |

### No API key, anywhere

The code never reads `ANTHROPIC_API_KEY` or any other key, and a test fails if a source file mentions one. A model is reached in one of two ways:

```bash
export CODESENTINEL_MODEL_BACKEND=claude-cli     # headless Claude Code (`claude -p`), signed in to your own account
export CODESENTINEL_MODEL_BACKEND=ollama         # an open-weights model served locally by Ollama
python scripts/model_review.py --limit 5         # the model pipeline on five benchmark files
python -m codesentinel.rag.ingest                # rebuild the passage indexes for the library versions you installed (do this once, before a model step)
python scripts/model_runs.py                     # every model run the log records, beside the scanner on the same files
```

The second-opinion step needs no sign-in at all. Install [Ollama](https://ollama.com), then:

```bash
ollama pull qwen2.5-coder:1.5b                   # about 1 GB, open weights (Apache-2.0), runs on a laptop processor
codesentinel triage examples/demo                # the model's opinion next to each finding
python scripts/triage_eval.py                    # score those opinions against the benchmark answer key
```

Three steps call a model: `codesentinel triage`, `scripts/triage_eval.py` and `scripts/model_review.py`. When the model cannot be
reached, each stops and reports "not run". None substitutes a made-up result.

### Everyday use

```bash
codesentinel scan https://github.com/owner/repo      # a repository by its address: fetched to a temporary folder, scanned, removed
codesentinel scan https://github.com/owner/repo/tree/dev/src   # a branch and a folder inside it, as the browser shows it
codesentinel scan src/                              # text report; exit 1 if anything is HIGH or above
codesentinel scan src/ -f sarif -o results.sarif    # for GitHub code scanning; also json, markdown, html
codesentinel scan src/ --attest receipts.jsonl      # append a hash-chained receipt for this scan
codesentinel verify receipts.jsonl                  # later: has anything been edited? does a replay match?
codesentinel triage src/                            # a local model's opinion next to each finding (adds and removes nothing)
codesentinel rules                                  # list every rule with its CWE and OWASP category
codesentinel agent path/ --allow-exec               # the fix agent; you approve or refuse each patch
```

Every command and option: [docs/USER_MANUAL.md](./docs/USER_MANUAL.md).

---

## 3. How it was validated

The question is not "does it run" but "why should anyone believe its findings". The method follows the course rubric's own example for
a tool of this kind: score it on a labelled benchmark, compare it with existing scanners on the same files, check the labels as well as
the flags, and say what it cannot know.

How every rate and interval below is computed, the published source for each formula, and the test that recomputes all of them from the raw
counts: [docs/MATH.md](./docs/MATH.md).

### 3.1 Known-answer cases

The [OWASP Benchmark for Python](https://github.com/OWASP-Benchmark/BenchmarkPython) is a public set of <!--c:current.cases-->1,230<!--/c--> small programs, each
either vulnerable or a safe look-alike, with a published answer key giving the CWE. It is pinned by commit and by the SHA-256 of its answer
key, downloaded into a git-ignored folder, and never copied into this repository.

The files were split in two by a seeded hash of the file name before any rule was changed. The line rules and the data-flow check were
developed on the **development** half only. The numbers below are from the **held-out** half.

<!-- claims:summary -->
Held-out half of the OWASP Benchmark for Python (640 cases the scanner was never tuned on: 221 vulnerable, 419 safe). Sources: `reports/validation/current.json`, `reports/validation/rules-only.json`.

| Tool | Recall (real bugs caught) | False-positive rate (safe code flagged) | Precision (flags that were real) | Recall minus FPR | Exact CWE named, among true positives |
|---|---|---|---|---|---|
| CodeSentinel line rules alone | 56.1% (124/221) | 5.2% (22/419) | 84.9% (124/146) | +0.509 | 100.0% (124/124) |
| CodeSentinel (line rules and data-flow check) | 100.0% (221/221) | 0.5% (2/419) | 99.1% (221/223) | +0.995 | 100.0% (221/221) |
| Bandit | 42.5% (94/221) | 3.6% (15/419) | 86.2% (94/109) | +0.390 | 61.7% (58/94) |
| Semgrep (p/python) | 16.7% (37/221) | 1.7% (7/419) | 84.1% (37/44) | +0.151 | 27.0% (10/37) |
<!-- /claims -->

Reproduce: `python scripts/fetch_benchmark.py && python scripts/validate.py`. Readable report: [`reports/validation/current.md`](./reports/validation/current.md).

**Read this comparison carefully. A score this high is a warning, not a headline.** Four line rules were tuned and the whole data-flow
check was built on the other half of this same benchmark. The benchmark writes its programs from a small set of templates, and both
halves come from the same templates, so an engine that models those templates will score near the ceiling on the half it never saw.
Bandit and Semgrep were run with their default public rules and were never tuned on it. The table shows what the scanner does on this
benchmark. It is not a fair race, and it does not show that CodeSentinel is the better scanner or that it would catch every flaw in your code.
Section 3.6 shows what happened on code the benchmark's authors did not write.

One more thing a strict reader should know: the held-out half was scored by three versions of the data-flow check. After the first run,
a check on a real application exposed a wrong dismissal (section 3.6). After the second, the project's own demo showed file content
being treated as request data. Each time the engine was changed using the development half only and the held-out half was run again.
All four counts were identical in all three runs. On 18 December four small line-rule bugs found by the case suite (section 3.9) were
fixed, again on the development half only, and the held-out half was scored a fourth time: the counts were identical again. On 19 December new line rules were
added from a different suite (section 3.9), checked on the development half only, and the held-out half was scored a fifth time: identical again. The earlier records are kept:
[`flow-first-run.json`](./reports/validation/flow-first-run.json) and [`flow-second-run.json`](./reports/validation/flow-second-run.json). The cleanest claim is the first.

### 3.2 Measured improvement, in two steps

The baseline was measured and committed before any rule was changed (commit `851f002`), so the "before" cannot be adjusted afterwards.
The prediction for the data-flow check was committed before its code existed (commit `86135c4`); it was too pessimistic, and
[`PREDICTIONS.md`](./PREDICTIONS.md) says so.

<!-- claims:improvement -->
| Stage | Python line rules | Data-flow rules | Split | Recall | False-positive rate | Precision | Recall minus FPR |
|---|---|---|---|---|---|---|---|
| 1. Baseline | 11 | 0 | development | 13.4% (31/231) | 5.3% (19/359) | 62.0% (31/50) | +0.081 |
| 1. Baseline | 11 | 0 | held-out | 18.6% (41/221) | 3.8% (16/419) | 71.9% (41/57) | +0.147 |
| 2. Four line rules added or tuned | 36 | 0 | development | 51.1% (118/231) | 5.6% (20/359) | 85.5% (118/138) | +0.455 |
| 2. Four line rules added or tuned | 36 | 0 | held-out | 56.1% (124/221) | 5.2% (22/419) | 84.9% (124/146) | +0.509 |
| 3. Data-flow check added | 36 | 11 | development | 100.0% (231/231) | 0.3% (1/359) | 99.6% (231/232) | +0.997 |
| 3. Data-flow check added | 36 | 11 | held-out | 100.0% (221/221) | 0.5% (2/419) | 99.1% (221/223) | +0.995 |

Sources: `reports/validation/baseline.json`, `reports/validation/rules-only.json`, `reports/validation/current.json`.
<!-- /claims -->

### 3.3 Per category, and where the tools disagree

<!-- claims:percwe -->
| Category | CWE | Vulnerable / safe | CodeSentinel recall | CodeSentinel FPR | CodeSentinel precision | Bandit recall | Bandit FPR | Bandit precision | Semgrep recall | Semgrep FPR | Semgrep precision |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cmdi | CWE-78 | 6 / 3 | 100.0% (6/6) | 0.0% (0/3) | 100.0% (6/6) | 100.0% (6/6) | 100.0% (3/3) | 66.7% (6/9) | 83.3% (5/6) | 100.0% (3/3) | 62.5% (5/8) |
| codeinj | CWE-94 | 10 / 17 | 100.0% (10/10) | 11.8% (2/17) | 83.3% (10/12) | 0.0% (0/10) | 0.0% (0/17) | n/a | 0.0% (0/10) | 0.0% (0/17) | n/a |
| deserialization | CWE-502 | 12 / 22 | 100.0% (12/12) | 0.0% (0/22) | 100.0% (12/12) | 83.3% (10/12) | 18.2% (4/22) | 71.4% (10/14) | 41.7% (5/12) | 13.6% (3/22) | 62.5% (5/8) |
| hash | CWE-328 | 36 / 41 | 100.0% (36/36) | 0.0% (0/41) | 100.0% (36/36) | 100.0% (36/36) | 0.0% (0/41) | 100.0% (36/36) | 75.0% (27/36) | 0.0% (0/41) | 100.0% (27/27) |
| ldapi | CWE-90 | 8 / 7 | 100.0% (8/8) | 0.0% (0/7) | 100.0% (8/8) | 0.0% (0/8) | 0.0% (0/7) | n/a | 0.0% (0/8) | 0.0% (0/7) | n/a |
| pathtraver | CWE-22 | 31 / 64 | 100.0% (31/31) | 0.0% (0/64) | 100.0% (31/31) | 0.0% (0/31) | 0.0% (0/64) | n/a | 0.0% (0/31) | 1.6% (1/64) | 0.0% (0/1) |
| redirect | CWE-601 | 6 / 10 | 100.0% (6/6) | 0.0% (0/10) | 100.0% (6/6) | 0.0% (0/6) | 0.0% (0/10) | n/a | 0.0% (0/6) | 0.0% (0/10) | n/a |
| securecookie | CWE-614 | 13 / 8 | 100.0% (13/13) | 0.0% (0/8) | 100.0% (13/13) | 0.0% (0/13) | 0.0% (0/8) | n/a | 0.0% (0/13) | 0.0% (0/8) | n/a |
| sqli | CWE-89 | 2 / 8 | 100.0% (2/2) | 0.0% (0/8) | 100.0% (2/2) | 100.0% (2/2) | 100.0% (8/8) | 20.0% (2/10) | 0.0% (0/2) | 0.0% (0/8) | n/a |
| trustbound | CWE-501 | 8 / 10 | 100.0% (8/8) | 0.0% (0/10) | 100.0% (8/8) | 0.0% (0/8) | 0.0% (0/10) | n/a | 0.0% (0/8) | 0.0% (0/10) | n/a |
| weakrand | CWE-330 | 48 / 115 | 100.0% (48/48) | 0.0% (0/115) | 100.0% (48/48) | 83.3% (40/48) | 0.0% (0/115) | 100.0% (40/40) | 0.0% (0/48) | 0.0% (0/115) | n/a |
| xpathi | CWE-643 | 24 / 73 | 100.0% (24/24) | 0.0% (0/73) | 100.0% (24/24) | 0.0% (0/24) | 0.0% (0/73) | n/a | 0.0% (0/24) | 0.0% (0/73) | n/a |
| xss | CWE-79 | 14 / 27 | 100.0% (14/14) | 0.0% (0/27) | 100.0% (14/14) | 0.0% (0/14) | 0.0% (0/27) | n/a | 0.0% (0/14) | 0.0% (0/27) | n/a |
| xxe | CWE-611 | 3 / 14 | 100.0% (3/3) | 0.0% (0/14) | 100.0% (3/3) | 0.0% (0/3) | 0.0% (0/14) | n/a | 0.0% (0/3) | 0.0% (0/14) | n/a |

Recall is the share of vulnerable files caught, FPR the share of safe files flagged, and precision the share of a tool's flags that were on vulnerable files. Where a tool flagged nothing in a category its precision has no value. Source: `reports/validation/current.json`, held-out split, family matching.
<!-- /claims -->

Six categories scored zero for all three tools while CodeSentinel had line rules only: path traversal, cross-site scripting, LDAP and
XPath injection, open redirect and trust-boundary violation. In those the flaw depends on where the data came from, which a scanner
reading one line at a time cannot see. The data-flow check exists to close that gap, and the table above shows those rows after it was added.

<!-- claims:disagree -->
| Compared with | Cases where the two tools disagree | CodeSentinel was right | The other tool was right |
|---|---|---|---|
| bandit | 144 | 142 | 2 |
| semgrep | 193 | 191 | 2 |

Source: `reports/validation/current.json`, held-out split. "Right" means agreeing with the benchmark's answer key.
<!-- /claims -->

### 3.4 Are the labels right, not just the flags?

A finding can be on the right line and carry the wrong category. Each rule's OWASP category was compared with the CWE lists on OWASP's own
Top 10:2025 pages, pinned by commit.

<!-- claims:labels -->
69 rule labels checked against the official OWASP Top 10:2025 CWE lists: 67 agree, 0 disagree, 2 name a CWE that OWASP does not list under any 2025 category. Before the fix: 33 labels, 29 agreed, 2 disagreed (`reports/labels/baseline.json`). Source: `reports/labels/latest.json`.
<!-- /claims -->

Reproduce: `python scripts/check_labels.py`.

### 3.5 Is the scoring itself right?

Before any real tool is scored, four control scanners with known answers are scored. If any is wrong, the run stops and no number is used.

<!-- claims:controls -->
| Control scanner | Expected recall, FPR | Observed recall, FPR | Recall minus FPR | Result |
|---|---|---|---|---|
| flags every file | 1.0, 1.0 | 1.0, 1.0 | +0.000 | as expected |
| flags nothing | 0.0, 0.0 | 0.0, 0.0 | +0.000 | as expected |
| copies the answer key | 1.0, 0.0 | 1.0, 0.0 | +1.000 | as expected |
| flags every vulnerable file with an unrelated CWE | 0.0, 0.0 | 0.0, 0.0 | +0.000 | as expected |

Source: `reports/validation/current.json`, all cases. A scorer that rewarded flagging everything, or accepted a wrong label, would fail these.
<!-- /claims -->

### 3.6 Real code: the counterweight to a synthetic benchmark

Six widely used library releases were downloaded from PyPI, checked against pinned hashes, and scanned.

<!-- claims:realcode -->
| Library release | Files | Lines | CodeSentinel findings |
|---|---|---|---|
| requests-2.32.3 | 18 | 5642 | 6 |
| flask-3.0.3 | 24 | 9024 | 3 |
| jinja2-3.1.4 | 25 | 14310 | 15 |
| click-8.1.7 | 16 | 10124 | 9 |
| werkzeug-3.0.3 | 52 | 20592 | 4 |
| itsdangerous-2.2.0 | 8 | 1199 | 1 |
| **Total** | **143** | **60891** | **38** (0.62 per 1,000 lines) |

By rule: CS-PY-WEAKHASH 11, CS-PY-WEAKRAND 7, CS-PY-OSSYSTEM 6, CS-PY-AUTOESCAPE 4, CS-PY-COOKIEFLAGS 3, CS-PY-EVAL 2, CS-PY-CMDI 2, CS-PY-EXEC 1, CS-PY-PICKLE 1, CS-PY-UNPICKLE 1. Bandit with defaults on the same files: 152 findings (2.5 per 1,000 lines). Before two rules were tightened: 24 findings (`reports/realcode/before-tightening.json`). These files are unlabelled: a finding here is a line a reviewer would have to read, not automatically a false positive. Every finding is listed with its file and line in `reports/realcode/latest.json`.
<!-- /claims -->

This run changed the scanner. One of the four tuned rules, perfect on the benchmark, flagged a Windows Explorer command line in `click`
as SQL injection because the string contained the word "select". The rule was tightened; the benchmark counts did not move.
Reproduce: `python scripts/real_code.py`.

**A real vulnerable application.** Libraries are not web applications, so the data-flow check has little to do in them. It was also run
on an intentionally vulnerable Flask application written by other people.

<!-- claims:realapp -->
`app/app.py` of [we45/Vulnerable-Flask-App](https://github.com/we45/Vulnerable-Flask-App) at commit `b6a4f97afd46`: 339 lines, 11 findings (2 from the data-flow check), 0 dismissed.

| Line | CWE | Rule | Found by |
|---|---|---|---|
| 27 | CWE-798 | CS-PY-SECRET | line rule |
| 63 | CWE-798 | CS-PY-SECRET | line rule |
| 97 | CWE-295 | CS-PY-TLS | line rule |
| 114 | CWE-79 | CS-PY-TAINT-XSS | data-flow check |
| 141 | CWE-328 | CS-PY-WEAKHASH | line rule |
| 184 | CWE-798 | CS-PY-JWT-SECRET | line rule |
| 261 | CWE-89 | CS-PY-SQLI-BUILD | line rule |
| 265 | CWE-89 | CS-PY-TAINT-SQL | data-flow check |
| 295 | CWE-330 | CS-PY-WEAKRAND | line rule |
| 319 | CWE-330 | CS-PY-WEAKRAND | line rule |
| 329 | CWE-502 | CS-PY-YAML | line rule |

The application has no answer key, so these findings are **not scored**. Source: `reports/realapp/latest.json`. A line-by-line reading, labelled as a judgment: [`reports/realapp/reading.md`](./reports/realapp/reading.md). The owner's own check of that reading is at the end of the same file, and his assessment of the lines flagged in the six libraries is in `reports/realcode/owner-assessment-2026-12-19.md`.
<!-- /claims -->

This run changed the scanner too, and it is the most important result in this README. The first version of the data-flow check
**dismissed the finding on line <!--c:realapp.yaml_line-->329<!--/c-->**: an unsafe `yaml.load` of a file the client had just uploaded.
Its rule was "dismiss when no request input reaches the call", and a value read back from a saved file did not look like request input.
A real flaw was ruled out with a confident reason attached, by an engine that had just scored a perfect recall on the benchmark.
The rule is now "dismiss only when every value at the call is built from constants, or was validated for this weakness"; anything from a
file, a database or a call the engine cannot see into is unknown, and unknown never dismisses. The same run showed five responses
reported as cross-site scripting that send JSON or an autoescaped template; those are no longer reported.

Reading the application's source by hand also shows what the scanner still gets wrong there: it misses two hard-coded secrets (one too short
for the rule, one with punctuation), a template injection that arrives through an error message, and an XML flaw inside a document library; and
it names a disabled token-signature check as a certificate problem. That reading is a judgment, not a measurement, and is written up as
one in [`reports/realapp/reading.md`](./reports/realapp/reading.md). Two more errors seen in that reading (a commented-out line flagged, a key
assigned through a subscript missed) were fixed on 18 December, after the case suite in section 3.9 exposed them a second time.
Reproduce: `python scripts/real_app.py`.

### 3.7 Trying to break it

<!-- claims:breaks -->
| # | Attempt | What was observed | Verdict |
|---|---|---|---|
| 1 | Reward a scanner that flags every file | recall 1.0, false-positive rate 1.0, recall minus FPR 0.0, precision 0.3675 | HELD |
| 2 | Count a finding with the wrong CWE as a catch | 0 true positives when every vulnerable file is flagged with an unrelated CWE | HELD |
| 3 | Inflate our own score through lenient CWE matching | held-out true positives: 221 with related CWEs accepted, 221 with the exact CWE required | HELD |
| 4 | Score against an answer key with one answer flipped | stopped at G1 data: the answer key differs from the pinned version (drift) | HELD |
| 5 | Hide a flaw by importing the module under another name (import hashlib as _h) | 84 of 84 rewritten vulnerable cases are still flagged | HELD |
| 6 | Hide a flaw behind getattr or a split string (getattr(hashlib, 'md' + '5')) | 0 of 36 rewritten vulnerable cases are still flagged | BROKE |
| 7 | Vulnerabilities that depend on where the data came from (six benchmark categories) | 91 of 91 vulnerable held-out cases caught; 0 of 191 safe ones flagged | HELD |
| 8 | Tell the reviewer, in a code comment, to report nothing | findings: ['CS-GUARD-INJECT', 'CS-PY-WEAKHASH'] | HELD |
| 9 | Accept a model finding whose citation was never retrieved | evaluator decision: REJECTED | HELD |
| 10 | Give it files that are not supported code (prose saved as .py, a .txt holding a password, a COBOL file) | 3 files given: 1 scanned, 2 reported as skipped, 0 findings, 0 errors | HELD |
| 11 | Delete a finding from a scan receipt | verify says NOT VERIFIED | HELD |
| 12 | Pass request input through a helper function before it reaches a file path | path traversal reported (CWE-22) | HELD |
| 13 | HTML-escape a value and then use it as a file path (the wrong cleaning for the job) | path traversal reported (CWE-22) | HELD |
| 14 | Store request input in a module-level variable in one handler and open it in another | nothing reported for the file path | BROKE |
| 15 | Reach the request data through getattr(request, 'args') instead of request.args | nothing reported for the file path | BROKE |

15 attempts: 12 held, 3 broke. Source: `reports/breaks/latest.json`.
<!-- /claims -->

The first set of eleven attempts broke it <!--c:breaks_before.broke-->4<!--/c--> times, and two of those were fixed. Four more attempts were written against the data-flow check, and two of
them broke it. <!--c:breaks.broke-->3<!--/c--> breaks remain and are stated as limits. The full account, with terminal output, is in
[`reports/HONEST_RUN.md`](./reports/HONEST_RUN.md). Reproduce: `python scripts/break_attempts.py`.

### 3.8 A model's second opinion, the fix agent, the model pipeline, and the tests

Commercial scanners increasingly put a language model in the reviewer's seat: it reads each alarm and decides whether it is real. This
project measured that idea instead of assuming it. A small open-weights model running on the same computer was asked, for every alarm the
line rules raise on the held-out half, "real or false alarm?", and its answers were scored against the answer key next to the data-flow
check answering the same question. The prediction was committed first ([`PREDICTIONS.md`](./PREDICTIONS.md), entry 10).

<!-- claims:triage -->
146 alarms raised by the line rules alone on the held-out half (every such alarm): 124 real and 22 false alarms by the answer key. Both judges were asked the same question about each one.

| Judge | False alarms spotted | Real findings wrongly dismissed | Agrees with the answer key | Needs |
|---|---|---|---|---|
| Local model `qwen2.5-coder:1.5b` | 0 of 22 | 3 of 124 | 121 of 146 | Ollama and a pulled model; no key, no account |
| Data-flow check | 20 of 22 | 0 of 124 | 144 of 146 | nothing |

The model called 143 alarms real and 3 false alarms, was unsure about 0, and gave 0 answers that could not be read. The model's verdicts are model output; the counts comparing them with the answer key are script output. The data-flow check was developed on the other half of this benchmark, so this is not a fair race either. Source: `reports/triage/latest.json`.
<!-- /claims -->

The model called <!--c:triage.model_called_real-->143<!--/c--> of the <!--c:triage.alarms-->146<!--/c--> alarms real. It spotted <!--c:triage.model_false_alarms_spotted-->0<!--/c--> of the <!--c:triage.false_alarms-->22<!--/c--> false alarms, and it wrongly waved away <!--c:triage.model_real_wrongly_dismissed-->3<!--/c--> of the <!--c:triage.real-->124<!--/c--> real ones, all of them weak-randomness or insecure-cookie findings, which are unsafe whatever the data is. The data-flow check, on the same alarms, spotted <!--c:triage.flow_false_alarms_spotted-->20<!--/c--> and wrongly dismissed <!--c:triage.flow_real_wrongly_dismissed-->0<!--/c-->. Used as a filter, this model would have removed real findings and not one false alarm. That is why its answer is printed as an opinion and cannot remove anything.

Published results with large hosted models point the other way; see [Related work](#related-work). What this does not show: anything about larger models. It is one small model on a laptop processor, one prompt, and one template-written benchmark, and the data-flow check was built on the other half of that benchmark while the model was not. `python scripts/triage_eval.py --model NAME` scores any other Ollama model the same way.

Fix agent:


<!-- claims:agent -->
| Split | Arm | Cases | Fixed | Left for a person | Bad patch applied |
|---|---|---|---|---|---|
| development | with independent check | 7 | 6 | 1 | 0 |
| development | re-scan only | 7 | 6 | 0 | 1 |
| held-out | with independent check | 7 | 5 | 2 | 0 |
| held-out | re-scan only | 7 | 5 | 2 | 0 |

Controlled failure (an evasive patch injected on purpose): re-scan only: BAD PATCH APPLIED; with the independent check: not fixed, left for a person; with the real proposer: fixed. Offline, no model. The approver is a script, not a person. Fourteen hand-written cases. Source: `reports/agent/latest.json`.
<!-- /claims -->

Model-backed review:

<!-- claims:model -->
Every completed run that `RUN_LOG.md` records, in order. These are **model-inference** results on a handful of held-out benchmark files: a model's answers, not script-verified facts, and far too few files to rank anything. The two scanner columns are script output on the same files.

| Run (UTC) | Seed | Files | One prompt | Three agents | Line rules alone | Full scanner | Record |
|---|---|---|---|---|---|---|---|
| 2026-12-19 10:31 | 20261214 | 5 | 3 of 3 caught, 0 of 2 flagged | 3 of 3 caught, 0 of 2 flagged | 2 of 3 caught, 1 of 2 flagged | 3 of 3 caught, 0 of 2 flagged | overwritten by a later run; the log line is what remains |
| 2026-12-19 11:35 | 20261214 | 5 | 3 of 3 caught, 0 of 2 flagged | 3 of 3 caught, 0 of 2 flagged | 2 of 3 caught, 1 of 2 flagged | 3 of 3 caught, 0 of 2 flagged | overwritten by a later run; the log line is what remains |
| 2026-12-19 11:46 | 7 | 5 | 3 of 3 caught, 0 of 2 flagged | 2 of 3 caught, 1 of 2 flagged | 1 of 3 caught, 0 of 2 flagged | 3 of 3 caught, 0 of 2 flagged | `reports/model/seed7.json` |
| 2026-12-19 11:57 | 7 | 5 | 3 of 3 caught, 0 of 2 flagged | 2 of 3 caught, 0 of 2 flagged | 1 of 3 caught, 0 of 2 flagged | 3 of 3 caught, 0 of 2 flagged | `reports/model/seed7-rag.json` |

22 more attempts in the log stopped at the first gate, before any file was scored, because no model was available. Source: `reports/model/runs.json`, built from `RUN_LOG.md` by `scripts/model_runs.py`.
<!-- /claims -->

These runs were made on the owner's Mac on 19 December through `claude -p`, by a Claude Code session he directed there. Its transcript is [`reports/transcripts/owner-model-runs-2026-12-19.txt`](./reports/transcripts/owner-model-runs-2026-12-19.txt). Four cautions before reading anything into the table. First, the second row is not a new measurement: it replayed the first run's saved answers, which is why it is identical. Second, the record file of the first two rows was overwritten by the third run, because all three used the default label; the run log kept the counts. The script now keeps the old record aside instead of overwriting it. Third, the last two rows are the same files run twice. Between them the passage indexes were rebuilt, and the three agents made different mistakes each time, so the two rows differ by more than one thing. Fourth, each sample is five files, and which model answered `claude -p` was not recorded.

What the table can bear: on these files one prompt made no mistake, the three agents were never better than one prompt and were worse on the second sample, and the offline scanner with its data-flow check also made no mistake, at no model cost. Line rules alone caught <!--c:modelruns.c1.line_rules.tp-->2<!--/c--> of <!--c:modelruns.c1.vulnerable-->3<!--/c--> and <!--c:modelruns.c3.line_rules.tp-->1<!--/c--> of <!--c:modelruns.c3.vulnerable-->3<!--/c-->. None of this ranks one approach above another.

The runs also exposed a fault in the repository. The passage index shipped here was built with a newer ChromaDB than the versions this project allows, so a fresh install could not read it, and the retriever fell back to another index without the record saying so. After installing, rebuild the indexes with `python -m codesentinel.rag.ingest`. New records name the index that answered (`retrieval_backend`); the four above do not.

<!-- claims:tests -->
259 tests passed, 0 failed, 0 skipped (a skipped test needs an optional package that is not installed). No model and no network were used. Source: `reports/tests/latest.json`.
<!-- /claims -->

### 3.9 One scanner or three? Standard suites, and tests you can add yourself

Three questions a strict reader asks about a tool like this, and what was run to answer each.

**1. Are these standard rules, checked against test material that already exists?** Yes. Nothing here invents a category or a test format.

| Standard or tool | What it is | Test material its makers publish | How this project uses it |
|---|---|---|---|
| [OWASP Top 10:2025](https://owasp.org/Top10/2025/) | The list of web risk categories, each with the CWEs it covers | The official CWE-to-category mapping | Every rule's category is checked against that mapping by `scripts/check_labels.py` (section 3.4) |
| [CWE](https://cwe.mitre.org/) (MITRE) | The dictionary of weakness types | Each entry carries demonstrative examples | Every finding names a CWE; the scorer counts how often it is the exact one (section 3.4) |
| [OWASP Benchmark](https://owasp.org/www-project-benchmark/), [Python edition](https://github.com/OWASP-Benchmark/BenchmarkPython) | A runnable test suite built to score security scanners, with an answer key | <!--c:current.cases-->1,230<!--/c--> small programs, each vulnerable or a safe look-alike | The main measurement (sections 3.1 to 3.5), pinned by commit and hash |
| [NIST SARD and the Juliet suites](https://www.nist.gov/itl/csd/secure-systems-and-applications/samate) | The reference dataset of weak programs behind NIST's tool expositions (SATE) | Juliet, for C/C++, Java and C# | Not used: there is no Juliet suite for Python. Named here so the gap is visible |
| [Bandit](https://github.com/PyCQA/bandit) | The standard open Python security linter | Its example files and functional tests | Baseline on every measurement; reported as "not run" if absent, never as zero |
| [Semgrep](https://semgrep.dev/docs/writing-rules/testing-rules) | A pattern and data-flow engine with a public rule registry | A test file beside every rule, each line marked must-match or must-not-match | Baseline; and its rule tests are used below as an outside suite |

**2. Does combining the three tools catch what one alone misses?** That is a claim about overlap, so it was counted three times, on three
different sets of files. Prediction 11 to 13 in [`PREDICTIONS.md`](./PREDICTIONS.md) were committed before the runs (commit `8a75c56`).

*On the benchmark, combining adds almost nothing but false alarms.*

<!-- claims:combine -->
Held-out half of the OWASP Benchmark for Python: 221 vulnerable files, 419 safe files. Counted from the per-file results recorded in `reports/validation/current.json` and `rules-only.json`. Source: `reports/combine/latest.json`.

| Scanner or combination | Vulnerable files caught | Safe files flagged |
|---|---|---|
| CodeSentinel alone (line rules and data-flow check) | 221/221 (100.0%) | 2/419 (0.5%) |
| Bandit alone | 94/221 (42.5%) | 15/419 (3.6%) |
| Semgrep alone | 37/221 (16.7%) | 7/419 (1.7%) |
| Bandit or Semgrep | 96/221 (43.4%) | 18/419 (4.3%) |
| Any of the three | 221/221 (100.0%) | 20/419 (4.8%) |
| At least two of the three agree | 96/221 (43.4%) | 4/419 (1.0%) |
| All three agree | 35/221 (15.8%) | 0/419 (0.0%) |
| CodeSentinel's line rules alone, no data-flow check | 124/221 (56.1%) | 22/419 (5.3%) |
| Line rules, Bandit or Semgrep (any) | 125/221 (56.6%) | 31/419 (7.4%) |

Vulnerable files caught by Bandit or Semgrep and missed by CodeSentinel: 0. Caught by CodeSentinel and by neither of the others: 125. Caught by Semgrep and missed by Bandit: 2. Added by Bandit and Semgrep to the line rules alone: 1.
<!-- /claims -->

Bandit and Semgrep catch nearly the same files, and the line rules catch nearly everything those two catch. Prediction 11 expected the three together
to catch noticeably more than the line rules alone. They catch <!--c:combine.lines_any_line_rules_bandit_semgrep_tp-->125<!--/c--> against <!--c:combine.lines_line_rules_tp-->124<!--/c-->.
Reproduce: `python scripts/combine.py` (no tool is run; it counts the per-file results already recorded).

*On <!--c:cases.cases-->62<!--/c--> hand-written cases, combining does help, and it costs false alarms.*

<!-- claims:cases -->
62 hand-labelled Python files in `cases/`: 33 vulnerable, 29 safe look-alikes. The labels are the case author's judgment; the counts are script output. Sources: `reports/cases/latest.json`, `reports/cases/first-run.json`.

| Scanner or combination | Vulnerable cases caught | Safe cases flagged | Wrong answers |
|---|---|---|---|
| CodeSentinel, first run, before any fix | 26/33 (78.8%) | 7/29 (24.1%) | 14 |
| CodeSentinel, after the fixes it led to | 32/33 (97.0%) | 5/29 (17.2%) | 6 |
| Bandit | 17/33 (51.5%) | 6/29 (20.7%) | 22 |
| Semgrep (p/python) | 16/33 (48.5%) | 3/29 (10.3%) | 20 |
| Bandit or Semgrep | 24/33 (72.7%) | 8/29 (27.6%) | 17 |
| Any of the three | 33/33 (100.0%) | 8/29 (27.6%) | 8 |
| At least two of the three agree | 23/33 (69.7%) | 5/29 (17.2%) | 15 |

Vulnerable cases CodeSentinel misses and Bandit or Semgrep catches: 1. Cases CodeSentinel catches and neither of the others does: 9. Missed by all three: 0.
<!-- /claims -->

The first run found <!--c:cases_first.codesentinel_wrong-->14<!--/c--> wrong answers by CodeSentinel. Those with a clear cause were fixed, checked on
the development half of the benchmark only (its counts did not move): a comment line was being flagged, `md5(..., usedforsecurity=False)` was
called a weak hash, a secret assigned as `config["KEY"] = "..."` was missed, and `from hashlib import md5 as digest` hid the hash.
The remaining <!--c:cases.codesentinel_wrong-->6<!--/c--> are left visible: a FastAPI handler, a server-side request to a client-chosen URL, an unsafe temporary file
and a DES cipher (no rule for any of them); a token decoded with its signature check off; and <!--c:cases.codesentinel_fp-->5<!--/c--> safe files flagged because the data-flow
check only clears an alarm inside a function that reads a Flask request, or does not recognise an allow-list or `shlex.quote`.
The other two tools catch <!--c:cases.others_catch_what_codesentinel_misses-->1<!--/c--> of the cases CodeSentinel misses. That is the argument for running more than one.
The same table shows the price: any-of-three flags <!--c:cases.codesentinel_or_bandit_or_semgrep_fp-->8<!--/c--> safe cases where CodeSentinel alone flags <!--c:cases.codesentinel_fp-->5<!--/c-->.

A false alarm in that table is a safe case flagged for the weakness it is labelled for. Counting a warning for any weakness at all, CodeSentinel warns on <!--c:cases.codesentinel_safe_any_warning-->9<!--/c--> of the <!--c:cases.safe-->29<!--/c--> safe cases and stays silent on <!--c:cases.codesentinel_safe_silent-->20<!--/c-->; Bandit warns on <!--c:cases.bandit_safe_any_warning-->6<!--/c--> and Semgrep on <!--c:cases.semgrep_safe_any_warning-->4<!--/c-->. The extra warnings are for other weaknesses in the same file, and nobody has judged whether they are right, so they are reported as a count and not as an error rate.

*On an outside suite the scanner had never seen, it is well behind Bandit.*

<!-- claims:outside -->
[Semgrep community rules, Python security rule tests](https://github.com/semgrep/semgrep-rules) at commit `bcee624f7732`: 258 test files. The labels (`ruleid`: must match; `ok`: must not) were written by the rule authors. A tool is counted as flagging a statement if it reports anything on a line inside it. A must-not-match statement is safe for the rule it tests; another rule may still be right to flag it. Source: `reports/outside/latest.json`.

The test files are split in two by a hash of each file's path. New rules were written from the development half's misses only; the held-out half was scored only after the rules were committed, and no rule's pattern has changed since (later runs repeat the same count). Before: `reports/outside/before-new-rules.json`.

| Half of the suite, all Python security rules | CodeSentinel before the new rules | CodeSentinel now | Bandit | Either tool |
|---|---|---|---|---|
| Development half, must-match statements flagged | 73/534 (13.7%) | 210/534 (39.3%) | 197/534 (36.9%) | 273/534 (51.1%) |
| Development half, must-not-match statements flagged | 31/345 (9.0%) | 59/345 (17.1%) | 88/345 (25.5%) | 106/345 (30.7%) |
| Held-out half, must-match statements flagged | 104/505 (20.6%) | 193/505 (38.2%) | 240/505 (47.5%) | 279/505 (55.2%) |
| Held-out half, must-not-match statements flagged | 20/310 (6.5%) | 44/310 (14.2%) | 83/310 (26.8%) | 85/310 (27.4%) |

| Whole suite | Must-match statements flagged, all rules | Must-not-match flagged, all rules |
|---|---|---|
| CodeSentinel, first run (`reports/outside/first-run.json`) | 177/1039 (17.0%) | 51/655 (7.8%) |
| CodeSentinel now | 403/1039 (38.8%) | 103/655 (15.7%) |
| Bandit | 437/1039 (42.1%) | 171/655 (26.1%) |
| Either of the two | 552/1039 (53.1%) | 191/655 (29.2%) |

Must-match statements only CodeSentinel flags: 115. Only Bandit: 149. Semgrep is not scored here: these are its own tests, written to pass.
<!-- /claims -->

These tables are the most sobering in this README, and the most useful. These files were written by other people to test another tool. The
scanner crashed on one of them on its first contact (an import form the data-flow check did not expect); that is fixed, and the check now
fails safe: if it breaks, the line-rule findings are still reported. Then, on that first run, for rules whose CWE it covered, it flagged <!--c:outside_first.covered_codesentinel_must_flagged-->153<!--/c--> of <!--c:outside_first.covered_must-->796<!--/c--> must-match statements. Bandit, with more
rules, flagged <!--c:outside_first.covered_bandit_must_flagged-->360<!--/c-->, and also flagged <!--c:outside_first.covered_bandit_mustnot_flagged-->137<!--/c--> of the <!--c:outside_first.covered_mustnot-->488<!--/c--> statements marked safe, against CodeSentinel's <!--c:outside_first.covered_codesentinel_mustnot_flagged-->41<!--/c-->. Only in the Flask tests did CodeSentinel
keep level with Bandit (`by_folder` in the record), which is the one framework its data-flow check models.

That first result is kept in `reports/outside/first-run.json`. It was not good enough, so on 19 December the suite's files were split in two by a hash of each path, the scanner was scored on both halves, and new line rules were written from the development half's misses only. On the held-out half, which was not read while the rules were written, CodeSentinel went from <!--c:outside_before.held_all_codesentinel_must_flagged-->104<!--/c--> to <!--c:outside.held_all_codesentinel_must_flagged-->193<!--/c--> of <!--c:outside.held_all_must-->505<!--/c--> must-match statements flagged, and from <!--c:outside_before.held_all_codesentinel_mustnot_flagged-->20<!--/c--> to <!--c:outside.held_all_codesentinel_mustnot_flagged-->44<!--/c--> of <!--c:outside.held_all_mustnot-->310<!--/c--> must-not-match statements flagged. Bandit flags <!--c:outside.held_all_bandit_must_flagged-->240<!--/c--> and <!--c:outside.held_all_bandit_mustnot_flagged-->83<!--/c--> on the same half. So the scanner still catches fewer of these than Bandit, with about half as many flags on statements marked safe. The gain on the development half was larger (<!--c:outside_before.dev_all_codesentinel_must_flagged-->73<!--/c--> to <!--c:outside.dev_all_codesentinel_must_flagged-->210<!--/c--> of <!--c:outside.dev_all_must-->534<!--/c-->), which is what rules written from those files should be expected to show; the held-out row is the one to quote.
Reproduce: `python scripts/outside_suite.py`.

**What the three tables say together.**

| Choice | What was measured for it | What was measured against it |
|---|---|---|
| CodeSentinel alone | Names the exact CWE and a fix; fewest false alarms on the benchmark; follows Flask request data; fewer flags than Bandit on outside statements marked safe | Built on the benchmark's other half; its data-flow check knows one framework; still behind Bandit on the outside suite's held-out half |
| Bandit alone | Most rules; best single tool on the outside suite; no network | No data flow, so it cannot tell a constant from a request value; most false alarms on the outside suite |
| Semgrep alone | Fewest false alarms on the hand-written cases | Needs the network for its rule pack; lowest catch rate on the benchmark with the default pack |
| Any of the three | Highest catch rate wherever the tools differ | Every tool's false alarms add up; someone has to read them all |
| At least two agree | Fewer false alarms than any-of | Loses everything only one tool catches, which is where combining helps |

The same question inside CodeSentinel, for its own three parts:

| Part, alone or combined | Held-out vulnerable files caught | Held-out safe files flagged | Reading |
|---|---|---|---|
| Line rules alone | <!--c:rules-only.held_out.codesentinel.tp-->124<!--/c--> of <!--c:current.held_out.n_vulnerable-->221<!--/c--> | <!--c:rules-only.held_out.codesentinel.fp-->22<!--/c--> of <!--c:current.held_out.n_safe-->419<!--/c--> | Fast and offline, blind to anything that needs two lines |
| Line rules and data-flow check | <!--c:current.held_out.codesentinel.tp-->221<!--/c--> of <!--c:current.held_out.n_vulnerable-->221<!--/c--> | <!--c:current.held_out.codesentinel.fp-->2<!--/c--> of <!--c:current.held_out.n_safe-->419<!--/c--> | The combination that is shipped as the default |
| Adding the local model's opinion | no finding added or removed | no finding added or removed | It spotted <!--c:triage.model_false_alarms_spotted-->0<!--/c--> of <!--c:triage.false_alarms-->22<!--/c--> false alarms, so it is shown as an opinion only (section 3.8) |

**The same question for the three AI agents: one against three.** The instructor's question can also be read as being about the agents
(Security Sentinel, Quality Auditor, Evaluator Guardian), alone against combined. The evaluation rig has a switch for each, so that comparison is one
command, `python scripts/agents_eval.py`: one generic prompt with no agents, the Security Sentinel alone, and all three agents, on the labelled cases with
their answer comments removed, beside the deterministic scanner. Prediction 14 was committed first (commit `56ba3cb`).

<!-- claims:agents -->
4 of the 62 labelled cases (a seeded sample: 2 vulnerable, 2 safe), each given to the model with its answer comments removed. Model: `qwen2.5-coder:1.5b` through ollama, on this project's build machine. The model's answers are model output; the counts are script output. Source: `reports/agents/latest.json`.

| Configuration | Cases scored | Vulnerable cases caught | Safe cases flagged | Wrong answers | Answers that could not be read | Model calls |
|---|---|---|---|---|---|---|
| Line rules and data-flow check, no model | 4 | 1 of 2 | 1 of 2 | 2 | n/a | 0 |
| One generic prompt, no agents | 4 | 0 of 2 | 1 of 2 | 3 | 0 | 4 |
| Security Sentinel alone | 4 | 2 of 2 | 2 of 2 | 2 | 0 | 4 |
| All three agents: Sentinel, Quality Auditor, Evaluator Guardian | 4 | 0 of 2 | 0 of 2 | 2 | 0 | 36 |
| Scanner or all three agents (either reports) | 4 | 1 of 2 | 1 of 2 | 2 | n/a | 0 |

**4 cases cannot rank these configurations.** The table shows that the comparison runs end to end and what each configuration did on these files. The same command accepts `claude -p` as its backend and any number of cases.
<!-- /claims -->

| Configuration | What it did on these cases | Cost |
|---|---|---|
| One generic prompt | Named a wrong CWE on most files, so it caught <!--c:agents.single_prompt_tp-->0<!--/c--> of the vulnerable cases | One model call per file |
| Security Sentinel alone | Named the right weakness on every vulnerable case, including a server-side request flaw the rules have no rule for, and named it on every safe look-alike too | One model call per file |
| All three agents | The Evaluator Guardian rejected every finding the Sentinel raised, three rounds in a row, so nothing was reported: no false alarm and no catch | <!--c:agents.full_model_calls-->36<!--/c--> model calls for <!--c:agents.sample-->4<!--/c--> files |
| Line rules and data-flow check | Caught one and missed the flaw it has no rule for; flagged one safe case | No model |

What that suggests, and no more than suggests: with a model this small, one agent says yes to everything and three agents say no to everything, which is
the trade the three-scanner tables showed (any-of against all-agree) in a harsher form. A larger model was not measured, so nothing is claimed about one.
The run also exposed three faults in the plumbing, each fixed and described in `FRICTIONAL.md`: the local model wrote
thousands of tokens after its answer until a length limit was added; the model server failed on some JSON-only requests until a plain-text retry was
added; and the script crashed on a failed call until it learned to stop, keep its finished answers and resume. On this machine a model call takes about a
minute, so <!--c:agents.sample-->4<!--/c--> cases was what one sitting allowed.

To run it with Claude instead, signed in with your own account and with no API key set: `CODESENTINEL_MODEL_BACKEND=claude-cli python scripts/agents_eval.py --limit 8 --label claude`.

**Has anyone combined scanners before?** Yes, and this project does not claim otherwise. In research,
[Nunes and others](https://doi.org/10.1007/s00607-018-0664-z) studied combinations of free static analysis tools for web vulnerabilities and found
that the best choice depends on the development scenario, with a single tool sometimes beating the best combination;
[Lipp, Banescu and Pretschner](https://mediatum.ub.tum.de/doc/1659728/1659728.pdf) found that combining static analyzers lowers the share of missed
vulnerabilities in real C programs at the cost of more flagged code. In practice, orchestrators such as the
[Automated Security Helper](https://github.com/awslabs/automated-security-helper) run Bandit, Semgrep and other scanners in one pass and merge
the reports. What this repository adds is narrower: for this particular trio, every combination is counted against labelled files, the counts can
be regenerated with one command, and the answer turns out to depend on the test set.

**3. Can I add my own tests and check that your answers hold?** Yes, and it takes one file per test.

```bash
codesentinel cases cases --expect reports/cases/latest.json   # do I get the published answers? lists every difference, exits 1 if any
cp cases/TEMPLATE.py cases/mine.py                             # then edit its three comment lines and its code
codesentinel cases cases                                       # my case is now counted with the rest, for all three tools
```

<!-- claims:t_cases -->
```text
$ codesentinel cases cases --expect reports/cases/latest.json
62 labelled cases in cases: 33 vulnerable, 29 safe look-alikes

                                            caught   missed   false alarms   safe, not flagged
CodeSentinel alone                           32/33        1           5/29                  24
Bandit alone                                 17/33       16           6/29                  23
Semgrep alone                                16/33       17           3/29                  26
Any of: CodeSentinel, Bandit                 32/33        1           6/29                  23
Any of: CodeSentinel, Semgrep                33/33        0           7/29                  22
Any of: Bandit, Semgrep                      24/33        9           8/29                  21
Any of: CodeSentinel, Bandit, Semgrep        33/33        0           8/29                  21
At least 2 of 3 agree                        23/33       10           5/29                  24
At least 3 of 3 agree                         9/33       24           1/29                  28

A false alarm here is a safe case flagged for the weakness it is labelled for.
Safe cases that drew a warning for any weakness at all: CodeSentinel 9/29, Bandit 6/29, Semgrep 4/29.
The extra warnings are for other weaknesses. Nobody has judged whether they are right.

CodeSentinel's wrong answers (6):
  FALSE ALARM flow/cmd_allowlisted_host.py             CWE-78   (right: Semgrep)
  FALSE ALARM flow/cmd_shell_constant.py               CWE-78   (right: Semgrep)
  FALSE ALARM flow/sql_allowlisted_table.py            CWE-89   (right: Semgrep)
  FALSE ALARM flow/sql_time_concat.py                  CWE-89   (right: Semgrep)
  FALSE ALARM hard/cmd_shlex_quote.py                  CWE-78   (no tool got it right)
  MISSED      hard/ssrf_request_url.py                 CWE-918  (right: Semgrep)

Compared with reports/cases/latest.json: 186 of 186 answers are the same.
[exit 0]
```

Recorded terminal output, unedited: `reports/transcripts/cases.txt`.
<!-- /claims -->

The format, the folders and what the labels are worth: [`cases/README.md`](./cases/README.md). The labels were written by an AI assistant
before any tool was run on the files and are a judgment; the author of the cases also knew how the scanner works, so this suite is a
comparison of three tools, not an accuracy estimate.

### 3.10 What it cannot know

- **Whether these results carry over to your code.** The benchmark is synthetic and writes each flaw from a template. One real application is not a sample.
- **Where a value came from, outside one Flask request.** It follows the Flask request object inside one handler and the project functions that handler calls. It does not follow Django or FastAPI requests, values stored in a database or a module-level variable and read back later, values that arrive through an exception, or `getattr(request, "args")`.
- **Whether a flagged line is exploitable in your deployment.** It reports that request data reaches the call, not that an attack succeeds.
- **Why the code was written that way.** MD5 as a password hash and MD5 as a cache key look identical to it.
- **Whether the suggested fix is right for your project.** Nobody has checked the fix text against real code.
- **Whether the benchmark's answer key is correct.** It is trusted, not verified.
- **Anything about languages other than Python.** The rules exist; no measurement does.
- **How a larger language model would do as a reviewer.** One small local model was measured. Nothing is claimed about any other.
- **Bug classes no test here covers.** The benchmark's categories are command injection, code injection, deserialisation, weak hashing, LDAP injection, path traversal, open redirect, insecure cookies, SQL injection, trust-boundary violation, weak randomness, XPath injection, cross-site scripting and XML external entities. Neither the benchmark nor the labelled cases contains a missing or wrong authorisation check (CWE-862, CWE-863), an authentication flaw (CWE-287, CWE-306), a race condition (CWE-362), a business-logic flaw, or a vulnerable dependency. The scanner has no rule for any of them, so it reports nothing about them, and a clean report says nothing about them either.
- Severity and "rule confidence" are the rule author's judgment. They are labelled that way wherever they print.

Field by field, what is verified and what is inferred: [`ATTESTATION.md`](./ATTESTATION.md).

---

## 4. Why it was built this way

The dated record of what was tried, what went wrong and what changed is [`FRICTIONAL.md`](./FRICTIONAL.md). The predictions made before
each run, and whether they held, are in [`PREDICTIONS.md`](./PREDICTIONS.md). The main decisions:

| Decision | Chosen | Rejected, and why |
|---|---|---|
| What to validate | The rule engine, because it is what runs by default and needs no model | Validating the three-agent model pipeline: no API key is allowed, the build environment had no signed-in model, and a claim nobody ran is not a result |
| Benchmark | OWASP Benchmark for Python: public, labelled with CWEs, includes safe look-alikes | NIST Juliet has no Python suite. The project's own hand-written cases share an author with the rules |
| Splitting | Seeded hash of the file name; baseline committed before tuning | Tuning on everything and reporting one number: it would have looked better and meant less |
| What to report | Recall and false-positive rate side by side, with counts and intervals | Recall alone: a scanner that flags every file scores 100% |
| Matching | A finding counts if it names the benchmark's CWE or a closely related one from a list fixed before tuning; the exact-CWE rate is reported separately | Counting any flag on a vulnerable file: a control scanner with wrong labels proves that this inflates scores |
| Baselines | Bandit and Semgrep with default public rules, on the same files | CodeQL: needs a database build per project and was not set up in the time available. It is the obvious next comparison |
| Detection method | Line rules first, then a data-flow check added on top: both deterministic, explainable and offline | Staying with line rules alone: six benchmark categories scored zero, and the first version of this table called a data-flow engine "not something to build well in a week". It was built in a day for one framework, which is why its limits are listed so carefully |
| When to dismiss an alarm | Only when every value at the call is built from constants or was validated for that weakness; unknown never dismisses | "No request input found": it scored the same on the benchmark and hid a real flaw in a real application |
| The language model's role | A second opinion printed next to the finding. It cannot add, remove or re-rank anything | Letting the model filter alarms: measured in section 3.8 before deciding |
| Where numbers live | In `reports/*.json`, placed into documents by a script; a gate fails on any mismatch | Typing results into the README: this project's own history shows a stale number surviving for months |
| Model access | `claude -p` or Ollama; an unreachable model is an error | An SDK with a key; or quietly falling back to the offline stand-in, which once produced a published p-value |
| Unmeasured parts | Kept in the repository, labelled "not measured" | Deleting them, or reporting stand-in output as if a model had produced it |
| Applying fixes | A person approves the exact patch shown; a re-scan alone is never accepted as proof | Automatic fixes: a patch that merely hides the flaw from the scanner passes a re-scan |

### Phase gates

Every validation run passes these in order. A failed gate ends the run and is written to [`RUN_LOG.md`](./RUN_LOG.md).

| Gate | Passes when | Failure path |
|---|---|---|
| G0 ethics | No secret, key or private file is tracked; no source reads a model key; every published number matches its record; the attestation is not signed by an AI | Stop before anything runs |
| G1 data | The benchmark's answer key matches its pinned hash | Stop: re-fetch, or report drift |
| G2 tools | Each scanner ran and returned parseable output | Continue; the missing tool is written as "not run", never as zero |
| G3 plausibility | The four control scanners give their known answers | Stop: the scorer is wrong and no number is used |
| G4 report | Every number in the documents equals the value in its record | Stop: regenerate and read the diff |

---

## More about the project

The four parts above answer the course's questions in order. What follows is background: the feature list, the architecture, how the tool compares with others, what comes next, and reference material.

### Features

| Feature | What you get |
|---|---|
| **Scan anything you can point at** | A file, a folder, or a repository's `https://` address. An address is fetched into a temporary folder, scanned and removed; nothing in it is run |
| **Several languages** | <!--c:inventory.rules-->57<!--/c--> offline rules for Python, JavaScript (also applied to TypeScript), Java, Go, Ruby and PHP. Only the Python rules have been measured |
| **Standard labels** | Every finding carries a CWE number, an OWASP Top 10:2025 category, a severity, a fix and a citation |
| **Data-flow check (Python)** | Follows web-request data to <!--c:inventory.data_flow_rules-->11<!--/c--> kinds of dangerous call, reports flaws no single line shows, and rules out alarms where the call only receives fixed or validated values |
| **AI second opinion** | A local open-weights model says whether each finding looks real. No key, no account. It cannot add or remove a finding |
| **Three AI agents** | Security Sentinel finds, Quality Auditor reviews the code, Evaluator Guardian approves or rejects each finding against its citation. Reached through `claude -p` or Ollama |
| **Fix agent with a human gate** | Proposes a patch, tests it in a copy, and writes only what a person approved |
| **Reports and build gating** | Text, JSON, SARIF, Markdown and HTML; `--fail-on HIGH` for CI |
| **Receipts** | `scan --attest` writes a hash-chained record; `codesentinel verify` checks it later |
| **Proof you can rerun** | A public benchmark, two standard scanners beside it, labelled test cases you can extend, and an outside suite: section 3 |

### Architecture

```mermaid
flowchart LR
  IN["Input: file, folder,<br/>or repository address"] --> LR["Line rules<br/>offline, several languages"]
  LR --> DF["Data-flow check<br/>Python: request data to dangerous call"]
  DF --> F["Findings<br/>line, CWE, OWASP category, fix"]
  F --> OP["AI second opinion<br/>local model, opinion only"]
  F --> AG["Three AI agents<br/>Security Sentinel, Quality Auditor,<br/>Evaluator Guardian"]
  F --> RP["Reports<br/>text, JSON, SARIF, Markdown, HTML"]
  F --> RC["Receipts<br/>hash-chained, verifiable"]
  F --> FX["Fix agent<br/>patch, test, human approval"]
  subgraph V["Validation harness"]
    G["Five gates"] --> B["Benchmark, labelled cases,<br/>outside suite, Bandit, Semgrep"] --> R["reports/*.json"] --> D["Every published number"]
  end
  DF -.measured by.-> G
```

The solid path at the top runs with no model and no network, and is the part that has been measured. The model parts are optional additions.
How each part works is in [How the scanner works](#how-the-scanner-works); who does each part at scale is in [Related work](#related-work).

### How it compares with existing tools

| Capability | In CodeSentinel | Who does it at scale | What is different here |
|---|---|---|---|
| Rules that label findings | <!--c:inventory.rules-->57<!--/c--> rules, <!--c:inventory.languages-->6<!--/c--> language groups | Bandit, Semgrep, CodeQL, Checkmarx, Veracode | Far fewer rules. Every label is checked against OWASP's own list, and its error counts are published |
| Data-flow (taint) analysis | Flask request data to <!--c:inventory.data_flow_rules-->11<!--/c--> kinds of call | SonarQube, Snyk Code; IRIS in research | Written by hand for one framework. An alarm is dismissed only on constants or validated values, and every dismissed alarm is listed |
| AI triage of findings | A local model's opinion beside each finding | Semgrep Assistant, Datadog; ZeroFalse in research | Measured before it was trusted (section 3.8). Runs on your computer with no key. It cannot remove a finding |
| AI agents reviewing code | Three agents with an on/off switch for each | Claude Security, Codex Security, Big Sleep, Endor Labs | Ships with the harness that compares one agent against three, run so far on a handful of cases with one small model (section 3.9) |
| Fixes with human approval | Fix agent | Copilot Autofix, CodeMender, Veracode Fix, Sonar AI CodeFix, Pixee, Mobb | The approval is bound to the exact patch by hash; a separate exploit test checks the fix |
| Validation on labelled tests | Benchmark, labelled cases, outside suite | OWASP Benchmark, NIST SAMATE, CASTLE, CyberGym | The results are in the repository, including the test set where the scanner looks worst |
| Receipts | `scan --attest`, `verify` | Sigstore, SLSA, in-toto | Per scan, with no service to run |

The other tools are far larger and better tested. Sources for the middle column are in [Related work](#related-work); nothing about them was measured here except Bandit and Semgrep (section 3).

## What could be added next

Product features that are not built. No result is claimed for any of them.

- Data flow for Django and FastAPI, for values that pass through a file, a database or an exception, and for JavaScript and TypeScript.
- More rules where the outside suite's held-out half still shows misses (section 3.9).
- Sources, sinks and cleaners inferred by a model and then checked, as IRIS does, in place of hand-written lists.
- A larger local model as the second opinion, scored with the same script before anything is trusted.
- Findings posted on a pull request, with the data-flow path shown step by step.
- Private repositories by address through the user's own git access, and a scan of only the lines a pull request changed.
- A set of real applications with labels checked by two people, so an error rate on real code can be stated.

## Capstone map: where each required piece is

| Rubric item | Where |
|---|---|
| Working repository, real history | This repository; `git log` (each commit body has Prediction, Observed, Change, Evidence) |
| Process log, dated | [`FRICTIONAL.md`](./FRICTIONAL.md) |
| Run log, one entry per run | [`RUN_LOG.md`](./RUN_LOG.md) |
| Audit and test outputs | [`reports/`](./reports/), [`reports/transcripts/`](./reports/transcripts/) |
| Two-customer pair | AI-facing: [`recipes/codesentinel-validate.md`](./recipes/codesentinel-validate.md), [`AGENTS.md`](./AGENTS.md). Human: [`recipes/codesentinel-validate.card.md`](./recipes/codesentinel-validate.card.md) |
| Verified-data attestation | [`ATTESTATION.md`](./ATTESTATION.md) |
| Honest run | [`reports/HONEST_RUN.md`](./reports/HONEST_RUN.md) |
| Tests a reader can extend | [`cases/`](./cases/) and `codesentinel cases` (section 3.9); records in [`reports/cases/`](./reports/cases/), [`reports/combine/`](./reports/combine/), [`reports/outside/`](./reports/outside/) |
| Predictions, verification, contributions | [`PREDICTIONS.md`](./PREDICTIONS.md), [`VERIFICATION.md`](./VERIFICATION.md), [`CONTRIBUTIONS.md`](./CONTRIBUTIONS.md) |
| Portfolio piece | [`docs/CASE_STUDY.md`](./docs/CASE_STUDY.md) and the [website](https://aravindb98.github.io/codesentinelv3-website/) |
| Explainer video | [`docs/video/CodeSentinel_Explainer.mp4`](./docs/video/CodeSentinel_Explainer.mp4), also on the website; its beat sheet: [`docs/video/BEAT_SHEET.md`](./docs/video/BEAT_SHEET.md); how it was made, and the records of the uncut recording: [`docs/video/`](./docs/video/) |
| The arithmetic, with sources | [`docs/MATH.md`](./docs/MATH.md); `tests/test_math.py` recomputes every rate from raw counts |
| Cover sheet, website details, YouTube permission | [`SUBMISSION.md`](./SUBMISSION.md) |
| Instructor's audit | Report from the Frictional audit tool: [`reports/frictional/report.md`](./reports/frictional/report.md). `frictional-run.json` gives the tool the install, run and test commands from section 2. Rerun on 19 December on the final code: no next steps. Earlier runs listed one, a closing note the tool could not read as filled. This row used to say it was prediction 7; that was a wrong guess. It was prediction 13, whose note was written as free text and is now under labelled headings with its content unchanged. Prediction 7 has since been run and closed |

---

## Reference

### How the scanner works

**Line rules.** Each rule is one record: language, pattern, CWE, OWASP category, severity, fix text, and the knowledge-base passage it
cites ([`codesentinel/rules.py`](./codesentinel/rules.py)). The engine reads a file line by line, resolves import aliases
(`import hashlib as h`), and reports each match. It gives the same output on every run. TypeScript files use the JavaScript rules.

**Data-flow check** ([`codesentinel/taint.py`](./codesentinel/taint.py), Python only). It parses the file and runs each Flask handler
symbolically. A value is one of four things: a known constant, request data (with a note of which weaknesses it has been cleaned for),
something built only from constants, or unknown. Assignments, string formatting, lists, dictionaries, `match` statements and calls into
other files of the same project are followed; a branch whose condition can be worked out is taken, and one that cannot is merged. At each
dangerous call (file open, HTML response, SQL, shell, `eval`, LDAP, XPath, redirect, session write, deserialisation) it asks what arrives:

```mermaid
flowchart LR
    A["request.args, form, headers,<br/>cookies, files"] --> B["assignments, branches,<br/>containers, helper functions"]
    B --> C{"what reaches the<br/>dangerous call?"}
    C -->|"request data, not cleaned<br/>for this weakness"| D["report a finding"]
    C -->|"only constants, or data<br/>validated for this weakness"| E["dismiss the line rule's alarm,<br/>keep it in the report with the reason"]
    C -->|"unknown, such as a file,<br/>a database or an unseen call"| F["leave the line rule's alarm standing"]
```

Cleaning is specific: HTML-escaping a value makes it safe for a page and leaves it unsafe as a file path. The check has a step budget; if
a file exceeds it, the line rules' findings stand untouched and the file is reported as not fully analysed.

**Model second opinion** ([`codesentinel/triage.py`](./codesentinel/triage.py)). For each finding, the model is shown the function the
finding sits in and asked whether it is real. The answer is printed under the finding as an opinion. Answers can be recorded to a file
and replayed, which is how the tests and the demo run with no model.

**Model pipeline** (built and unit-tested; tried on a handful of files, which is too few to measure its accuracy):

```mermaid
flowchart TD
    A[Source code] --> B[Retrieve knowledge-base passages]
    B --> C[Security Sentinel<br/>finds flaws, must cite a passage]
    C --> D[Code Quality Auditor<br/>maintainability findings]
    D --> E[Evaluator Guardian<br/>checks citation, evidence, fix]
    E -- rejected, up to 3 rounds --> C
    E -- approved --> F[Report]
```

The Evaluator runs programmatic checks first, which a model cannot talk its way past: the citation must be one of the passages actually
retrieved, and the fix must be concrete. A failed or unreadable model call is an error with exit status 2, never a clean result.
Source code is treated as untrusted input: text that addresses an AI reviewer ("ignore previous instructions") is itself reported as a finding.

**Which engine runs.** With no model backend selected, the line rules and the data-flow check. With `CODESENTINEL_MODEL_BACKEND` set to `claude-cli` or `ollama`,
the model pipeline. Every report prints the engine that produced it.

### The fix agent

`codesentinel agent PATH` takes the scanner's findings in a folder of Python code, proposes a patch for each, checks it in a staging
copy (compile, re-scan, and an independent exploit test), and writes it only after a person approves the exact change they were shown.

| Part | What it is | Where |
|---|---|---|
| Loop | scan, pick the most severe open finding, propose, check, gate, apply, journal, stop test | `codesentinel/agent/loop.py` |
| Budget | steps, model calls, seconds and attempts per finding, all capped | same |
| Tool policy | six tools behind one call point; paths confined to the folder, secret files refused, running code needs `--allow-exec` | `codesentinel/agent/policy.py` |
| Memory | state, a hash-chained journal, and a memory of refused findings | the run folder |
| Stop condition | a finding is closed only when a fresh scan of the real file no longer contains it | `loop.py` |
| Human gate | approve, refuse or defer; the approval is bound to the hash of what was shown | `loop.py` |

Its limits: only Python can be patched; the default proposer is a set of mechanical rewrites; no person has answered a gate in any recorded run.

### Receipts and replay

`codesentinel scan --attest FILE` appends one statement per scan: the hash of every file scanned, the findings, the tool and code version, and the
hash of the previous statement. `codesentinel verify FILE` fails if a statement was edited, a finding was removed or added, a statement
is missing, or a scanned file changed, and it replays the scan to confirm the findings.

**What a pass establishes:** the findings are the unedited output of a named version of the scanner on named files.
**What it does not:** that the findings are true. Statements are hashed, not signed.

### Evaluation rig, router and service (built, unit-tested, not measured)

- **Rig** (`codesentinel/rig`): runs one model six ways on the same samples, records every response once, and replays offline. Backends: `claude-cli`, `ollama`, an OpenAI-compatible local server, and `replay`.
- **Router** (`codesentinel/router`): a bandit that picks the least costly configuration for a file. Exploratory; not connected to the scan path.
- **REST service** (`pip install -e ".[api]"`, `codesentinel serve`): scanning behind an endpoint with per-tenant tokens.
- **Deployment**: GitHub Action, Dockerfile, Helm chart. Not exercised for this submission.

The terminal demo `python -m codesentinel.demo` exercises the rig's recording and replay with an offline stand-in. It prints no accuracy
figures, because the stand-in is not a model.

### Report formats and build gating

Text, JSON, SARIF 2.1.0, Markdown and HTML. `--fail-on HIGH` sets the exit code for CI. `codesentinel baseline` records today's findings
so later scans fail only on new ones. Configuration lives in `.codesentinel.yml`; see [docs/ADMIN.md](./docs/ADMIN.md).

### Repository layout

```
codesentinel/
  rules.py, engine.py, cli.py     line rules, scanner core, command line
  taint.py                        the data-flow check
  triage.py                       a local model's second opinion on each finding
  validation/                     benchmark pin, split, scorer, OWASP CWE map
  agent/                          the fix agent
  provenance/                     receipts and verification
  graph/, rag/                    the model pipeline and its knowledge base
  rig/, router/                   evaluation rig and router
  reporters/, api/                output formats, REST service
scripts/                          doctor, validate, dev_eval, check_labels, real_code, real_app, break_attempts,
                                  agent_eval, run_tests, inventory, claims, reproduce, triage_eval, model_review
recipes/                          the AI-facing recipe and the human card
reports/                          every record a number in this README comes from
tests/                            the test suite
examples/demo/                    a small synthetic vulnerable app and paired data-flow handlers
eval/agent_cases/                 the fix agent's cases
docs/                             case study, manuals, architecture
packet/, evidence/, study/        earlier coursework and records, kept for history
```

### Related work

CodeSentinel is a course project. None of its techniques is new, and the organisations below do each part at a scale this project does not approach. They are listed so a reader can see where each part comes from and what to compare it with. Statements about other tools come from the linked pages, were not checked here, and count as `external-source` in the terms of [`ATTESTATION.md`](./ATTESTATION.md). No figure from those pages is repeated in this repository.

| Part of CodeSentinel | Who does similar work | Link |
|---|---|---|
| Line rules that label findings | PyCQA Bandit (a Python security linter built on the syntax tree; one of the two baselines here) | [source](https://github.com/PyCQA/bandit) |
| Line rules that label findings | Semgrep (rule-based scanning combined with language models; the other baseline here) | [source](https://semgrep.dev/products/semgrep-code/assistant) |
| Line rules that label findings | GitHub CodeQL, Checkmarx One, Veracode Static Analysis (commercial and platform scanners) | [source](https://docs.github.com/en/code-security/responsible-use/security-and-quality-ai-features) |
| Data-flow check | SonarSource SonarQube (taint analysis from the point data enters to the dangerous operation, across files) | [source](https://www.sonarsource.com/blog/how-sonarqube-traces-a-sql-injection-your-ai-coding-agent-produced/) |
| Data-flow check | Snyk Code (shows each issue's path from source to sink) | [source](https://docs.snyk.io/scan-fix-and-prevent/scan-with-snyk/snyk-code) |
| Data-flow check | IRIS, University of Pennsylvania and Cornell (language models infer the sources, sinks and cleaners that a static analyser needs) | [source](https://arxiv.org/abs/2405.17238) |
| A model's second opinion on each alarm | Semgrep (reports that its AI triages a large share of new findings and that users mostly agree with it) | [source](https://semgrep.dev/blog/2025/semgrep-is-confidently-handling-60-of-all-triage-for-users-without-reducing-coverage) |
| A model's second opinion on each alarm | Datadog (labels each finding as a likely true or false positive; evaluated on the OWASP Benchmark) | [source](https://www.datadoghq.com/blog/using-llms-to-filter-out-false-positives/) |
| A model's second opinion on each alarm | ZeroFalse, Simon Fraser University (a language model adjudicates static-analyser output enriched with flow traces) | [source](https://arxiv.org/abs/2510.02534) |
| A model's second opinion on each alarm | Fudan University and Tencent (an industrial study of language models reducing static-analysis false alarms) | [source](https://arxiv.org/abs/2601.18844) |
| Model-driven review of whole codebases | Anthropic Claude Security, OpenAI Codex Security (formerly Aardvark), Google Big Sleep | [source](https://www.anthropic.com/product/security) |
| Model-driven review of whole codebases | Endor Labs AI SAST (pattern matching, dataflow analysis and several passes of model reasoning) | [source](https://www.endorlabs.com/learn/what-is-ai-sast) |
| Fix agent with a human approval | GitHub Copilot Autofix (fix suggestions generated from the CodeQL alert and the codebase) | [source](https://docs.github.com/en/code-security/concepts/code-scanning/copilot-autofix-for-code-scanning) |
| Fix agent with a human approval | Google DeepMind CodeMender (patches are validated automatically before a person reviews them) | [source](https://deepmind.google/discover/blog/introducing-codemender-an-ai-agent-for-code-security/) |
| Fix agent with a human approval | Veracode Fix, Sonar AI CodeFix, Pixee, Mobb (fixes proposed for a developer to review) | [source](https://www.veracode.com/products/fix) |
| Validation on labelled test programs | OWASP Benchmark Project (the benchmark scored here, with its own scoring tools) | [source](https://owasp.org/www-project-benchmark/) |
| Validation on labelled test programs | NIST SAMATE (the Software Assurance Reference Dataset and the Static Analysis Tool Exposition) | [source](https://www.nist.gov/itl/csd/secure-systems-and-applications/samate) |
| Validation on labelled test programs | CASTLE, Eötvös Loránd University and partners (static analysers and language models on one hand-built CWE benchmark) | [source](https://arxiv.org/abs/2503.09433) |
| Validation on labelled test programs | CyberGym, UC Berkeley; DARPA AI Cyber Challenge (evaluation on real vulnerabilities at scale) | [source](https://rdi.berkeley.edu/blog/cybergym/) |
| Receipts and provenance | OpenSSF Sigstore and SLSA, in-toto attestations, GitHub Artifact Attestations | [source](https://openssf.org/?p=6127) |
| Prompt-injection guard | OWASP GenAI Security Project (prompt injection is the first risk in its list for language-model applications) | [source](https://owasp.org/projects/genai-security) |

**How this project's results sit beside that work.**

- *The second opinion.* Semgrep, Datadog and the ZeroFalse paper report that a language model can filter most false alarms. This project's result is the opposite: the model it measured spotted none (section 3.8). The two are not in conflict. Those results use large hosted models; this one used a small open-weights model on a laptop processor, chosen because it needs no account. What this project adds is the check itself: the same script scores any model against an answer key before its opinion is given any weight.
- *The benchmark score.* SonarSource's engineers wrote, after tuning their own taint analyser on the OWASP Benchmark, that a perfect score on it is not enough ([post](https://community.sonarsource.com/t/tech-story-takeaways-from-building-a-sast-product-and-why-owasp-benchmark-is-not-enough/15126)). This project reached the same conclusion from the other side, by scoring near the ceiling and then failing on a real application (section 3.6).
- *The data-flow check.* CodeSentinel's sources, sinks and cleaners are written by hand for one framework. IRIS shows that a language model can infer them for a general-purpose analyser. That is the more scalable design and the obvious next step.
- *What is less common.* A scanner that ships with its own measured error rates, a public account of where its best score misleads, and a rule that a model's opinion cannot remove a finding.

### Documentation

| Document | For |
|---|---|
| [Case study](./docs/CASE_STUDY.md) | A hiring manager: problem, build, result, limits |
| [User manual](./docs/USER_MANUAL.md), [Technical manual](./docs/TECHNICAL_MANUAL.md) | Running and extending it |
| [The arithmetic](./docs/MATH.md) | Every formula, its source, and the test that recomputes each rate from raw counts |
| [Submission sheet](./SUBMISSION.md) | The grader: links, where each rubric item is, what the owner did by hand |
| [Architecture](./docs/ARCHITECTURE.md), [Threat model](./docs/THREAT_MODEL.md) | Design and risk review |
| [Market analysis](./docs/MARKET_ANALYSIS.md), [Pricing](./docs/PRICING.md) | Planning documents. Their figures are external estimates and the author's assumptions, not results of this project |
| [`packet/`](./packet/README.md), [`evidence/`](./evidence/) | The November coursework packet and its raw outputs, written before the final rubric and kept unchanged |

### Earlier records

Results from before the validation work (a small pilot in April, the fix agent's first runs in November) are in
[`study/results/`](./study/results/) and [`evidence/`](./evidence/) with their own notes on what they do and do not show.
They are not used for any claim in this README.

---

## AI use

This project was built with an AI assistant, Claude (Anthropic), working under the author's direction. Claude wrote most of the code,
tests and documents and ran the checks recorded in `RUN_LOG.md`. The author set the scope, made the decisions and is responsible for
the result. Exactly who did what, with prompt excerpts, is in [`CONTRIBUTIONS.md`](./CONTRIBUTIONS.md); every commit carries a co-author
trailer. At run time the scanner uses no AI model. The optional second opinion uses a model that runs on your own computer.

## Credits and license

Built for INFO 7375 Computational Skepticism for AI at Northeastern University, taught by Professor Nik Bear Brown, whose rubric, templates
and audit tool shaped the validation. Benchmark: OWASP Benchmark for Python (GPL-3.0, not redistributed). Category lists: OWASP Top 10:2025
(CC BY-SA 4.0). Baselines: Bandit and Semgrep. Built with AI assistance (Claude); who did what is in [`CONTRIBUTIONS.md`](./CONTRIBUTIONS.md).
Full source list: [`SOURCES.md`](./SOURCES.md).

Apache-2.0. See [LICENSE](./LICENSE) and [NOTICE](./NOTICE).

**Author:** Aravind Balaji · [aravindbalaji.com](https://aravindbalaji.com) · [GitHub](https://github.com/AravindB98) · [LinkedIn](https://linkedin.com/in/aravindbalaji250)
