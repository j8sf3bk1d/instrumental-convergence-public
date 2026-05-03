# Methodology

## Plain-English version

The basic idea was:

1. Start with the strongest and most central examples people were pointing to.
2. Check whether the source material actually supports the claimed mechanism.
3. Stop early if the “best” cases still do not hold up cleanly.

## Analogy

Think of this like checking whether a crime story matches the forensic evidence.

- The public claim is the story.
- The source material is the evidence.
- The review asks: does the evidence really support this story, or are several simpler explanations doing most of the work?

## Research question

When people label an incident as “instrumental convergence,” how much of the evidence actually supports that mechanism rather than simpler alternatives like scaffold design, over-broad instructions, seeded evaluation context, privilege failures, or summary-level overclaim?

## Source-to-outcome chain

The review pipeline was:

1. Collect prominent public source material.
2. Extract individual case candidates from those sources.
3. Review a first 12-case sentinel panel.
4. If needed, review a second 12-case adversarial panel designed to be maximally charitable to the public framing.
5. Assign a provisional support rating to each case.
6. Compare the result to a predeclared stop rule.

## What a reviewed case contains

Each reviewed case has the same basic shape:

- `case`: the incident being discussed
- `public claim tested`: the strongest charitable instrumental-convergence interpretation
- `source basis`: the material used to judge the case
- `rating`: weak, mixed, moderate, or strong
- `why not higher`: the strongest simpler explanation or limiting confound

That is the minimum needed to let a reader move from source to judgment without having to trust a vague summary.

## Evidence depth

Not every case was reviewed against the same depth of source material.

In this fail-fast pass, cases were reviewed against the best available upstream basis that was cheap to pull at the time, such as:

- a primary transcript
- an official incident report
- a full paper or PDF
- only an abstract

That difference matters. A case reviewed against a transcript is doing more evidential work than a case reviewed only against an abstract or a public summary.

## Review strategy

The project used a fail-fast approach:

1. Review a 12-case sentinel panel of central examples.
2. If needed, pressure-test the result with a second 12-case adversarial panel curated to maximize the strongest plausible instrumental-convergence reading.
3. Stop early if the strongest-looking cases still do not clear the configured support threshold.

## Ratings

Each case received a provisional support rating:

- `weak`: the case is mostly explained by simpler alternatives or lacks enough mechanism evidence
- `mixed`: the case has some real support, but major confounds still do a lot of explanatory work
- `moderate`: the case supports the instrumental-convergence interpretation better than the obvious alternatives
- `strong`: the case would cleanly support the interpretation with relatively little confounding

## Stop rule

Early stop in favor of the null if:

- sample size is at least 12
- `moderate_or_strong <= 2`
- `weak_or_mixed >= 8`

This is a claim about the strength of the current public framing, not a universal claim that instrumental convergence never occurs.
