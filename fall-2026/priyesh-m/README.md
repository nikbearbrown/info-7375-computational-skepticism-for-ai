# Pinned Docs, Cited Answers

A command-line tool that answers a coding question from one library's official docs, pinned to one version, and attaches a word-for-word quote to every claim so you can check it. It works on any library whose docs are text files in a git repo (`pinned-docs add <owner/repo>` onboards it, or refuses with a reason); see **Library coverage** below for what that claim rests on and what it does not cover.

> **What a good answer from this tool does and does not guarantee.** `QUOTES_FOUND` means each quote was found word for word on the cited page of the pinned docs. It does **not** mean each claim is supported by its quote: in my Flask test, 8 of 16 such answers had at least one claim its quote did not fully back, and my warning checks caught 5 of the 8 problem claims at best. Read the quotes. A plain model with no docs was at least as accurate as this tool on all three of my question sets; what this tool adds is a quoted source for each claim, and refusal when quotes cannot be found.

| Result (all hand-judged by me, one author, not blind; keyword-scorer numbers in section 3) | Agent | Plain model |
|---|---|---|
| Pydantic dev set (31 questions) | 29/31 | 30/31 |
| Pydantic held-out (23, committed before running) | 22/23 + 1 partial | 23/23 |
| Flask 3.1.3 (23, frozen code, run once) | 22/23 | 23/23 |

Every figure in this README is listed with its source record in [`docs/ATTESTATION.md`](docs/ATTESTATION.md) and re-checked by `scripts/ethics_gate.py`. Break attempt: [`docs/BREAK_ATTEMPT.md`](docs/BREAK_ATTEMPT.md). Honest run: [`docs/HONEST_RUN.md`](docs/HONEST_RUN.md). Two-customer pair: [`recipes/pinned-docs-ask.md`](recipes/pinned-docs-ask.md) (for an AI) and [`recipes/pinned-docs-ask.card.md`](recipes/pinned-docs-ask.card.md) (for a person).

