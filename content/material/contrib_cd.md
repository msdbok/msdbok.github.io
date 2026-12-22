---
parent: Student Contributions
title: "Continuous delivery and release planning (J. Abu)"
nav_order: 1
layout: default
page_type: contribution   # a student's original note, published as written
---

# Continuous delivery and release planning

*A contribution to Gap 4 of the MSD release-planning literature review.*
Joshua Abu · MSD student, Innopolis University · 8 December 2026

{: .note }
**About this page.** This is a student's literature contribution, published as submitted apart from
layout. The teaching content drawn from it is on the handbook page
[Continuous delivery and release cadence](../plan/release/continuous-delivery.html). References such
as “§4.1.1 of the review” point to the course's internal release-planning literature review;
§1–§8 are this note's own sections. **Editor's check, 22 December 2026:** every DOI resolves as
cited, and the quotations from Shahin et al., Laukkanen et al., Mahdavi-Hezaveh et al. and Rubin
were re-verified against the source texts. Three slips were found. The Laukkanen sentence
“Release problems (see Table 10) cause trouble when the software is released”, recorded in §6 as
absent, is in the paper (§4.1.5). The publisher's version of Laukkanen et al. has 25 pages, not 52.
For Rodríguez et al., the reference list says only the abstract was read, while §3.4 says the full
manuscript was.

## 1. What this adds

Step 1 of the review’s protocol (§7.3) asks what a new source adds
before anything else is written. Gap 4 states the omission precisely:
“Rubin names ‘a release per feature’ as a cadence, but no source in the
corpus studies continuous deployment, feature toggles or release
engineering, where ‘release’ and ‘deployment’ separate.” The
contribution it asks for is “a source that defines that distinction and
says what it does to release planning”.

The corpus already contains the cadence. Section 4.1.1 reports that
Rubin names three of them, the third being “after every feature
(continuous deployment)”. That parenthesis is where the gap bites: it
equates a release cadence with a deployment practice, and the
continuous-delivery literature holds them apart. This contribution
supplies the sources that do so.

Four refereed sources are added. Together they establish three things
the corpus cannot currently state:

- the three continuous practices are distinct, and what separates
  delivery from deployment is a business decision, not a technical
  capability (Shahin, Babar and Zhu 2017);

- keeping software releasable is not the same as releasing it, so
  release frequency is a choice taken after the pipeline is built
  (Laukkanen, Itkonen and Lassenius 2017);

- there is a named mechanism - dark launching, implemented with feature
  toggles - by which code is deployed to production and stays invisible
  to users, and it carries a maintenance cost that belongs in the plan
  (Mahdavi-Hezaveh, Dremann and Williams 2021);

- and the evidence base for continuous deployment’s claimed benefits is
  young, which limits how strongly any of this may be taught (Rodríguez
  et al. 2017).

**In one sentence.** Continuous delivery separates technical readiness
from the business decision to expose functionality, so a release plan
can schedule deployment and user exposure independently - provided it
also carries the cost of the mechanism that holds them apart.

> **Verdict against the course material:** *extends*, with one
> correction. The correction is the parenthesis in §4.1.1; the extension is a third planning variable, described in §5
below.

## 2. Method

This follows §7.3 of the review, at the scale one student can run. The
deviations are listed honestly at the end of this section.

**Search and identification (steps 2–3).**

Google Scholar first, then arXiv, then the publishers’ own records.
Every item was resolved to a DOI, venue, volume and pages; the resolved
records are in the references. Where a manuscript and a published
version both exist, the published version is cited and the version
actually read is named, following the review’s own treatment of
Svahnberg et al. and Jalote et al.

**Reading and conversion (step 4).**

