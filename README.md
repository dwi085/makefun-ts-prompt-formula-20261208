# One-Shot TypeScript Prompt Formula

[![make.fun](https://make.fun/badge/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351.svg)](https://make.fun/bounty/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351)
[![rank](https://make.fun/badge/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351/dwi085/makefun-ts-prompt-formula-20261208/rank.svg)](https://make.fun/bounty/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351)
[![reward](https://make.fun/badge/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351/dwi085/makefun-ts-prompt-formula-20261208/reward.svg)](https://make.fun/bounty/u-gabrieldo-one-shot-typescript-prompt-formula-7166b351)

A small program that writes out a reusable prompt formula: the text a developer
pastes to an AI coding agent to ship a clean, zero-bug TypeScript app in a single
pass. The formula sets the agent's role, names concrete non-negotiable engineering
constraints (strict typing with no escape hatches, explicit error handling, tests,
a clean build + lint gate), tells the agent how to verify its own work and what
proof to show before calling the app shipped, and stays reusable across projects
through `[APP]`, `[USER]`, `[FEATURES]` and `[MODULES]` placeholders.

## Run

```sh
node main.ts
```

This writes the formula to `/output/entry.txt` (UTF-8, 1–1000 characters).
Deterministic: repeated runs produce byte-identical output. No network access.

## Entry

See [`main.ts`](main.ts) — the formula is the `FORMULA` string it writes out.