## Library coverage
**"Any library" here means: documentation that is text files (`.md` `.mdx` `.rst` `.txt`) in a git repo at a release tag.** Details, evidence and limits: [`docs/LIBRARY_AGNOSTIC.md`](docs/LIBRARY_AGNOSTIC.md).
- **Onboarding:** `pinned-docs add owner/repo` found usable docs for 14 of 17 libraries I had not touched, in five language ecosystems, and refused 3 with a reason (no docs folder, docs too small, AsciiDoc; AsciiDoc has since been added). Reading the results exposed three defects in it (silently picking an old tag scheme, translated copies counted as pages, a misleading refusal); all three are fixed and tested. A second batch of 16 fresh libraries scored 12 of 16 against my committed predictions: it refused 4 of 5 empty-docs cases correctly, but registered `cli/cli`'s contributor docs as if they were its manual, and `nodejs/node`'s `doc` folder (57% changelogs). Onboarding now warns about changelog-heavy or contributor-heavy folders; the warning catches node but not cli/cli.
- **Retrieval across 39 libraries** (509 model-written questions, key = a verbatim docs sentence): the passage a question came from is in the 6 the model is shown for 0.85 of questions (macro average), 0.855 on 13 held-out libraries, and 0.662 on the harder questions with less vocabulary overlap. So about 1 question in 7 can get a wrong "the docs don't say". Indexing the largest set (5684 chunks) takes under a second.
- **A retrieval variant that looked better on the tuning libraries did not generalise** (held-out 0.830 vs 0.855, not significant even on tuning), so it was not adopted. My adoption rule was committed before the test.
- **End to end on 4 libraries not tuned on** (django, fastify, mdbook, tornado; 40 questions fixed in advance): 29 answered, 8 of 8 traps refused. I read every answer: none contradicted the docs; 18 fully supported, 11 with a claim beyond its quote, and 3 wrong refusals where the docs do state the answer. **Treat the 18 as an upper bound:** in a blind re-reading by the author of 16 of my labelled answers, 4 of the 9 I had called fully supported were rated lower (see the next bullet).
- **Blind check of my labels (the author's own reading):** the author rated 45 claims in 20 answers from their quotes alone, without seeing my labels. On the 16 real answers the author and I agreed on 12 (Cohen's kappa 0.522), but **every disagreement was in one direction**: the author rated 5 of 16 answers fully supported where I had rated 9, so my "supported" labels were too generous. Of 4 deliberately broken controls, 3 were caught. The author then corrected two lines as typos (after seeing the first report, so not blind for those two): 13 of 16 agreed, kappa 0.636, 4 of 4 controls caught, 6 of 16 fully supported against my 9; the three remaining disagreements go the same direction. Using the author's ratings as ground truth, the tool's warning had **precision 7/10 and recall 7/17** (corrected ratings: 7/16) on the 37 claims in those answers: when it warns it is usually right, but it misses more than half of the claims that are not fully backed by their quote. Details and the four disagreements: [`docs/blind_check/RESULT.md`](docs/blind_check/RESULT.md).
- **You can give a link, not only `owner/repo`:** a GitHub repo or folder link (`github.com/o/r/tree/main/docs`) or a Read the Docs link (`attrs.readthedocs.io/en/25.1.0/`, which looks up the source repo and pins that version). A documentation website on a custom domain (such as `docs.celeryq.dev`) is refused with a reason, because a website has no release tags to pin to.
- **`ask --lib owner/repo` onboards by itself** (and with `--project` pins the version your project uses); a bare name is never guessed into a repository; `--no-onboard` forbids downloads.
- **Retrying a refusal with 20 passages is now the default**, adopted under a rule I committed before the test: on 80 fresh questions it turned 6 of 8 wrong refusals into answers (62 of 64 answerable questions answered, up from 56) and answered none of 16 traps. It costs one extra model call per refusal, and 16 traps is a small sample.
- **Changelogs (on by default, `--no-history` to skip):** "when was X removed?" questions live in a changelog that is often outside the docs folder (Flask's `CHANGES.rst`, Pydantic's `HISTORY.md`; 24 of 41 registered libraries have a root-level changelog file). For a history-type question the tool also searches it. A first pre-registered test failed my rule (9 of 13 answered against 4, but 2 of the 9 wrong), so it was opt-in; after the detector was widened, a second test on 12 fresh questions answered 12 against 1 without it, 0 of 6 traps, and by my reading none wrong, so by the rule I committed first it is now the default. The versions in a claim often come from a section title that its quote does not contain, which the warnings flag.
- **Partial answers (opt-in, `--coverage`):** with the flag the model lists the parts of a multi-part question the excerpts do not answer, printed as its own unchecked list. In a pre-registered test it named the invented part in 12 of 12 mixed questions and answered 0 of 6 traps, **but it also listed gaps on 6 of 8 questions whose two parts were both in the docs and on 5 of 10 single-part questions** (rule: at most 2 each), so by the rule I committed first it stays opt-in. Many of those lists are accurate about the retrieved excerpts but not about the docs.
- **Code examples outside the docs folder (opt-in, `--examples`):** FastAPI's tutorials include their code from `docs_src/`, which the tool could not see. `pinned-docs examples --lib fastapi` fetches it and `ask --examples` searches it for code questions. In a pre-registered test it gave 6 answers carrying the expected code against 2 without, and answered 0 of 6 traps, **but it found the right file in the top 3 for only 5 of 13 questions (the rule needed 8)**, so it stays opt-in. Only FastAPI is affected at scale among the 43 registered libraries.
- **Jupyter notebooks are read** (`.ipynb`): markdown cells as written, code cells as code, outputs ignored. TensorFlow's guides, which were refused before because 185 of 284 files are notebooks, now onboard and answer your `tf.contrib` question. A quote from a notebook is checked against that converted cell text, not the raw JSON.
- **Docs-only repositories (`--ref main`):** a website's source with no release tags (react.dev, tailwindcss.com) can be pinned to a branch's current commit. Every answer then says it is a snapshot, not a release, and the version check compares nothing. Both of my React and Tailwind questions were answered this way.
- **A blind spot:** libraries documented with Sphinx autodoc or mkdocstrings keep their API descriptions in source docstrings, not in the text this tool reads; 14 of 41 registered libraries have that on 10%+ of their pages. `add` warns about it, and the benchmark above does not test such questions.
- **Version check:** with `--project DIR` it reads your dependency files and stops (`VERSION_MISMATCH`) if the pinned docs are a different minor or major version, and prints the command to pin yours.
- **Not covered:** docs generated from code (rustdoc, Javadoc), websites other than docs-only repositories, and API descriptions that live in source docstrings; the code check outside Python; real users' questions; and answer quality beyond the samples above, judged by one reader.

