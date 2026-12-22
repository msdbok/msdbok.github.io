---
parent: Teams
title: Team Roles
nav_order: 4
layout: default
---

# Team Roles

A **team-role model** names the contributions a team needs and claims that a team works better when
each one is covered. Two models are widely taught: Belbin's team roles, which describe how people
behave in a team {% cite aritzeta2007belbin %}, and Adizes's PAEI, which describes the functions a
team must perform {% cite adizes1976mismanagement %}.

## 1. Belbin: how people behave in a team

Belbin built his model from nine years of observing management teams in a business exercise. The
1981 version had eight roles, and a ninth was added in 1993 {% cite aritzeta2007belbin %}. The nine
are Plant, Resource Investigator, Co-ordinator, Shaper, Monitor Evaluator, Team Worker, Implementer,
Completer-Finisher and Specialist. Each person fills in a Self-Perception Inventory and gets a
profile of their strongest roles.

The model's central hypothesis is **balance**: a team in which every role is covered by someone
should outperform one that is short of some roles and overloaded with others. That claim is what
managers use the model for, and it is also the claim with the weakest support (see below).

## 2. PAEI: the functions a team must cover

Adizes argued that managing any unit takes four roles: **P**roducing results, **A**dministering
(scheduling, coordinating and controlling), **E**ntrepreneuring (changing goals and direction), and
**I**ntegrating individual efforts into a team effort {% cite adizes1976mismanagement %}. Nobody is
strong in all four:

> "So it is highly improbable that an individual will have all the qualities that enable him to
> excel in all four roles." {% cite adizes1976mismanagement %}

When a manager performs only one role, Adizes predicts a recognisable failure: the **loner** who
does all the work himself (P), the **bureaucrat** (A), the **crisis maker** (E) and the
**superfollower**, who backs whatever plan most people will accept and has no ideas of his own (I). His remedy is a *complementary
team*, not a better individual.

PAEI is most useful as a checklist of functions, not as a label for people. In one survey,
practitioners placed E with the Product Owner {% cite kolesnikova2021scrum %}. A student
contribution adds that much of A now sits in the Definition of Done and the CI pipeline rather than
in any person (see Acknowledgments).

## 3. Example: one driver per team

Henry and Stevens formed eight three-person teams of senior software-engineering students from
their Belbin profiles {% cite henry1999belbin %}. Three teams had exactly one Shaper, the role that
drives the team towards decisions. The other five had several Shapers or none. Nobody was told about
the roles, and nobody was appointed leader. Over four programming problems, the teams with one
Shaper reached a correct solution in 77 minutes on average, against 102 minutes for the rest: about
a quarter faster.

The practical lesson is narrow but usable. In a small team, check that one person drives the work
to decisions. Two drivers compete, and a team with none drifts.

## 4. When to use them, and when not

Use either model as **vocabulary**. In a retrospective, ask which contribution is missing: who
pushes for a decision, who checks the work, who finishes it, who keeps the team together. If the
missing function is A, the fix may be a rule in the pipeline rather than a new person.

Do **not** use either model to hire, to select team members or to predict performance. When
Batenburg and colleagues tested Belbin's balance claim on 24 student teams, role diversity was
unrelated to either the grade or the financial result {% cite batenburg2013belbin %}.

## How solid is this?

- **Belbin's instrument** has adequate convergent validity, but several roles cannot be told apart.
  A review of 43 studies found strong overlaps, for example between Plant and Implementer
  {% cite aritzeta2007belbin %}.
- **Balance and performance**: the results are mixed. Some management-team studies found support,
  others found none, and the clearest recent test found no relationship
  {% cite aritzeta2007belbin batenburg2013belbin %}. The only software evidence here is one small
  student experiment {% cite henry1999belbin %}.
- **PAEI** is a consultant's model built from observation and interviews. Adizes himself listed
  validating the styles as research still to be done {% cite adizes1976mismanagement %}. A recent study used his
  questionnaire without validating it {% cite kordova2025softlogic %}. The best independent study
  is a single correlational survey of 150 civil servants {% cite shaimerdenova2025paei %}. No study
  links PAEI to software team outcomes.

---

### Acknowledgments

This page builds on a literature contribution by Danil Nikitin, MSD student, Fall 2026, who
compared PAEI with Belbin and appraised the evidence behind PAEI. His original note is in
[Materials](../../material/contrib_paei.md).

### References

{% bibliography --cited %}

---

{: .highlight }
**Disclaimer:** AI is used for text summarization, polishing and explaining. Authors have verified all facts and claims. In case of an error, feel free to file an issue.