All four new sources were read in full, in the PDFs themselves. Gate 3
identifies each from page 1: Laukkanen et al. is the publisher’s version
(52 pp., CC BY); Shahin et al. carries the “IEEE Access, 2017” citation
header and is the accepted version (32 pp.); Mahdavi-Hezaveh et al.
opens “Noname manuscript No. (will be inserted by the editor)” and is
therefore the authors’ manuscript of the Empirical Software Engineering
paper (36 pp.); Rodríguez et al. is the authors’ manuscript of the
Journal of Systems and Software paper (33 pp.). The two manuscripts are
cited to their journals and quoted by section, not by page, following
the review’s treatment of Svahnberg et al. and Jalote et al. Two sources
remain unobtained: Rahman et al. (§3.5), recorded as a lead, and Humble
and Farley (§3.6), cited through the sources that cite it. Sources
already in the corpus - Rubin (2012) above all - were read in the copies
supplied with the review package.

**Tiering (step 5).**

Three sources are classified FULL, because each says something the
corpus does not say; two are cards; and one, Rahman et al. (2016), is
retained as a lead that is not used as evidence, for the reason given in §3.5. Six sources in all.

**The three gates (step 7).**

Every quotation below was checked against the converted text of the
source PDF on 8 December 2026, by comparing overlapping four-word
sequences: verified at 90% overlap or more, partial at 60–90%, not found
below 60%. Every number was then searched for using the claim’s own
vocabulary, and page 1 was read for document type.

Twenty-six quotations were checked this way on 8 December 2026.
Seventeen verified outright and nine were confirmed by fragment, the
procedure §2.7 of the review prescribes. The fragment cases have two
causes, both in the conversion rather than in the sources: Shahin et al.
and Rodríguez et al. are two-column papers whose sentences interleave
with the facing column when a page is read straight across, so their
pages were re-read column by column; and the Mahdavi-Hezaveh and
Rodríguez conversions lose word spacing in places, so comparison was
repeated with all spacing stripped. No quotation now in this document
failed both tests.

The same check was then run over every quoted span in this finished
document, against all six sources - the four new papers, the corpus copy
of Rubin, and the review itself. Everything attributed to a source
matches it. The only quoted strings that do not are the replacement
wording proposed in §4, which is ours and not a quotation, and the two
erroneous claims quarantined in §6.

The gates did what they are for. One quotation turned out not to exist
in its source and was removed; one number was wrong and stays corrected;
one claim struck from an earlier draft was restored once the full text
could be read; and one quotation of the review itself had lost a space
in conversion, turning “worth less” into “worthless” and inverting the
sense. All four are in §6.

**Deviations, stated plainly.**

- Single reviewer, no screening log, no inter-rater agreement - the same
  limitation the parent review declares in §2.11.

- Humble and Farley (2010) is the origin of the distinction but is a
  commercial book that could not be obtained. It is cited through the
  sources that cite it, and labelled as such, rather than quoted.

## 3. The sources

### 3.1 Shahin, Babar and Zhu (2017): FULL

{% cite shahin2017continuous %} · Read: authors’ manuscript, arXiv:1703.07019; cited to IEEE Access. Themes: T7 releases and cadence; terminology. Verdict: extends; corrects §4.1.1 of the review.

**Concepts.**

The paper separates three practices that the corpus currently treats as
one family. Continuous integration is the practice “in which members of
a team integrate and merge development work (e.g., code) frequently, for
example multiple times per day”. Continuous delivery is “aimed at
ensuring an application is always at production-ready state after
successfully passing automated tests and quality checks”.

Continuous deployment “goes a step further and automatically and
continuously deploys the application to production or customer
environments”.

**Findings.**

- The line between delivery and deployment is organisational, not
  technical: “What differentiates continuous deployment from continuous
  delivery is a production environment (i.e., actual customers)”.
  (finding / qualitative / Introduction)

- The decision that automation removes is the deployment decision, not
  the release decision: delivery is “a pull-based approach for which a
  business decides what and when to deploy”, deployment a push-based
  one. (finding / qualitative / Introduction)

