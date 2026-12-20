# zitiantao-l

The public record of Zitiantao Lin's work in INFO 7375, Fall 2026.

## Final project: Can a camera follow your gaze? A verified evaluation of cross-view gaze mapping

An evaluation tool that measures how accurately DINOv2 carries a gaze point from a first-person view into a third-person view, against an always-center and a random baseline, on 10 EgoExo4D takes and 1762 human-annotated frames. Every metric and decision rule was preregistered before any result was computed, every reported number is checked against the script that produced it, and the whole evaluation reproduces on a CPU with one command.

| Item | Link |
| --- | --- |
| Repository | https://github.com/ZitiantaoLin/crossview-gaze-eval (private; GitHub user `nikbearbrown` is a collaborator) |
| Pull request | https://github.com/ZitiantaoLin/crossview-gaze-eval/pull/1 (from `contrib/zitiantao-l-gaze-eval` into `main`) |
| Final commit | `bf8506572dec7e537bffc65a6794516b9a8d11bd` (`bf85065`), the last commit on the pull request; the `tests` workflow (Python 3.10 and 3.12) and the `frictional-audit` workflow both pass on it |
| Portfolio (case study) | https://github.com/ZitiantaoLin/crossview-gaze-eval-case-study |
| Video | 5:53, unlisted: https://youtu.be/Sts_-O2dwV8 . The middle section is a real, uncut terminal run recorded in one take on 2026-12-19: the commit history, `python scripts/reproduce_all.py` with all 11 steps passing, a deliberately changed input stopped by the hash gate, and the restore. The opening and closing were generated with an AI tool. |

## Where the evidence is

- `README.md`: "Why do you believe it?": what it is, how to run it, how it was validated, and why these decisions.
- `docs/PREREGISTRATION.md`: the rules, committed before any result.
- `docs/AGENTS.md` (for an AI agent) and `docs/crossview-gaze-eval.card.md` (for a person, with six failure modes).
- `docs/ATTESTATION.md`: the verified-versus-inferred boundary table, signed by me.
- `reports/honest_run.md`: plausibility audit, real terminal output, break attempts, metric readout, and what the machine could not know.
- `VERIFICATION.md`, `CONTRIBUTIONS.md`, `FRICTIONAL.md` and `RUN_LOG.md`.

## To check it from a fresh clone

With Python 3.10 or newer, no GPU, network access only for installing dependencies, and no model login:

    pip install -e ".[figures]"
    pytest
    python scripts/reproduce_all.py
