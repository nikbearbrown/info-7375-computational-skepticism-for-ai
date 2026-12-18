UX Research Insight Validator

**Bingjie Z · INFO 7375 · Fall 2026 · Final Project**

The Validator lets UX researchers compare a draft report with the interviews behind it. A quote can match the transcript word for word while omitting the condition that matters to a design decision.

| Submission | Where to find it |
| --- | --- |
| Project repository | [BingjieZhou327/ux-research-insight-validator](https://github.com/BingjieZhou327/ux-research-insight-validator) |
| Pull request | [PR #1 · implementation and evidence](https://github.com/BingjieZhou327/ux-research-insight-validator/pull/1) |
| Final project commit | [`252adfdfcd72c41092d1cae0791f9449d1eac849`](https://github.com/BingjieZhou327/ux-research-insight-validator/tree/252adfdfcd72c41092d1cae0791f9449d1eac849) |
| Portfolio | Canvas attachment · `UX-Insight-Validator-Case-Study-v4.pdf` · 4 pages |
| Explainer video | Canvas attachment · `UX-Insight-Validator-Final.mp4` · 3 min 26 sec |

**Start with the [submitted code](https://github.com/BingjieZhou327/ux-research-insight-validator/tree/252adfdfcd72c41092d1cae0791f9449d1eac849).** The default `main` branch contains the earlier starter. PR #1 contains the complete app on `contrib/bingjie-z-insight-validator`.

## Run the submitted version

Use Git, Python 3.10 or newer and a browser. No API key or model login is needed for these commands. The following checks work offline after cloning. Run them in this order because they append local logs.

```sh
git clone --branch contrib/bingjie-z-insight-validator https://github.com/BingjieZhou327/ux-research-insight-validator.git
cd ux-research-insight-validator
git checkout --detach 252adfdfcd72c41092d1cae0791f9449d1eac849
python3 -m scripts.evidence_gate
python3 -m scripts.insight_check
python3 tests/launch_smoke.py
python3 start.py
```

Choose **Try Tonightly demo** and open F02. Read the end of P04’s answer. The missing privacy condition changes what the team can conclude. Use **Review** to revise the finding and **Export review** to keep the decision. Stop the server with Control-C.

## Inspect the evidence

The app checks the speaker and evaluates the claim separately. For example, T05 assigns P05’s words to P01. The speaker can be checked directly. P01 also wanted the full cost before booking, so the attribution error alone cannot show that P01 disagreed.

| Question | Evidence |
| --- | --- |
| How did the project evolve? | [Development decisions](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/FRICTIONAL.md) · [Run log](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/RUN_LOG.md) · [Commit mapping](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/docs/publication-history.md) |
| Can another person or agent run the app? | [Workflow](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/docs/workbench/AGENTS.md) · [Reviewer card](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/docs/workbench/insight.card.md) |
| What did the original experiment measure? | [Signed review of the original paired comparison](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/VERIFIED_DATA.md) · [Terminal output](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/reports/paired-terminal.txt) · [Failure tests and sensitivity analysis](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/reports/honest-20261217T220423707993Z.md) |
| What changed in the expanded app? | [Evidence boundaries and limitations](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/docs/workbench/validation.md) · [Offline checks](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/reports/navigation-terminal.txt) · [Browser results](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/reports/navigation-browser.txt) |

On the frozen reference for 12 synthetic cases, direct Claude matched 11 verdicts and the Validator matched 12. T05 accounts for the entire difference. Using the original draft reference reverses the ranking. The separate local rules check matched 10 of 12 reference verdicts. It missed T01 and T07. A complete set of 180 finding–answer checks establishes coverage of the supplied answers. Interpreting a participant’s intent still requires a human.

## Contributions and scope

Bingjie Z defined the UX problem, separated incorrect attribution from substantive disagreement, reviewed the reference revisions, and directed the product and navigation changes. Claude Code supplied the original model judgments. ChatGPT assisted with implementation, synthetic examples, testing, documentation and the portfolio. ChatGPT produced the explainer and operated the Linux terminal in the continuous recording from 00:45 to 01:22.75.

The original signature covers the first paired comparison. The checks below document the later application and portfolio. They were run separately from the signed review.

<details>
<summary>Final commit · clean Linux checkout and offline verification</summary>

ChatGPT ran the checks below in a separate full checkout of `252adfdfcd72c41092d1cae0791f9449d1eac849`. The Frictional audit was static. The Python and Node.js tests ran directly on Linux. There was no new model call. The audit filenames printed by the local commands belong to that checkout. The project’s published records are linked above.

```text
$ git rev-parse HEAD
252adfdfcd72c41092d1cae0791f9449d1eac849
$ python3 --version
Python 3.12.16

Frictional static audit · Next steps
No next steps follow from what this audit could check. That is not a verdict on the work.

$ python3 -m scripts.evidence_gate
PASS | privacy patterns | index, tracked files and HEAD history
PASS | honesty checks | replay, scores, source links and simulated faults
LIMIT | a complete response can still misread the speaker
Human review and signature are separate. No signature issued.
Audit: reports/gate-20261218T132333887006Z.json

$ python3 -m scripts.insight_check
PASS | limited privacy pattern screen | 147 files
PASS | frozen data hashes, missing answer and false attribution controls
PASS | Ran 181 tests in 1.327s
PASS | offline | 40/40 links | JSON and HTML replay | insight-20261218T132336204891Z.json
PASS | offline | 180/180 links | JSON and HTML replay | insight-20261218T132336248277Z.json
PASS | saved | 180/180 links | JSON and HTML replay | insight-20261218T132336313529Z.json
Supplemental | synthetic | post-hoc | frozen v2 agreement
Run 1 | local_rules | verdict 10/12 | quoted 4/4 | omission cues 3/3
Verdict misses | T01, T07
T11 | E-P02-Q2 | schedule fit | found
T11 | E-P03-Q2 | public transit access | found
T11 | E-P04-Q2 | venue accessibility | found
SIMULATION ONLY | T05 | supported -> insufficient_evidence | wrong_participant
Coverage measures returned rows. Inspect meaning by hand.
Audit: reports/supplement-20261218T132336378930Z.json
PASS | offline checks finished | no model, signature or publication
Check record: reports/workbench-check-20261218T132336419176Z.json

$ python3 tests/launch_smoke.py
PASS | home has no embedded study
PASS | wrong host, origin and missing token are blocked
PASS | unrelated CSV + Markdown upload, 25 checks, resume, tamper rejection, private mode without new records
PASS | demo loads on request with 40 checks
PASS | saved study through the local editor | 180 checks, no new model call
PASS | new interview input, counterexample, saved HTML and verified JSON
PASS | server exits on Control-C

$ node tests/insight_ui.cjs
PASS | Pasted interviews and findings | IDs, quotes, invalid line rejection
PASS | Saved model replay | sensitivity table, T05 source comparison, T12 attribution
PASS | UI logic with stubs | finding, cue, reviewer notes, filters, exports, restore, editor, consent, error
```

</details>

<details>
<summary>Portfolio page 4 · reproduce the controlled speaker simulation</summary>

UX Research Insight Validator · December 18, 2026
Supplemental offline simulation based on [T05](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/data/evaluation/inputs/test_cases.json). ChatGPT ran this check while preparing the portfolio. The original evaluation and project files remain unchanged.

#### Result

With a fixed support signal, the old rule accepted all four incorrect attributions despite flagging the wrong speaker. The revised rule accepted none of the four. Both rules accepted the correct attribution.

#### What changed

[Source E-P05-Q2](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/data/evaluation/inputs/transcripts.json) contains the exact sentence “I want to know the total price, including fees, before I book.” P01 also wanted advance pricing information, using different words.

The check varied only the claimed speaker in the statement and its citation. Each variant used the same 15 synthetic answers. It assigned “support” to P05’s sentence and “context” to the other 14 answers. This deliberately supplied a false support signal for P01–P04 and a valid one for P05. The old and revised rules both knew who spoke. The change was whether the verdict could count a different speaker’s quote as proof of verbatim attribution.

These are five variations of **one quote**. The check measures one safeguard. It provides no estimate of overall accuracy or how people interpret the results. No people took part and no model was called. The original paired experiment used separate model outputs. The draft label “contradicted” was a review decision and is independent of the injected signal here.

#### Captured run

```text
252adfdfcd72c41092d1cae0791f9449d1eac849
Python 3.12.16
Speaker | Expected source? | Citation flag     | Legacy verdict | Revised verdict
P01     | No               | wrong_participant | supported      | insufficient_evidence
P02     | No               | wrong_participant | supported      | insufficient_evidence
P03     | No               | wrong_participant | supported      | insufficient_evidence
P04     | No               | wrong_participant | supported      | insufficient_evidence
P05     | Yes              | exact_match       | supported      | supported
```

#### Reproduce

Run the following in the root of [the tested revision](https://github.com/BingjieZhou327/ux-research-insight-validator/tree/252adfdfcd72c41092d1cae0791f9449d1eac849) with Python 3.10 or newer. The script uses the same mechanism as the [original single-case simulation](https://github.com/BingjieZhou327/ux-research-insight-validator/blob/252adfdfcd72c41092d1cae0791f9449d1eac849/scripts/insight_eval.py#L94-L107) and prints its results without writing to the repository.

```bash
git rev-parse HEAD
python3 --version
python3 -B - <<'PY'
from copy import deepcopy
from scripts import insight, insight_rules, paired_eval

data = insight.benchmark()
base = next(c for c in data["cases"] if c["case_id"] == "T05")
answers = {a["source_id"]: a for a in data["answers"]}
source = "E-P05-Q2"
quote = base["claimed_citations"][0]["quote"]
speakers = sorted({a["participant_id"] for a in answers.values()})
matches = [s for s, a in answers.items() if quote in a["text"]]
assert len(answers) == 15 and matches == [source]
assert speakers == ["P01", "P02", "P03", "P04", "P05"]
assert answers[source]["participant_id"] == "P05"

print("Speaker | Expected source? | Citation flag     | Legacy verdict | Revised verdict")
for speaker in speakers:
    case = deepcopy(base)
    case["finding"] = base["finding"].replace("P01", speaker, 1)
    case["claimed_citations"][0]["participant_id"] = speaker
    study = dict(data, cases=[case])
    # Simulate the same supplied support signal for every claimed speaker.
    labels = {s: "support" if s == source else "context" for s in answers}
    raw = paired_eval.encode({"T05": labels})
    old = paired_eval.response(raw, study, "validator")["T05"]
    signal = dict(verdict=old["verdict"], citation=old["citation"],
                  relations=labels, omissions=[], edit="")
    new = insight_rules.assemble(study, case, answers, signal)
    correct = speaker == answers[source]["participant_id"]
    assert old["citation"] == new["citation"]
    assert new["citation"] == ("exact_match" if correct else "wrong_participant")
    assert old["verdict"] == "supported"
    assert new["verdict"] == ("supported" if correct else "insufficient_evidence")
    assert new["support"] == ([source] if correct else [])
    print(f'{speaker:7} | {"Yes" if correct else "No":16} | {new["citation"]:17} | '
          f'{old["verdict"]:14} | {new["verdict"]}')
PY
```

</details>