- Scope: 69 papers, published between 2004 and 1 June 2016. (count / 69
  / abstract)

**Use cases and examples.**

The review is secondary; its examples are the 69 primary studies it
classifies, and none is reported here as the authors’ own.

**Guidance.**

For a manager the practical content is a question to ask of any team
claiming to “release continuously”: is the pipeline pushing every
passing change into production, or is it holding changes in a deployable
state while someone decides to push them? The first is continuous
deployment and removes the deployment decision; the second is continuous
delivery and keeps it. Neither answer settles when users see the change,
which is a third question and the subject of §3.3. The paper does not
claim either is better.

**Quotes.**

> *“What differentiates continuous deployment from continuous delivery
> is a production environment (i.e., actual customers).”*
>
> Shahin, Babar and Zhu 2017, Introduction. Verified against the arXiv
> manuscript text, 8 December 2026. Fit for a slide.
>
> *“CDE practice is a pull-based approach for which a business decides
> what and when to deploy.”* Same source and section; verified 8
> December 2026. States the concept: under continuous delivery the
> deployment decision stays with the business.

**Use.**

Serves RQ1. It is the source that lets §4.1.1 stop treating “release
after every feature” and “continuous deployment” as the same thing.
Pairs with Rubin 2012, which names the cadence but not the practice.

**How solid is this?**

Refereed systematic review in IEEE Access, a journal with open peer
review and a high acceptance rate; evidence type is secondary synthesis,
not primary study. It can support definitions and the state of the literature to mid-2016. It cannot support any claim that continuous
practices improve outcomes. The version read is the authors’ manuscript,
so it is quoted by section, not by page.

### 3.2 Laukkanen, Itkonen and Lassenius (2017): FULL

{% cite laukkanen2017cd %} · Read: publisher’s version, CC BY. Themes: T7 releases and cadence; adoption cost. Verdict: extends.

**Concepts.**

Continuous delivery is defined as “a software development discipline in
which software is always kept releasable”, and in §2.2 as “a software
development discipline in which software can be released to production
at any time”. The decisive sentence for this contribution separates the
capability from its exercise: “one can keep software releasable all the
time but still perform the actual releases more seldom”.

**Findings.**

- Totals: “We identified a total of 40 problems, 28 causal relationships
  and 29 solutions related to adoption of continuous delivery.” (counts
  / 40, 28, 29 / abstract)

- The problems are synthesised into seven themes - build design, system
  design, integration, testing, release, human and organizational, and
  resource. (classification / 7 themes / abstract)

- Release is the thinnest of them: “build design and release problems
  were discussed in two cases only”, and “Most of the release problems
  were discussed only in one case”. (count / 1 case / §4.1)

**Use cases and examples.**

The primary studies are the examples; the authors report problems
extracted from them rather than running a case of their own.

**Guidance.**

Two things for a release plan. First, releasability is an engineering
state that costs work to reach and hold - forty named problems’ worth -
so a plan that assumes continuous delivery must fund it. Second, once
that state is reached, release frequency is a separate lever the
business may set as slowly as it likes.

**Quotes.**

> *“one can keep software releasable all the time but still perform the
> actual releases more seldom”* Laukkanen, Itkonen and Lassenius 2017.
> Verified against the publisher’s open-access text, 8 December 2026.
> This is the sentence Gap 4 asks for.
>
> *“We identified a total of 40 problems, 28 causal relationships and 29
> solutions related to adoption of continuous delivery.”*
>
> Same source, abstract. The body repeats it at the head of §4: “In
> total, we identified 40 problems, 28 causal relationships and 29
> solutions.” Both verified 8 December 2026; the abstract line was
> confirmed by fragment, the conversion having stripped its word
> spacing.

**Use.**

Serves RQ1 and the cost side of RQ3. It is the source that keeps the
contribution honest: the separation of deployment from release is not
free, and the plan pays for it.

**How solid is this?**

