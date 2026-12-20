# DocCite final project

DocCite audits whether a documentation citation resolves at its exact range and supports the claim it accompanies under a documented judgment. The project ships a pinned Anthropic SDK reference snapshot, a reproducible benchmark, and an audit CLI.

| Submission item | Link or value |
| --- | --- |
| GitHub repository | https://github.com/Ziming-Liang/doccite |
| Pull request | https://github.com/Ziming-Liang/doccite/pull/1 |
| Final signed commit | `1a531761b18ffee5c8b76db2518488d23c8fad5c` |
| Portfolio case study | https://github.com/Ziming-Liang/doccite/blob/1a531761b18ffee5c8b76db2518488d23c8fad5c/docs/portfolio.md |
| Explainer video | https://drive.google.com/file/d/14YGpbyfiUpmepj_cmabbCKOkUPiHrzRh/view?usp=drive_link |

## Reproduce

```bash
python3 -m unittest discover -s tests -v
python3 -m src.doccite verify
python3 -m src.doccite audit --suite honest
python3 -m src.doccite audit --suite break
```

Among known-invalid answer fixtures, the substring baseline accepted 2/3 in the honest suite and 3/4 in the break suite. DocCite's two gates accepted 0/3 and 0/4 on those same cases. These counts describe the fixed fixtures. Unreviewed claim-citation pairs remain in review.
