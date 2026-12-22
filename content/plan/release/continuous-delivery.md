---
parent: Release planning
title: Continuous delivery and release cadence
nav_order: 4
layout: default
---

# Continuous delivery and release cadence

**Continuous delivery** keeps software in a releasable state at all times, so that putting a change
into production becomes a business decision rather than an engineering event
{% cite laukkanen2017cd shahin2017continuous %}. For release planning it splits one date into three:
when code is built, when it is deployed, and when users can see it.

## 1. Three practices, three decisions

The terms are often used as synonyms. They are not. **Continuous integration** merges every
developer's work into a shared line many times a day. **Continuous delivery** keeps that line
*"always at production-ready state"* and leaves deployment to the business: it is *"a pull-based
approach for which a business decides what and when to deploy"*. **Continuous deployment** goes a step further and pushes every change that passes
the pipeline into production automatically {% cite shahin2017continuous %}.

Rubin's fastest release cadence, in which teams *"release each feature as it is completed"*, is
*"a practice often referred to as continuous deployment (or continuous delivery)"*
{% cite rubin_essential_2012 %}.
The later literature holds the two apart. Being releasable is not the same as releasing:
*"one can keep software releasable all the time but still perform the actual releases more
seldom"* {% cite laukkanen2017cd %}.

## 2. Deployed is not released: feature toggles

Neither practice decides when **users** see a feature. A **feature toggle** does. It is a condition
in the code that switches a feature on or off without a new deployment. The practice built on it is
**dark launching**, in which *"code is incrementally deployed into production but remains invisible
to users"* {% cite mahdavihezaveh2021toggles %}. The feature can then be opened to a pilot group,
then to everyone, by changing a setting.

For a release plan this adds a lever. A timebox still fixes the date and lets scope move. With
toggles, a plan can fix the date, fix what reaches production, and still move what reaches users.

## 3. Example: a dashboard behind a toggle

A learning platform promises schools an examination dashboard by 1 March. In a classic plan the team
ships the dashboard by that date or drops it from the release.

With continuous delivery the team deploys the dashboard behind a toggle in February. It is switched
on for twelve pilot teachers on 1 March, which meets the commitment. Their feedback adds two small
fixes, and the toggle opens to all schools on 22 March, once teacher training is done. The plan also
carries one extra task: removing the toggle in April.

## 4. When it helps, and what it costs

Separating deployment from release helps when:

- a date is fixed but the business wants to expose a feature gradually, or to a pilot group first;
- revenue or value depends on when users get the feature, since that is the date a cost-of-delay or
  net-present-value argument should use;
- a team wants small, frequent deployments without frequent changes for users.

It costs work, and the plan has to pay for it. Keeping software releasable is an engineering state
that must be built and held: a review of the literature catalogued *"40 problems, 28 causal
relationships and 29 solutions"* in adopting continuous delivery {% cite laukkanen2017cd %}. Toggles
add their own cost. Of 17 practices in four categories, clean-up is *"the least used"*, and toggles
left in place *"can turn into technical debt"* {% cite mahdavihezaveh2021toggles %}. A plan that
uses toggles schedules their removal as real work.

## How solid is this?

- **Where it comes from.** The definitions come from two refereed systematic reviews, of 69 papers
  and of 293 screened articles. The toggle practices come from 99 practitioner artefacts, 10 papers
  and a 20-response survey: what practitioners say they do, not measured outcomes.
- **What is thin.** No source here shows that continuous delivery improves predictability or quality.
  Release problems are the least-reported theme in the adoption literature, found in one article.
- **What we do not hold.** Humble and Farley's *Continuous Delivery* (2010), the origin of the
  distinction, and Rahman et al.'s Google Chrome toggle study are not in this bibliography.

---

### Acknowledgments

This page builds on a literature contribution by Joshua Abu, MSD student, Fall 2026, who found and
appraised its sources. His original note is in
[Materials](../../material/contrib_cd.html).

### References

{% bibliography --cited %}

---

{: .highlight }
**Disclaimer:** AI is used for text summarization, polishing and explaining. Authors have verified all facts and claims. In case of an error, feel free to file an issue.