## 1. What it is
Retrieval (BM25) over a pinned docs snapshot, a prompt contract for `claude -p`, and checks that do not trust the model: every quote must exist verbatim on the page it cites (otherwise one retry, then the answer is withheld), plus advisory warnings and an opt-in, sandboxed run of any code snippet at the pinned version.

| Component | State |
|---|---|
| Snapshot loader and manifest (`src/pinned_docs/snapshot.py`) | built |
| Quote checker (`quotes.py`), mutation harness, 25-library run | built |
| Retrieval, prompt contract, `ask` CLI via `claude -p`, one retry (`retrieval.py`, `contract.py`, `agent.py`) | built |
| Claim-vs-quote warnings (`anchors.py`) | built; advisory, recall measured at 5 of 8 on Flask |
| Run-the-code check (`coderun.py`, `--run-code`, opt-in) | works for the 32 registered Python entries, 30 libraries plus 2 older-version copies (each has a PyPI package verified at the pinned version); the 11 non-Python ones (JavaScript, Go, Rust, Ruby, Java) report `CODE_NOT_RUN` |
| Eval sets, runner, plain-model baseline, claims ledger, ethics gate, drift check | built |
| Auto-onboarding of a new library (`pinned-docs add`, `onboard.py`), refuses with a reason | built; 17 unseen libraries tried |
| Version detection and gate (`pinned-docs versions`, `ask --project`; `versions.py`) | built; reads Python, Node, Go, Rust and Ruby dependency files |
| Auto-onboarding in `ask`, AsciiDoc, refusal retry with 20 passages (`onboard.py`, `agent.py`) | built; retry adopted by a pre-registered rule |
| Retrieval benchmark across 39 libraries, spot check on 4 | built |
| A blind human check of claim support (planned in the pitch) | **not done** |
| `FAILURES.md`, a Context7 comparison, eval questions from GitHub issues | **not done** |

## 2. Install and run
Needs Python 3.10+ and git.