Refereed systematic literature review in Information and Software
Technology, published under CC BY; 293 articles screened. It supports
the definitions and the catalogue of adoption problems. It does not
measure how often the problems occur, and the authors themselves note
how little of the corpus addresses release.

### 3.3 Mahdavi-Hezaveh, Dremann and Williams (2021): FULL

{% cite mahdavihezaveh2021toggles %} · Read: authors’ manuscript, arXiv:1907.06157v2; cited to EMSE. Themes: T7; release engineering. Verdict: extends.

**Concepts.**

A feature toggle is a conditional guard: “Developers guard blocks of
code with a variable as a feature toggle in conditional statements.” The
practice that matters to release planning is named and defined: “Dark
launching is a practice in which code is incrementally deployed into
production but remains invisible to users.”

**Findings.**

- “We identified 17 practices in 4 categories” - Management (6),
  Initialization (3), Implementation (3) and Clean-up (5). (counts / 17
  and 4 / Results)

- Clean-up is “the least used category of practices”, and inattention to
  removing toggles “can cause severe problems”. (finding / qualitative /
  Results)

- “However, feature toggles can turn into technical debt”. (finding /
  qualitative / Introduction)

- Evidence base: 99 grey-literature artefacts and 10 peer-reviewed
  papers; a survey sent to 45 companies returned 20 responses. (counts /
  99, 10, 45, 20 / Methodology and Results)

**Use cases and examples.**

The artefacts are drawn from named companies’ engineering writing - the
paper’s own count is 38 companies - and are cited as practitioner
reports, not as the authors’ measurements.

**Guidance.**

A toggle is the instrument that makes the deployment/release separation
real, and it is not free. The paper’s practice categories give a planner
four cost lines: management (metadata, ownership, a register),
initialization (default values), implementation, and clean-up. Clean-up
is the one teams skip, so a release plan that uses toggles should carry
removal as scheduled work rather than as goodwill.

**Quotes.**

> *“Dark launching is a practice in which code is incrementally deployed
> into production but remains invisible to users.”*
>
> Mahdavi-Hezaveh, Dremann and Williams. Verified against the arXiv
> manuscript text, 8 December 2026. States the concept and is fit for a
> slide.
>
> *“However, feature toggles can turn into technical debt.”*
>
> Same source, Introduction; verified 8 December 2026.

**Use.**

Serves RQ1 and RQ4. It supplies the mechanism Gap 4 names and the reason
the mechanism belongs in a plan rather than in a toolchain footnote.

**How solid is this?**

Refereed journal article in Empirical Software Engineering. The evidence
is a multivocal review of practitioner artefacts plus a practitioner
survey with 20 responses - it establishes what practitioners say they
do, not whether toggles work. The version read is the arXiv manuscript,
so quotations are given by section.

### 3.4 Rodríguez et al. (2017): CARD

{% cite rodriguez2017continuous %} · Themes: T7; evidence quality. Verdict: confirms the review’s own caution about thin evidence.

- “The systematic mapping study includes 50 primary studies published
  between 2001 and 2014.”

- The abstract states the aim as to “investigate the scientific evidence
  in the reported results”, and concludes that “although the topic area
  is very promising, it is still in its infancy”.

- The body is blunter than the abstract, and says why: “from a
  scientific point of view, the body of CD knowledge is still at an
  exploratory stage as a high percentage of the studies presented the
  views of practitioners regarding CD”. (finding / qualitative / §6)

- The benefits are enumerated in the body, not the abstract: “The most
  referenced benefits are shorter time-to-market, increased customer
  satisfaction, continuous feedback, rapid innovation, narrower test
  focus, improved release reliability and quality”. They are what the
  literature reports, not what this study measured. (finding / list /
  body)

**Use.** Cited for the age and thinness of the evidence base, which is
the reason this contribution recommends nothing about outcomes. It is
the natural partner to insight 7 of §5 of the review, “Methods abound,
evidence is thin.”

