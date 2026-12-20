# Final project: GlucoTrace

**Yashika Lodh** · INFO 7375, Fall 2026

GlucoTrace explains how glucose responded to each meal, and lets you check every word. Code computes the numbers from CGM data, Claude writes a short plain-language explanation, and code verifies every sentence against those numbers before it is shown as fact.

## Why you should believe it

- **The code is checked against me.** I worked out 10 meals by hand before comparing; the code matches all 10.
- **The checker is checked against known errors.** 9 kinds of mistakes planted in every explanation: 99 of 99 caught.
- **Its blind spot is shown on purpose.** A cause written in other words ("The large lunch drove this rise.") passes the checker every time. That is why I also read all 33 sentences myself: 0 misleading.
- **Every number traces back.** Each reading keeps its CGMacros file and row; every output number names its source (docs/ATTESTATION.md, signed).

## Check it yourself in two minutes

No API key, no model and no internet needed:

    git clone https://github.com/yashika-lodh/GlucoTrace.git
    cd GlucoTrace && pnpm install
    pnpm test && pnpm check

## Submission

- Repository: https://github.com/yashika-lodh/GlucoTrace
- Pull request: https://github.com/yashika-lodh/GlucoTrace/pull/10 (from contrib/yashika-l-verified-explanations)
- Final commit: 86dd2b5ee6112acfd972bd9ed8895bfe77bf43fc
- Portfolio: https://www.yashikalodh.com/projects/glucotrace
- Video (4:28): https://github.com/user-attachments/assets/ca4ed383-6f88-48e9-9f29-08a144011135

Not medical advice. Data: CGMacros (PhysioNet), CC BY-NC-SA 4.0.
