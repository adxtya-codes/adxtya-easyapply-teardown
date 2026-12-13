# Six screens to send one application

An independent teardown of LinkedIn's Easy Apply, written from the applicant's side, with a clickable before/after prototype.

**Aditya Singh** · 13 December 2026 · [GitHub](https://github.com/adxtya-codes) · [Portfolio](https://adxtya.vercel.app)

Not affiliated with, endorsed by, or commissioned by LinkedIn. This is one applicant writing up one sitting of his own job search. No other person was interviewed, surveyed or observed.

---

## 1. The problem

Easy Apply is a decision tool wearing a form's clothes.

A job seeker's real question is not "which fields do I fill next". It is "is this worth my next four minutes". The current flow answers that question last, after the applicant has already paid for it: the eligibility requirement sits in the description, the "already applied" state sits behind the card, and the written answer sits on page five of six.

So the flow spends the applicant's attention on data entry and spends it before the information that would have changed their decision.

## 2. Who it hurts, and why it matters

**The early-career applicant.** I have zero years of full-time product experience and a freelance record. That puts me in the group that applies most and gets read least. Six screens per application is a tax that scales with volume, and volume is the only lever this group has. The cost is not the two minutes. It is the decision to stop applying at all.

**The recruiter.** Two kinds of applications arrive. Ones from people the posting excludes, who found out too late, and ones from people who fit but hit a free-text question at the end of a long form and wrote three lines. Both raise the cost of finding the good ones.

**The product.** Easy Apply's value to LinkedIn is completed applications: it is the supply side of the recruiter product and the signal that keeps applicants on-platform. A flow that optimises for collecting fields rather than for finishing is measuring the wrong step.

## 3. What I observed first-hand

On 13 December 2026 I searched for Product Manager roles with the remote filter on, from my own account, and started applying through Easy Apply. What I hit, in the order I hit it:

- **The results were mostly roles I could not get or had already tried.** The remote results were largely postings asking for 3+ years of experience, or postings I had already applied to. I learned both facts by opening the posting, not by reading the card.
- **Every Easy Apply I went through was a multi-step form.** The one I completed ran to six steps, most of them asking for details already sitting in my profile.
- **The job cards did not reliably change selection.** Clicking a card did not consistently switch the selected job, so I re-clicked before trusting that the Easy Apply button belonged to the posting I had just read.
- **One posting asked for a written answer on page five of six.** The question was "tell us about something you built". Nothing earlier in the flow said a written answer was coming, there was no draft saved if I went back, and there was no way to reuse an answer I had already written for a different posting.

That is the whole data set: one applicant, one account, one sitting, one job family. I am not going to dress it up as research. It is a set of things I watched happen to myself, and they are consistent enough with what other early-career applicants describe that they are worth writing down properly.

## 4. The three biggest friction points

### Friction 1: the form asks for what the product already knows

Six steps, most of them prefilled from my profile, all of them requiring a click through to the next one. The information value of step four is close to zero and the attention cost is not, because attention is what I have least of by the fourth application of the day. The flow treats "confirmed" and "known" as different things in the one place where the difference does not matter to anyone.

### Friction 2: the expensive facts are invisible at the moment of choice

Years required and "already applied" are both known to the system before I click anything, and neither is on the card. So the two facts that decide whether an application is worth starting are the two facts I get last. This is the expensive one. A hidden requirement does not cost me two minutes, it costs me the application I could have sent instead.

### Friction 3: the written answer arrives as a surprise at the end

The highest-effort field in the flow gets the least support: no warning that a written answer is required, no autosave, no reuse, no guidance on what a useful answer looks like, and no word limit until the box is in front of me. By the time it appears I have already spent the previous five screens, which is exactly the wrong moment to ask me to think.

The card-selection behaviour is a separate thing: a reliability bug, not a design decision. One session is not enough evidence to characterise it, so I have left it as an observation and not built a solution direction on top of it.

## 5. The opportunity

The interesting move is not "fewer form fields". It is to move the flow's centre of gravity from submission to decision:

1. **Answer the eligibility question on the card**, before the applicant invests.
2. **Collapse the known fields into one confirmation**, and spend the saved steps on the questions only this employer can ask.
3. **Treat the written answer as a first-class step**: announce it at the top, save it as it is typed, and let the applicant start from an answer they already wrote.

Details, costs and risks for each are in [docs/solution-directions.md](docs/solution-directions.md). What I would measure is in [docs/metrics-plan.md](docs/metrics-plan.md). What I would actually ship in two weeks is in [docs/decision-doc.md](docs/decision-doc.md).

## 6. What is in this repo

| Path | What it is |
| --- | --- |
| [docs/solution-directions.md](docs/solution-directions.md) | Three concrete directions, each with build cost and failure modes, plus a recommendation |
| [docs/metrics-plan.md](docs/metrics-plan.md) | Metrics, targets and the result that would make me reverse the decision |
| [docs/decision-doc.md](docs/decision-doc.md) | One page: what I would ship first with two weeks |
| [prototype/](prototype/) | Clickable prototype of the recommended redesign, current flow beside proposed flow |

## 7. Running the prototype

It is plain HTML, CSS and JavaScript. No build step, no dependencies, no API keys.

```bash
cd prototype
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Use the arrow buttons or the step dots to move through the six moments of the flow; both panes stay in step so the same moment is compared side by side.

![The prototype at moment 1: search results, current beside proposed](prototype/preview.png)

## 8. Limits of this teardown

- **n = 1.** One account, one sitting, one job family (product management), one filter (remote), one day. I did not run a diary study and I am not going to imply one.
- **No internal data.** I have no access to LinkedIn's analytics, ATS integrations or research. Every number in the docs is labelled as a target or a hypothesis, and the metrics plan says which ones need a baseline before they mean anything.
- **The prototype is a re-creation.** It is drawn from memory of the flow, not a screenshot, and it is not LinkedIn's visual design. It is there to make an argument, not to be a pixel reference.
- **The requirement data may be structured internally.** I can only see what the interface shows me. If the posting's years-of-experience requirement is already a structured field, direction A is a UI project rather than a data project, and it gets cheaper than the estimate below.
