# Three ways to fix Easy Apply, and what each one costs

Each direction below answers the same question: what is the smallest change that stops an applicant paying for a decision they should have been given first? Costs are engineering estimates for a team that already owns the flow, not for a stranger with the API. They are ranges, not promises, and I have labelled the assumptions.

---

## A. Preflight on the card: "can I even apply, and what will it ask?"

**What it is.** Put four facts on the job card, next to the Easy Apply pill:

- the years of experience the posting asks for, against the years on the applicant's profile
- whether they have already applied to this posting, and when
- how many screening questions this employer asks
- whether a written answer is required, and an estimated time to finish

Nothing is hidden. The card gains a line, not a filter.

**What it costs to build.** Low to medium, and it splits into two very different projects depending on one unknown. If the requirement is already a structured field on the posting, this is a UI and rules project: days to a week for the card, plus a design review. If it is free text in the description, it becomes a parsing and data-quality project with a "we are not sure" state for every posting the parser cannot read, which is weeks and never quite finished.

My assumption, stated plainly because I cannot see behind the interface: the years requirement is at best semi-structured, because I have never seen it shown as a field. If that assumption is wrong, this direction gets much cheaper and moves to the top of the list on cost alone.

**What could go wrong.**

- *Wrong data hides a real opportunity.* This is the failure that matters. A qualified applicant who never sees a posting is worse off than one who wastes two minutes. Mitigation: never hide or down-rank in v1, only label, and always offer "show me anyway".
- *"Already applied" goes stale or duplicates.* The same job gets reposted by the employer and re-listed by agencies under different ids, so a naive check misses it and the badge becomes noise the applicant learns to ignore. Mitigation: match on company plus title plus location with a time window, and accept false negatives over false positives.
- *The label becomes a filter in practice.* Once a card says "3+ years required", applicants stop clicking it, which is the point, but it also means the label is now load-bearing for the employer's pipeline. Get it wrong and the employer loses candidates who would have been fine.

---

## B. One review screen instead of six pages

**What it is.** Collapse the multi-step form into a single screen: every answer prefilled, editable in place, each group labelled with where it came from ("from your profile" / "this employer asks"), one submit button. The multi-step flow stays as a fallback for first-time applicants and postings with many custom questions.

**What it costs to build.** High. This is the direction that looks like a layout change and is actually a change to the application state machine: per-employer field mapping, validation, knockout questions, and the legal attestations (work authorization, EEO, background-check consent) that employers require in a specific order and with specific wording. It also touches the ATS integrations, because some of them expect fields one at a time and some of them expect the applicant to have seen a specific screen.

**What could go wrong.**

- *Compliance surface.* Reordering or merging attestation screens can break an employer's required flow, and that is a legal problem, not a UX one. Mitigation: keep employer-required attestations as their own final step and collapse only the profile-derived fields.
- *A long page makes silent mistakes easier.* Six screens force a pause per screen. One screen invites "submit" with a wrong phone number. Mitigation: a compact summary block at the top of what will be sent, and inline "changed from profile" markers.
- *Accessibility and mobile.* A dense single page is harder to navigate with a screen reader and worse on a small screen than a stepped flow. Mitigation: keep the steps as an optional mode and default to it on small viewports.

---

## C. Question-first applications

**What it is.** Announce required written answers at the top of the flow, not on page five. Then support the answer: autosave on every change, a draft that survives going back, an answer bank the applicant can start from and must edit for this posting, and guidance on what a useful answer covers plus the word limit before typing.

**What it costs to build.** Medium. Autosave and draft storage are well-trodden. The answer bank needs per-posting prompt-specific editing, a clear "this is a draft, edit before sending" state, and privacy and retention rules for stored applicant free text. The guidance copy is cheap; getting it right without turning it into a template that produces identical answers is the work.

**What could go wrong.**

- *It industrialises generic answers.* Make reuse too easy and the recruiter inbox fills with the same three paragraphs, which is worse for the applicant than a blank box because it gets them rejected faster. Mitigation: force an edit before reuse, tailor the guidance to the posting's prompt, and measure recruiter-side answer usefulness, not just completion.
- *Stored free text is a privacy liability.* Answers can contain personal detail the applicant did not intend to keep on file. Mitigation: visible draft controls, a delete-my-drafts path, and a retention window.
- *It rewards the wrong behaviour.* If completion is the only metric, this direction looks great while making the recruiter experience worse. The guardrail has to be built at the same time as the feature, not after.

---

## Recommendation

**Ship A and C first. Treat B as a separate, later project.**

A stops applications that were never going to be read. C protects the applications that were real. Between them they cover both failure modes I actually experienced: paying attention for nothing, and losing an application to a question I was not warned about.

B is the biggest build, carries the most compliance surface, and removes the least uncertainty. The six screens are annoying, but they are not what cost me applications. The hidden requirement and the surprise essay are. If the team only has room for one change this quarter, B is the one that looks most like progress and moves the outcome least.

**If I could only ship one: A.** It is the cheapest, it changes the decision rather than the form, and it is measurable within a week of launch because the card is upstream of everything else.

**What would change my mind on the order.** If the years requirement turns out to be free text and the parser cannot be trusted to within a few percent, A's cost estimate collapses and C becomes the better first move: autosave and announcement do not depend on any data-quality work.