### 3.5 Rahman, Querel, Rigby and Adams (2016): LEAD, not used as evidence

{% cite rahman2016toggles %} · Read: not obtained.

This is the Google Chrome case study the feature-toggle literature rests
on, and it would be the strongest single source for this topic. Its full
text could not be obtained here. Everything available about it - that it
reports toggles supporting rapid release, trunk-based development and
A/B testing across 39 Chrome releases over five years - was reached only
through papers citing it. Under §2.10 of the review that makes it a
lead, not evidence, so no claim from it is used above. It should be
fetched and summarised before this contribution is merged.

### 3.6 Humble and Farley (2010): CARD

{% cite humble2010continuous %} · Read: not obtained; cited via Shahin et al. and Laukkanen et al. Origin of the distinction; cited, not quoted.

The deployment/release distinction entered practice through this book,
which both refereed reviews above cite as their definition of continuous
delivery. It is a commercial practitioner text, so under §2.8 it would
be cited as “Humble and Farley give…” and never as a law. Because it
could not be read here, it is recorded as the origin and nothing is
quoted from it. The refereed definitions in §3.1 and §3.2 carry the
argument instead.

## 4. Placement: what changes in the review

Step 9 asks for the research question and theme served, and the sentence
that would change. The question is RQ1, releases, iterations and
timeboxes. Four sentences are affected.

**§4.1.1, cadences.** *What it says now:* “Rubin names three cadences: a release after several
sprints, after every sprint, or after every feature (continuous deployment).” *What this
contribution changes:* The parenthesis is faithful to Rubin, who writes that teams “release each
feature as it is completed, a practice often referred to as continuous deployment (or continuous
delivery)” (p. 308). It is Rubin’s 2012 usage that the later literature supersedes: Shahin et al.
(2017) separate the two practices, and the separation is what Gap 4 is about. Suggested: “… or
after every feature, which Rubin calls continuous deployment (or continuous delivery). The later
literature separates those two. Continuous delivery keeps software releasable and leaves the
decision to deploy with the business; continuous deployment automates that decision, pushing every
change that passes the pipeline into production (Shahin et al. 2017). Neither settles when users
see the change: feature toggles keep that a separate decision even under continuous deployment
(Mahdavi-Hezaveh et al. 2021).”

**§4.1.2, the timebox: an addition, not a correction.** *What it says now:* “A timebox fixes time
and lets scope fall out of it”; Jalote et al.: “the only variable that is free for a time box is
scope”. *What this contribution changes:* The rule stands as written: within the box, development
scope is the free variable, and nothing here disturbs that. What the separation adds is a decision
sitting outside the box. A feature finished and deployed inside the box may be exposed to users
after it, so exposure is a second lever for the release plan rather than a second variable of the
timebox. Offered as an addition to §4.1.2, not a change to it.

**§4.1.4 and §5 insight 6, “value has a date”.** *What it says now:* Denne and Cleland-Huang’s
cash-flow case: “A feature is worth less if it ships later”. *What this contribution changes:*
Unchanged in substance, but “ships” needs disambiguating: revenue accrues when users get the
feature, not when the code reaches production. Under continuous delivery the date in the NPV
calculation is the exposure date, which is the one a toggle controls.

**§7.1, Gap 4.** *What it says now:* Open. *What this contribution changes:* Partly closed: the
distinction now has refereed definitions and a named mechanism. Still open: release planning at
continuous-deployment cadence, and the Chrome case study of §3.5.

One consequence is worth stating positively, because it is this
contribution’s own synthesis and no single source states it. The
review’s first cross-cutting insight is that “every source fixes the
date and lets scope move”. The continuous-delivery literature adds a
third lever between them. A plan may now fix the date, fix the scope
that reaches production, and still move the scope that reaches users.
That is not a way to escape the timebox - exposure costs toggles, and
toggles cost clean-up - but it is a planning choice the corpus does not
currently offer.

