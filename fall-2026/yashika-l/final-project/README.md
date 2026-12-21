# Final project: GlucoTrace

**Yashika Lodh** · INFO 7375, Fall 2026

GlucoTrace explains how glucose responded to each meal, and lets you check every word. Code computes the numbers from CGM data, Claude writes a short plain-language explanation, and code verifies every sentence against those numbers before it is shown as fact.

## Why you should believe it

- **The code is checked against me.** I worked out 10 meals by hand before comparing; the code matches all 10.
- **The checker is checked against known errors.** 9 kinds of mistakes planted in every explanation: 99 of 99 caught.
- **Its blind spot is shown on purpose.** A cause written in other words ("The large lunch drove this rise.") passes the checker every time. That is why I also read all 33 sentences myself: 0 misleading.
- **I tested the alternative I rejected.** Claude as a judge, on the same 121 items: it caught all 110 planted errors, including the 11 the checker misses, and rejected none of the 11 correct explanations. One run, one repeated paraphrase, so it is a candidate second check, not a replacement.
- **Every number traces back.** Each reading keeps its CGMacros file and row; every output number names its source (docs/ATTESTATION.md, signed).

## Check it yourself in two minutes

No API key and no model needed; only the install uses the internet:

    git clone https://github.com/yashika-lodh/GlucoTrace.git
    cd GlucoTrace && pnpm install
    pnpm test && pnpm check

On Linux, first run: `sudo apt-get install -y python3 make g++` (needed to build better-sqlite3).

## Submission

- Repository: https://github.com/yashika-lodh/GlucoTrace
- Pull request: https://github.com/yashika-lodh/GlucoTrace/pull/11 (from contrib/yashika-l-verified-explanations)
- Final commit: f8d4d340ea81769f0e41ad1deb15a0717bc185dc
- Portfolio: https://www.yashikalodh.com/projects/glucotrace
- Video (4:28): https://github.com/user-attachments/assets/ca4ed383-6f88-48e9-9f29-08a144011135

Not medical advice. Data: CGMacros (PhysioNet), CC BY-NC-SA 4.0.