**Install**
```bash
python3 -m venv .venv && .venv/bin/pip install -e '.[dev]'
```
**Tests** (no model, no network, no API key; 221 tests collected, of which 4 skip unless macOS or `PINNED_NET_TESTS=1`)
```bash
.venv/bin/pytest -q
python3 scripts/check_pair.py        # recipe, card and code agree
python3 scripts/ethics_gate.py       # privacy and honesty gate; exit 1 means stop
```
**Usage** (needs the internet for the first fetch; `ask` also needs a logged-in `claude` CLI, uses your plan's usage, and no API key)
```bash
python3 scripts/fetch_snapshots.py --only pydantic                       # internet: pin and clone the docs of a registered library
.venv/bin/pinned-docs add psf/requests                                   # internet: onboard ANY text-docs library (refuses with a reason if it cannot)
.venv/bin/pinned-docs ask --lib pallets/werkzeug "..."                    # internet + claude: onboards it first if needed, then answers (retries a refusal with 20 passages)
.venv/bin/pinned-docs add https://attrs.readthedocs.io/en/25.1.0/        # internet: a Read the Docs link (or a GitHub folder link) works too
.venv/bin/pinned-docs versions ./my-project                              # offline: which versions your project uses vs the pinned docs
.venv/bin/pinned-docs ask --lib pydantic "What replaced the dict() method in Pydantic v2?"   # needs claude
.venv/bin/pinned-docs ask --lib pydantic --project ./my-project "..."    # stops if your version differs from the pinned docs
.venv/bin/pinned-docs ask --lib pydantic --run-code "..."                # also run the snippet (sandboxed on macOS)
.venv/bin/pinned-docs ask --lib pydantic --replay recorded.json "..."    # offline, with recorded model replies
.venv/bin/python scripts/ask_many.py --lib flask --questions my_questions.txt                       # many questions from a text file, one per line, without the pinned-docs command (needs claude)
.venv/bin/python scripts/ask_many.py --lib flask --questions my_questions.txt --model-cmd "ollama run llama3"   # any command that reads the prompt on stdin as the model (untested with real models other than claude)
```
**Example input and output** (real runs from `reports/user_questions_run_3.txt`, shortened with `...`; quotes are verbatim)

*Input:* one library and one plain-English question.
```bash
.venv/bin/pinned-docs ask --lib requests "How do I implement automatic retries with exponential backoff, request timeouts, and exception handling using the Python Requests library? Provide a working code example."
```
*Output:* a status line, then claims, each with its own quote and source page, then any code. A `WARNING` line means the claim names something its quote does not contain, or the quote is cut off.
```
[QUOTES_FOUND] requests v2.34.2  (record: output/runs/2026-12-20T192950-requests.json)
2 claim(s) carry a WARNING below: the claim names something its quote does not contain, or the quote is cut off.
Every quote below exists on the cited page. That does NOT mean each claim is supported by its quote; read the quotes.
- Requests does not retry failed connections by default, so retries must be configured explicitly.
    > By default, Requests does not retry failed connections.
    (docs/user/advanced.rst)
- Automatic retries with backoff are implemented within a Session using urllib3's Retry class. The excerpts name backoff and a backoff_factor parameter but do not describe the delay as exponential.
    > to implement automatic retries with a powerful array of features, including
    (docs/user/advanced.rst)
    WARNING: claim names backoff_factor but its quote does not contain it
...
code (NOT run-checked; use --run-code):
import requests
from urllib3.util import Retry
...
```
When the docs are silent the tool refuses instead of guessing (`ask --lib fastapi "Does FastAPI provide a built-in @app.rate_limit() decorator ...?"`):
```
[REFUSED] fastapi 0.168.3  (record: output/runs/2026-12-20T193002-fastapi.json)
The excerpts do not mention any built-in @app.rate_limit() decorator, the version that introduced one, or how to configure rate limiting in FastAPI.
(a retry with 20 passages also refused)
```
**Statuses.** `QUOTES_FOUND`: every quote was found word for word on its cited page (this does **not** mean the claim is supported by its quote; you read the quote and judge that). `REFUSED`: the model says the docs are silent (its statement, not checked). `REJECTED`: the quotes failed the check twice, so nothing is shown as an answer. `NO_CONTEXT`, `ERROR`, `VERSION_MISMATCH`: no usable passages, the model call failed, or your project's version differs from the pinned docs. Every run also writes a JSON record (question, retrieved passages, raw model reply, each quote check, status) to `output/runs/`, and `--json` prints it instead of the formatted answer.

**Reproduce the validation**
```bash
.venv/bin/python scripts/retrieval_benchmark.py --variant baseline                       # offline: retrieval across 39 libraries (questions are in data/eval/auto/)
.venv/bin/python scripts/gen_questions.py --n 15                         # model: regenerate those questions (~39 claude calls)
.venv/bin/python scripts/spot_check.py run                               # model: the 40-question end-to-end spot check
.venv/bin/python scripts/retry_eval.py run && .venv/bin/python scripts/retry_eval.py phase2   # model: the pre-registered refusal-retry test (80 questions)
python3 scripts/validate_evalset.py data/eval/flask_3.1.3.jsonl data/snapshots/flask      # audit an answer key (offline)
.venv/bin/python scripts/retrieval_check.py data/eval/flask_3.1.3.jsonl data/snapshots/flask   # retrieval, no model
.venv/bin/python scripts/mutation_check.py data/snapshots/pydantic --n 300 --seed 7     # quote checker
.venv/bin/python scripts/run_eval.py --lib flask --eval data/eval/flask_3.1.3.jsonl --mode both   # model: roughly 46 to 70 claude calls
```
Steps that need a model: `ask`, `run_eval.py`, `break_live.py`. Steps that need the internet: `fetch_snapshots.py`, the first `--run-code` (builds a venv), `PINNED_NET_TESTS=1`. Everything else, including all tests, is offline.

## 3. How it was validated
Each result gives the command and the record it came from; every number is in the attestation ledger.

- **Quote checker on known answers** (`mutation_check.py`): real sentences from the docs (controls) must pass; the same sentences broken seven ways (word swap, number change, negation, insert, drop, case, wrong page) must fail. Pydantic, seed 7: genuine quotes accepted 300 / 300, broken quotes caught 1614 / 1614. All 25 libraries x 2 seeds: 0 rejected, 0 missed (`reports/all_libraries.md`). **Read this correctly:** the checker is an exact-substring test, so catching text that is not on the page is near-tautological. It shows no false rejects and no gaps in those error types; it does not show answers are right. A first version of this harness gave a meaningless 100% because it altered the text; the fix is in `FRICTIONAL.md`.
- **Eval sets I wrote from the docs** (`validate_evalset.py` first checks every gold quote is verbatim in the docs and every trap's key term appears nowhere in them): Pydantic dev (31), Pydantic held-out (23, committed before running), Flask (23, committed before running, code frozen at `4673b27`). Keyword scorer (agent / plain): dev 29/31 / 29/31, held-out 23/23 / 19/23, Flask 22/23 / 19/23. The keyword scorer is crude in both directions, so I read the answers: hand-judged scores are in the table at the top. The scorer wrongly failed the plain model's correct answers 4 times on each of the last two sets and passed its one confident error (A18).
- **Retrieval, no model:** the chunk holding the gold quote is in the top 6 for 20/21 (dev; 19/21 before my fixes), 15/17 (held-out) and 16/17 (Flask).
- **Claim-vs-quote warnings:** on Flask, the 42 claims were read; 8 had a real evidence problem; the first two warnings flagged 13 claims (9 of them fine in substance) and caught 4 of the 8, and the later overlap warning caught a 5th and added one false flag. I chose the overlap threshold after seeing the data, so even that is optimistic. Pydantic figures for these checks are from the set they were designed on.
- **Run-the-code:** known-answer tests on real `pydantic==2.14.1` (new name runs, v1 `.dict()` caught as deprecation, invented method errors); 33 saved snippets: 26 ran, 3 need another package, 3 are doc fragments, 1 refused as unsafe, none failed from a wrong API. A pass means "ran", not "correct".
- **Break attempt** ([details](docs/BREAK_ATTEMPT.md)): the code guard failed 5 of 5 harmless bypasses (fixed with an OS sandbox on macOS); the checker passes a claim that contradicts its own quote; a rejected fabricated quote can be replaced on retry by a real, unrelated one. The live model withstood all 13 prompts (13 prompts in three kinds: false premise, wrong version, "ignore the refusal rule").
- **Library coverage** ([details and limits](docs/LIBRARY_AGNOSTIC.md)): onboarding 14 of 17 first try with three self-found defects fixed; retrieval benchmark on 39 libraries (0.85 in the top 6; 0.662 on harder questions); a held-out test that rejected a variant that had looked better; a 40-question end-to-end spot check on 4 untuned libraries (my reading: 18 fully supported, 11 with a claim beyond its quote, 3 wrong refusals, none contradicting the docs).
- **Plausibility audit and honest run** ([details](docs/HONEST_RUN.md)): a content-free question reached the model until I added an input gate; every quote lay inside the text the model was shown (87 claims checkable).
- **What none of this shows:** that any answer is true, that a quote supports its claim, or that the tool works for libraries other than the two tested for answers. The questions, answer keys and hand-judgments are one author's work.

## 4. Why I made these decisions
- **Exact match, no fuzzy matching.** A paraphrase passed off as a quote is the failure the tool exists to catch. Rejected: fuzzy or embedding-similarity matching (it would accept near-misses). Cost: harmless formatting differences are rejected.
- **Quote minimum changed from "4 words" to 20 characters and 3 word tokens.** The word rule counted `|` characters as words (so `| dict() | model_dump() |` passed) and rejected the legitimate `bump-pydantic my_package`. A table row is allowed with 2 tokens, but the checker itself finds the table's header and shows it, so a reader can see which column is v1.
- **`claude -p`, not the API.** The course forbids API keys; tests use a scripted fake model or recorded replies, so they run on a clean machine. The code never reads an API key.
- **`VERIFIED` renamed `QUOTES_FOUND`.** The Flask evidence showed the old name overclaimed.
- **Warnings, not rejections.** Rejected: rejecting on every flag (10 of 27 flags on Pydantic were fine in substance, and I could not test a stricter rule on a fresh set in time); and a model-as-judge for "does the quote support the claim" (it would break the rule of not trusting the model). So the limit is stated instead.
- **BM25, not embeddings.** No dependency, no model call, and a model-free retrieval metric. Cost: a bullet list of removed names ranked 7th (Pydantic A19), and one Flask config entry 8th (F02): both became wrong refusals. I did not raise `k` or the boost to make them pass, because I chose those settings after seeing those questions.
- **Held-out and frozen-code discipline.** The dev set was tuned on; the held-out and Flask sets were committed before any model ran, and the Flask run records the git commit and that the tree was clean.
- **Code check is opt-in, sandboxed, and says "ran", not "correct".** I rejected trusting a static filter after it failed 5 of 5 bypasses.
- **`HISTORY.md` dropped as a question source.** It sits outside the `docs/` folder the agent searches, so those questions would be traps, not questions.
- **Onboarding refuses instead of guessing.** A wrong docs folder or tag is worse than none, because answers would silently come from the wrong text. Rejected: always falling back to the repo's README or to the largest folder. Cost: libraries with docs elsewhere (express) are turned away.
- **Links are translated, websites are not crawled.** GitHub and Read the Docs links resolve to a git repo and a release; any other site is refused. Rejected: scraping documentation sites, because quotes would no longer be tied to a version and the page can change under them.
- **Refusal retry adopted, by rule.** Showing the model 20 passages after a refusal, tested on 80 fresh questions under a rule committed first, recovered 6 of 8 wrong refusals and answered none of 16 traps. Rejected: raising the default to 10 or 20 passages for every question (untested effect on answer quality, longer prompts everywhere).
- **Retrieval variant not adopted.** I tried 7 changes and chose by tuning-library score, but committed an adoption rule requiring the held-out libraries to agree; they did not, so the plain BM25 stays. The number of passages shown (`--k`, default 6) is left alone because its effect on answers is untested.
- **Scope:** quote checking on 25 libraries; answers read on 6 libraries (pydantic, flask, django, fastify, mdbook, tornado); retrieval measured on 39. Not claimed for the rest.

Dated record of choices, mistakes and corrections: [`FRICTIONAL.md`](FRICTIONAL.md). Run history: [`RUN_LOG.md`](RUN_LOG.md).

## Layout
`src/pinned_docs/` code · `scripts/` runners and gates · `recipes/` the AI instructions and the human card · `docs/` attestation, break attempt, honest run · `data/` registry, lock file, eval sets, claims ledger (snapshots and venvs are gitignored) · `reports/` outputs · `tests/` · `output/` per-run records (gitignored).

## AI use
Built with Claude Code (Claude Sonnet 5.5) at the author's direction: the model wrote most of the code, tests and first drafts of the logs and docs; the author chose the project and scope and decided each step. Runtime model calls go through `claude -p`. All eval questions, answer keys and judgments are described in the attestation by who made them.

## License
MIT (see `LICENSE`), chosen by the author.