One thing is worth saying in Rubin’s favour, because it changes who the
correction belongs to. His sentence on the same page already allows
partial exposure: such organizations “release a feature or a change to a
feature to some or all of their customers as soon as the feature is
available” (Rubin 2012, 308; verified against the corpus copy, 8
December 2026). The idea that users may be let in a few at a time is
therefore already in the course material. What 2012 lacked was a name
for the mechanism, a reason to treat exposure as a planning decision
rather than a deployment detail, and any account of what it costs. Those
three things are what this contribution adds; the insight itself is
Rubin’s.

A worked illustration, with a fictional product. A learning platform
commits to an examination dashboard for a fixed date. Under the corpus’s
model the team either makes the date with the dashboard or drops it.
With deployment and release separated the team deploys the dashboard
behind a toggle before the date, exposes it to a pilot group of
teachers, and opens it to all schools once training is complete. The
committed date is met by the deployment; the business decides the
exposure. The cost is one toggle to manage and remove, which the plan
carries as work rather than discovering later.

## 5. How solid is this contribution?

Three refereed secondary studies and one refereed multivocal study. No
primary empirical evidence is added, and none is claimed. The
contribution is definitional: it establishes a distinction and places
it, which is exactly what Gap 4 asked for and no more.

- What it can support: that the distinction exists in the refereed
  literature, what each term means, that a mechanism exists, and that
  the mechanism has costs.

- What it cannot support: that continuous delivery improves
  predictability, quality or satisfaction. Rodríguez et al. put the
  field “in its infancy” as of 2014, and the feature-toggle evidence is
  practitioner report, not measurement.

- Pair rule: Shahin et al. and Laukkanen et al. are taught together. The
  first distinguishes automated deployment from business-controlled
  deployment; the second shows that keeping software continuously
  releasable takes sustained engineering effort - forty named problems’
  worth. The first alone makes the separation sound free; the second
  alone makes it sound merely costly.

## 6. Claims removed at gate 2

Three statements changed when the gates were run. The record is kept
because it shows what the checking is for.

- Removed and stays removed: “40 adoption problems and 30 proposed
  solutions” (Laukkanen et al.). Both the abstract and the head of §4
  say 29 solutions, not 30.

- Restored after verification: the list of most-referenced benefits
  quoted in §3.4 (Rodríguez et al.). This was removed from an earlier
  draft because the abstract does not enumerate benefits. With the full
  text in hand the sentence was found in the body and is now quoted from
  there, with the caveat that these are benefits the literature reports
  rather than benefits this study measured.

- Corrected: this document had quoted the review’s own insight 6 as “a
  feature is worthless if it ships later”. The review says “A feature is
  worth less if it ships later”. The conversion of that page strips word
  spacing, which is how one word became another with the opposite sense;
  the line was read off the page image to settle it.

- Removed as not present: an earlier draft attributed to Laukkanen et
  al. the sentence “Release problems (see Table 10) cause trouble when
  the software is released.” It does not appear in the paper. The claim
  it was supporting - that release problems are the thinnest-evidenced
  of the seven themes - is true, and is now carried by the paper’s own
  words in §3.2.

## 7. Use of AI tools

An AI assistant was used to locate candidate sources, to read the
converted text of the four papers, and to draft this document from that
reading. Every quotation and every number above was then checked against
the source text on 8 December 2026, and two claims were removed when the
check failed (§6). Output from the assistant was treated as a lead: no
claim entered this document until it was found in the source itself,
which is why Rahman et al. (2016) appears in §3.5 as a lead rather than
as evidence. This mirrors §2.10 of the parent review.

---

### References

{% bibliography --cited %}

---

{: .highlight }
**Disclaimer:** AI is used for text summarization, polishing and explaining. Authors have verified all facts and claims. In case of an error, feel free to file an issue.
