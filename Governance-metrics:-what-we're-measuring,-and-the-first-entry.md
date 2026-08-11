Meridian Finance is a fictional mid-size lender. In March, its security architect tightened the rule governing payments over £10,000: being on the corporate network was no longer enough, approvers now needed a fresh identity check. The change was correctly written, versioned, and linked to the capability.

Here is what the decision records showed. The new rule took 41 minutes to reach half the estate and 19 days to reach one legacy payments service. And when it arrived, nothing changed: 13,400 payment approval decisions that month, zero denials, before and after the tightening, on every version. Everyone was on the corporate network, and everyone logs in each morning. The control was strengthened on paper and refused nothing in practice.

No audit catches this. The control is present, versioned, and in force. It has simply never distinguished one request from another. You can only see it by watching decisions move over time.

That is the argument behind the metrics deliverable, Phase 2 of GovOps. The industry is already good at levels: coverage percentages, pass rates, share of capabilities with an owner. Every governance tool produces them. What nothing produces is movement: whether things are getting worse, how fast, and whether last year's work changed anything. So the working rule we are proposing for what counts as a GovOps metric is this: **a metric requires at least two observation windows and reports the change between them.** Levels still appear, as the counts and breakdowns underneath each metric, never as the headline number. It is the same move DORA made for delivery: four measures with direction, not a maturity scorecard.

There is no standalone risk metric in the set, and that is a choice worth explaining. The ACC's risk-reward scoring (`risk-tier` × `business-impact`) ranks capabilities, and a ranking is a level, produced by the business tier. The operational metrics report which way the ranked capabilities are moving, and every figure is segmented by risk tier as a requirement. A zero-denial month on a low-risk capability is unremarkable. The same reading on a critical capability is the finding.

What is in the repo now, under `metrics/`:

- **The front matter**: the rule above for what counts as a metric, the design rules, what the framework deliberately cannot see, and what must be published alongside every figure.
- **The template**: sixteen fields every metric entry follows, including two that most metric catalogues skip: what the number does not support, and how it can be gamed.
- **The first complete entry, Denial Ratio Trend**: "Is the rule governing a capability refusing more or less than it was, and did anything we changed move it?" Zero denials on a critical capability with real volume is the signal it exists to surface. The Meridian story above is its worked example.

One decision from this week's discussion is already baked in. The architecture defines a three-valued decision (allow, deny, challenge), but deny-by-default engines such as Cedarling never return a challenge: a step-up flow records as a deny that says what to fix, then a fresh allow. So v1 counts outcomes as recorded, a deny is a deny, and the entry states the engine difference as a limitation, because the same user journey produces a different ratio depending on the engine's decision model. Counting challenges separately is parked until engines commonly return them.

Five decisions are open as issues on the repo, and they shape everything that follows: the test for what counts as a metric, the template, where the scope limits live, the first metric's name, and the minimum decision count below which a ratio is not published. Next entry in the pipeline is policy propagation time, the measure behind Meridian's 19-day delay, and the one that depends on something specific to this architecture: the policy store version travelling with every decision.

If you run authorization infrastructure and any of this matches or contradicts what you see in practice, that is the feedback the sub-group needs most. One issue per topic, discussion stays on the issue.

---

The pull request with the three files: https://github.com/GovOpsWG/GovOps/pull/14

The five open decisions:

- [What counts as a GovOps metric](https://github.com/GovOpsWG/GovOps/issues/9)
- [The sixteen-field template](https://github.com/GovOpsWG/GovOps/issues/10)
- [Where the scope limits live](https://github.com/GovOpsWG/GovOps/issues/11)
- [The first metric's name](https://github.com/GovOpsWG/GovOps/issues/12)
- [The minimum decision count below which a ratio is not published](https://github.com/GovOpsWG/GovOps/issues/13)
