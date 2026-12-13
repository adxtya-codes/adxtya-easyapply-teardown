# Metrics plan

I do not have LinkedIn's baseline numbers, so this document does not pretend to. Every target below is a **hypothesis** with the direction I expect and a threshold I would treat as evidence against the change. Before any of them mean anything, the first week of work is instrumenting the current flow: step-level events, application id, posting id, applicant profile state at start, and whether a written answer was required.

The event I would add first, and the one I suspect does not exist in a usable form today: `application_step_abandoned` with the step index, so the flow can be read as a funnel rather than as a start count and a submit count.

## Primary metrics

| # | Metric | Definition | Why it matters | Target (hypothesis) | What would make me reverse |
| --- | --- | --- | --- | --- | --- |
| 1 | Completion rate on postings with a written answer | Applications submitted ÷ Easy Apply flows started, for postings requiring ≥1 free-text answer | This is the flow's worst moment. If a change does not move this, it did not fix the thing I hit | +15 percentage points, relative | Recruiter-side reply rate for the same applications falls. Volume bought by degrading quality is a loss |
| 2 | Median time from Easy Apply click to submit, repeat applicants | p50 wall-clock, applicant with a saved profile and ≥1 prior application | The six-screen tax, measured directly | −40% | Submitted applications per applicant per day rises more than 3x with no rise in reply rate (spam signal) |
| 3 | Last-screen abandonment | Share of flows abandoned on the final step before submit | Distinguishes "did not start" from "got to the end and gave up" | halve | Abandonment simply moves to the new review screen: no net gain, just a different step index |
| 4 | Mismatch applications | Submitted applications where the posting's stated years requirement exceeds the applicant's years by 3 or more | The cost of a hidden requirement, counted | −30% | "Show me anyway" is clicked on more than 20% of labelled cards, which means the requirement data is wrong and the label is doing harm |

## Secondary metrics

| Metric | Definition | Target (hypothesis) | Note |
| --- | --- | --- | --- |
| Answer effort | Median words in required written answers | +25% | A proxy. More words is not more useful, so it never stands alone |
| Reuse with edit | Share of reused answers edited before submit | ≥40% | If reuse happens with no edits, the answer bank is producing generic answers |
| Time to first keystroke on a written answer | Median seconds between the question rendering and the first character typed | −30% | Measures whether the guidance helps people start, not just finish |

## Guardrails (if these move the wrong way, stop)

- **Per-posting report rate** for "spam" or "not a fit". Target: flat. A rise here means the change made the recruiter's inbox worse, whatever completion did.
- **Applications per applicant per day**, 95th percentile. Target: no more than a 2x rise. The flow should get faster, not become a volume tool.
- **Reply rate on applications**, where measurable through employer feedback or ATS signals. Target: flat or better. This is the honest test of whether faster applications are still good applications.

## How I would read it

Two weeks of control versus treatment on one surface, with the flag at a small share so the read is honest. The decision rule up front, written before the data arrives:

- Completion up **and** guardrails flat: keep it, widen to the rest of the surface.
- Completion up **and** reply rate or report rate worse: revert the part that caused it (most likely reuse in direction C) and keep the announcement and autosave.
- Completion flat: the friction I experienced is not where the losses are, and the next investigation is the drop between search results and the first Easy Apply click, which this plan does not cover.

## What this plan cannot tell you

It measures the flow, not the market. A faster application that reaches a recruiter who was never going to hire an early-career applicant is still a rejection, and no metric here will show that. That is why the mismatch metric (#4) sits in the primary list: the honest goal is fewer wasted applications, not more sent ones.
