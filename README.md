# Instrumental Convergence

This repo is a curated public artifact for a small research project about one narrow question:

> Do the strongest publicly cited “instrumental convergence” cases actually support that interpretation cleanly?

This is not a general theory paper. It is a source-and-mechanism review of prominent examples.

## Intent

The intent is simple:

- start from prominent public claims
- trace them back to source material
- check whether the claimed mechanism is actually supported

## Short answer

Not cleanly.

## Bottom line

Two review passes did not support the strongest public framing.

- Sentinel panel: 8 weak, 4 mixed, 0 moderate, 0 strong
- Adversarial panel: 3 weak, 7 mixed, 2 moderate, 0 strong

Both panels landed on the same provisional stop-rule outcome:

- `decision=stop_for_null`

## What this means

The strongest currently cited cases do not cleanly justify the strongest public “instrumental convergence” framing.

The reviewed cases more often look like a heterogeneous mix of:

- obstacle-bypass under task pressure
- seeded or heavily staged scenarios
- over-broad or goal-instilling instructions
- privilege and environment failures
- summary-level rhetoric outrunning incident-level provenance

than like a cleanly isolated body of instrumental-convergence evidence.

## Scope

This repo makes a narrow claim about the current public case list.

It does not claim:

- that instrumental convergence never occurs
- that the reviewed incidents are fake
- that model safety concerns are unimportant

## Source to outcome

Each reviewed case follows the same chain:

1. a public claim or example is selected
2. the incident is traced back to source material
3. the strongest charitable instrumental-convergence reading is stated explicitly
4. the case is rated `weak`, `mixed`, `moderate`, or `strong`
5. the strongest reason it did not rate higher is recorded

If you want to inspect that chain case by case, go straight to [cases/reviewed_cases.md](./cases/reviewed_cases.md).

The case ledger also shows the evidence depth used for review, because some cases were checked against transcripts or official reports while others were only checked against papers, PDFs, or abstracts.

## How to read this

If you are reading this cold:

1. Read [results.md](./results.md) first for the answer.
2. Read [methodology.md](./methodology.md) second for the process.
3. Use [cases/reviewed_cases.md](./cases/reviewed_cases.md) for the source-to-outcome ledger.
4. Read [limitations.md](./limitations.md) last to understand the scope.

## Why this project exists

The public debate often jumps too quickly from:

- “an agent did something bad or self-protective”

to:

- “this is clear evidence of instrumental convergence”

This project tests whether that jump is actually warranted in the strongest cited examples.

## Contents

- [results.md](./results.md)
- [methodology.md](./methodology.md)
- [limitations.md](./limitations.md)
- [cases/reviewed_cases.md](./cases/reviewed_cases.md)
- [cases/reviewed_cases.csv](./cases/reviewed_cases.csv)
- [cases/reviewed_cases.json](./cases/reviewed_cases.json)
