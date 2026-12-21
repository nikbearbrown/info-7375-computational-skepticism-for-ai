# Final project — CheckedSQL (Yuhao F)

CheckedSQL checks whether a text-to-SQL answer is actually right: it runs the model's SQL and the
gold SQL on the public Chinook database (and on a variant copy), compares the results, and logs every
run. The model is called through `claude -p` (no API key anywhere in the code).

| Item | Link |
|---|---|
| Repository | https://github.com/Femon02/checkedsql |
| Contribution branch | `contrib/yuhao-f-validation-harness` |
| Pull request | https://github.com/Femon02/checkedsql/pull/1 |
| Final commit | `5f430c9969db919149239017bfaf00b16f6b86d3` |
| Portfolio piece | https://github.com/Femon02/checkedsql/blob/contrib/yuhao-f-validation-harness/docs/CASE-STUDY.md |
| Video (3–6 min, with an uncut live terminal segment) | [checkedsql-final-video.mp4](https://github.com/Femon02/info-7375-computational-skepticism-for-ai/blob/main/fall-2026/yuhao-f/final-project/checkedsql-final-video.mp4) (3:15, 1080p) |

## Where the graded pieces are (in the repository)

- FRICTIONAL.md and RUN_LOG.md, at the repository root
- AI instructions file: `AGENTS.md`; human card: `docs/checkedsql.card.md`
- Verified-data attestation: `reports/ATTESTATION.md`
- Honest run: `reports/HONEST-RUN.md` (break attempt in `reports/break/`)
- Frictional audit of this project: `reports/frictional-audit/`

## Measured results (all reproducible with the commands in the repository README)

- Gold queries: 0 errors, 0 ties
- Known-wrong answers caught: 14/18 on the original database, 16/18 with the variant database
  (questions 7 and 17 remain blind spots, documented)
- Known-right answers accepted: 11/11
- Replayed model run: 20/20 on both databases
- Live `claude -p` run: blocked by a network 403 (`MODEL_ERROR`, logged, not worked around);
  shown live in the video and logged in RUN_LOG.md on 2026-12-21
