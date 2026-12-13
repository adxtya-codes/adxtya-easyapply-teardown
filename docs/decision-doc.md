# If I had two weeks

One page. The short version: I would ship the preflight and the written-answer support, behind a flag, on one surface, and I would not touch the six-step form.

## Scope

One surface: the remote, early-career search for product roles. One audience: applicants with a saved profile and at least one prior application. Everything else stays on the current flow and acts as the control.

## Week 1: the preflight (direction A)

- Card-level facts for that surface only: years required versus the applicant's years, already applied and when, screening question count, whether a written answer is required.
- Read-only. Nothing hidden, nothing down-ranked, no change to the results order. A "show me anyway" affordance on every labelled card.
- The first version reads the posting text; where the parser is unsure, the card says nothing rather than guessing. A blank label is better than a wrong one.
- Instrument the funnel on day one: card impression, card click, Easy Apply start, step index per step, submit, abandon.

**Definition of done:** a labelled card renders on at least 80% of the surface's postings with no visible wrong labels in a manual sample of 50, and the funnel events are queryable.

## Week 2: the written answer (direction C)

- Announce the written answer on the preflight and again at the top of the flow, before the first screen, with the word limit and an estimated time.
- Autosave every change, with a visible "saved" state, and a draft that survives going back.
- One reuse path: start from a previous answer, forced into an edit state, with the posting's own prompt shown above it.
- Ship behind the flag at a small share of the surface and hold the rest as control.

**Definition of done:** a control-versus-treatment read on completion rate for postings with a written answer, plus the guardrails from [metrics-plan.md](metrics-plan.md), even if the sample is small and the answer is "not enough data yet, extend the flag".

## Explicitly not in the two weeks

- **The single review screen (direction B).** It is the largest change, it carries the legal attestation and ATS field-mapping surface, and two weeks is not enough to do it without risking an employer's required flow. Shipping it half-done is worse than not shipping it.
- **Any change to ranking or filtering.** Hiding postings is a different product decision with a much higher cost of being wrong, and it needs the requirement data to be trustworthy first.
- **Any recruiter-side surface.** The teardown is about the applicant's side of the flow, and I have no first-hand evidence about the recruiter's.

## What would make me stop

- "Show me anyway" clicked on more than 20% of labelled cards: the requirement data is wrong and the label is doing more harm than good.
- Completion up but reply rate flat or down: the change bought speed with quality, and the reuse path is the likely cause. Revert it, keep the announcement and autosave.
- Last-screen abandonment unchanged after autosave: the essay was never the reason people left, and the next question is the drop between search results and the first Easy Apply click.

## The one-line case for this order

The cheapest change that changes a decision goes first; the biggest change that changes a layout goes last.
