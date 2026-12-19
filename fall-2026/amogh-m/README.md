# amogh-m

A place for the public work of Amogh M — INFO 7375, Fall 2026.

# Final project: Pepper, the personal AI prompter

Pepper is a Chrome, Brave and Edge extension that rewrites a rough message to an AI chat into a clear one, with no API keys. It never sends who you are to the AI. This repository also holds the offline harness that validates it.

| Item | Link |
|---|---|
| Repository | https://github.com/amoghmaddur/pepper-ai-prompter |
| Pull request | https://github.com/amoghmaddur/pepper-ai-prompter/pull/1 (from `contrib/amogh-m-validation`) |
| Final commit | `14bdd8370a9ff70a4264d7aa8d20334fa2036c47` (`14bdd83`, the commit that signs ATTESTATION.md; it attests commit `811a0f7`) |
| Portfolio (case study) | https://amoghmaddur.github.io/pepper-ai-prompter/case-study.html (the same text is in `docs/case-study.md`) |
| Playground | https://amoghmaddur.github.io/pepper-ai-prompter/ |
| Video | "Run It Live", 4:16: a fresh clone of commit `14bdd83`, `npm test` and `npm run doctor`, then Pepper 0.7.0 in Chromium on Gemini, recorded in one take on 2026-12-19. https://github.com/amoghmaddur/pepper-ai-prompter/releases/download/v0.7.0/pepper-v07-live-run.mp4 (the same file is in the submission zip) |

## Where the evidence is

- The README's "Why do you believe it?": what Pepper is, how to run it, how it was validated, and the decisions behind it.
- `recipes/pepper.recipe.md` (for an AI agent) and `recipes/pepper.card.md` (for a person).
- `ATTESTATION.md`, `HONEST_RUN.md`, `VERIFICATION.md`, `CONTRIBUTIONS.md`, `PREDICTIONS.md`, `FRICTIONAL.md` and `RUN_LOG.md`.
- To check it from a fresh clone, with Node.js 22 or newer: `npm test`, then `npm run doctor`.
