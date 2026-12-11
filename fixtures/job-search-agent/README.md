# The audit case: a job-search agent

Every lab in this course audits one system: the `greenhouse-watch` skill of the public [Reallocation Engine](https://github.com/nikbearbrown/the-reallocation-engine/tree/522711db1cd433461f40a360e6483bbb970ff612) (MIT licence). It watches a public job board, keeps the postings it has not seen before, scores each one against a written rule for a résumé, and says why. The labs do not build it. They check what it claims.

The person is fictional, the postings are real public postings, and every file here is copied unchanged from the engine at commit `522711d` (dated 2026-11-16). The same four files are the lab case in the sibling course INFO 7375 Prompt Engineering for Generative AI. Nobody needs a private file or a network connection to follow a lab.

## The four files

| File | What it is | Copied from (commit `522711d`) |
|---|---|---|
| `aarav-patel.resume.json` | The résumé of **Aarav Patel, a fictional persona**: MS Information Systems, Boston, open to remote, F-1 STEM OPT, aiming at backend and platform roles. His contact details use `example.com` and a 555 number. | `search/examples/aarav-patel/resume.example.json` |
| `airbnb-board-2026-09-16.json` | Three real Airbnb postings from Airbnb's public Greenhouse board, with the ad text trimmed, captured 2026-09-16. Job ids 8189374, 8192330 and 8184174. | `.claude/skills/greenhouse-watch/tests/fixture-board.json` |
| `airbnb-second-run-2026-09-16.json` | The record of one real run of the skill on Airbnb's full board (163 postings) for Aarav. It is a **seeded second run**: 25 ids were removed from the state file to stand in for a later day, so 25 postings count as new. The rule kept 7 and skipped 18. The ad text is not in this file, only titles, locations, scores, reasons and the "why" lines. | `.claude/skills/greenhouse-watch/examples/airbnb-aarav-2026-09-16/run-second-run.json` |
| `scheme.default.json` | The written matching rule (`default-0.1`, threshold 3.0) that the verdicts claim to follow. Every rule is a string match a person can apply by hand. | `.claude/skills/greenhouse-watch/scheme.default.json` |

## What the files can and cannot settle

- The run record says which postings **matched the rule**. It does not say which jobs are worth Aarav's time, and nothing in these files can. That is a person's decision, and it stays a person's decision in every lab.
- The record lists only the 25 new postings. The other 138 postings the run saw are not in it.
- The three-posting board and the 25-posting record are different captures. No posting is in both.
- The ad text of the 25 postings is not here, so a skill match in the record can be re-added by hand but not re-found in the posting.
- The postings were open on 2026-09-16 and may have closed since. A lab step that needs the live board says so, and is marked NOT RUN when it cannot run.

## What this case is not

Not a real person's data. Never put a real résumé, real contacts or a real application history in this folder or in any lab record. The location groups some labs compare ("US or remote" and "outside the US, on site") are teaching groups for an audit, not demographic findings.

## Running the stored script offline

With the engine cloned beside this repository at commit `522711d`:

```bash
python3 ../the-reallocation-engine/.claude/skills/greenhouse-watch/scripts/greenhouse_watch.py \
  --board airbnb --resume fixtures/job-search-agent/aarav-patel.resume.json \
  --state learning-artifacts/run/state.json --out learning-artifacts/run/out \
  --fixture fixtures/job-search-agent/airbnb-board-2026-09-16.json
```

The first run is a baseline: `BASELINE airbnb: seen=3 new=0 relevant=0 skipped=0`. It reads the two input files and writes only the state file and the `out/` folder. Nothing is fetched while `--fixture` is given.

Copied 2026-12-11 for the spring 2027 course blueprint. The engine's licence and history are in its own repository.
