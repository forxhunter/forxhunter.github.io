---
title: Notes from a Protein Design Competition
date: '2026-12-14 09:00:00'
description: A retrospective on design choices, candidate selection, and computational evaluation in the Anthropic × Adaptyv 2026 competition.
tags:
  - protein-design
  - competition
categories:
  - research
toc: false
relatedPosts: true
image: /assets/img/grader/fig1_scoreboard.png
---

The best result from my first round of the [Anthropic × Adaptyv 2026 protein-design competition](/projects/adaptyv-binders/) was a first-place ranking in the KRAS G12D pMHC Track 2. The most instructive result was probably the EGFR challenge, where none of my designs were selected.

I used the same overall design pipeline across five challenges and submitted twenty candidates for each. Three submissions were selected for laboratory testing, for a total of seventeen designs. Two were not. At first, I might have interpreted this simply as a difference in how difficult the targets were, or how well the generator performed on each one.

Then the organizers released their rubric and detailed feedback. Instead of just a rank, I had a breakdown of the grades, screens and decisions for each submission. That gave me something rare: an opportunity to investigate the selection process after the fact.

When I reconstructed the scoring arithmetic, one finding was particularly uncomfortable. In EGFR, changing which of my existing designs appeared in the first ten eligible rows could have taken my submission from **6 to 9 points, and from Tier 4 to Tier 2**, without designing a single new protein.

This post is a retrospective on what I did well, what I got wrong, and how I would build the next design campaign differently. One important distinction throughout: these are _selection_ results, not experimental measurements. A first-place computational ranking does not establish binding affinity, specificity or biological activity.

<figure class="post-figure"><img src="/assets/img/grader/fig1_scoreboard.png" alt="Five submissions and their selection outcomes" title="Five submissions and their selection outcomes" class="img-fluid rounded z-depth-1" loading="eager" /><figcaption class="caption">The results for all five challenges. Seventeen designs were recommended for laboratory testing; these are selection outcomes, not experimental measurements.</figcaption></figure>
## 1. The problem I thought I was solving

A protein binder is a molecule designed to recognize a particular target protein. You can think of it as a molecular hand shaped to hold a specific part of another molecule. But binding alone is often not enough. A useful binder may need to distinguish a disease-associated mutation from the normal protein, activate a receptor, or hold on at one pH and release at another.

My pipeline was built to generate candidates, predict their structures and interactions, then rank and filter them using computational scores. For pH-dependent designs, I also used a geometric histidine-placement rule and an in-house estimate of how the interaction changes with pH. In other words, I was trying to solve a physical design problem under a computational budget.

The implicit assumption was that the scores I used to select candidates would also favor the properties that the external evaluator was looking for. I had not checked that assumption carefully enough. The competition was actually evaluating three distinct things: the molecules I produced, the evidence I could supply for them, and the particular collection of candidates I placed in the graded window.

That distinction became the central lesson of this exercise.

## 2. What went right: the same pipeline was not a universal failure

The KRAS G12D pMHC challenge asked for recognition of a mutant peptide presented by a major histocompatibility complex (MHC). The difficult part is to recognize the mutation-associated peptide rather than merely bind the surrounding MHC protein.

My submission ranked first among 76 Track 2 submissions, with 13 of 16 points (Tier 2). Ten candidates were recommended for the lab. Of the ten graded candidates, seven reached level 2 on the specificity criterion; five reached level 2 on peptide dependence, and five reached level 2 on design novelty. The submission was also one candidate short of the stricter express-and-bind threshold for level 2.

Those results tell me that the pipeline could generate a panel with convincing _computational evidence_ for a difficult design objective. They do not establish that any individual candidate binds the intended target experimentally. That is what the next round of testing is for.

GLP1R and TfR1 provided two other useful results: four and three designs, respectively, were recommended for testing. Across the five submissions, every panel received a nonzero express-and-bind grade. Four received the functional-site point; TNF-α did not. The latter distinction matters because a low interface-confidence score can also reduce the functional-site grade under the rubric.

<figure class="post-figure"><img src="/assets/img/grader/fig2_criteria.png" alt="Breakdown of published grades across the five challenges" title="Breakdown of published grades across the five challenges" class="img-fluid rounded z-depth-1" loading="lazy" /><figcaption class="caption">The published score breakdown by criterion. Darker cells indicate a greater fraction of available points. The original figure footer incorrectly says that all five submissions scored on functional site; the table itself shows TNF-α at zero.</figcaption></figure>
## 3. Failure #1: I optimized molecules one at a time, but the grader scored a group

Imagine submitting twenty candidates to an examiner who looks at the first ten eligible ones. Each candidate earns a level for a criterion. The submission earns the highest level reached by at least half of those ten candidates. To earn level 2, five of the ten must reach level 2 or better. Four is not enough. Express-and-bind is stricter: it needs six of ten.

That is not the same as sorting by average quality or finding the single best design. It is a group-level threshold. The original order of the file becomes consequential.

EGFR makes the problem visible. Eight of my twenty candidates were awarded level 2 on the pH-switch criterion, but only four were in the first ten. The other four sat at rows 12, 13, 14 and 20. In the actual submission, G1 (the primary design goal) was therefore only level 1.

<figure class="post-figure"><img src="/assets/img/grader/fig3_row_order.png" alt="EGFR candidate order and grading thresholds" title="EGFR candidate order and grading thresholds" class="img-fluid rounded z-depth-1" loading="lazy" /><figcaption class="caption">The first ten eligible EGFR designs contain four level-2 pH-switch grades; four more lie outside that window. The colors represent awarded grades, not measured pH-dependent binding.</figcaption></figure>
Consider the example shown above: move candidate 13 into the graded window in place of candidate 10. It is the same panel, but now five of ten candidates meet the level-2 requirement. Under the reconstructed scoring rule, that one change raises the total from 6 to 8 and the tier from 4 to 2. The best retrospectively chosen group of ten raises it to 9 by also improving design novelty.

I enumerated all 184,756 possible ten-candidate subsets of the twenty eligible EGFR designs. For the other challenges I enumerated all subsets of their available eligible pools, which could be smaller. The reconstruction recovered four of the five published totals and tiers using the published per-design grades and fixed submission-level diversity and method grades.

<figure class="post-figure"><img src="/assets/img/grader/fig5_reorder.png" alt="Counterfactual scores after reordering existing designs" title="Counterfactual scores after reordering existing designs" class="img-fluid rounded z-depth-1" loading="lazy" /><figcaption class="caption">Gray dots show the submitted scores; blue dots show the best retrospective scores from the same candidate pools, holding the awarded grades fixed. GLP1R is omitted because only four designs remained eligible.</figcaption></figure>
The important caveat is that these are **post hoc counterfactuals**, not demonstrated improvements to the original submission. They use grades I only received after the competition, hold those grades and the other submission-level inputs fixed, and optimize tier first, then points. A better position in the reconstructed ranking does not guarantee a lab slot, since other entrants, quotas and tie-breaking matter. Nor would it guarantee a stronger binder. The practical lesson is to estimate the group-level criteria before submission and choose the candidates I actually want tested, rather than let a single continuous score determine the panel by default.

## 4. Failure #2: the number I optimized was not the number the grader counted

For EGFR, the design objective was to bind at pH 6.5 and release at pH 7.4. Histidine is useful in pH-dependent engineering because its protonation can change in this range, depending on its molecular environment. But the geometry and electrostatics of an interface matter: adding histidines does not, by itself, guarantee a pH switch.

I ranked candidates using an AlphaFold3-based pH-switch energy estimate. The rubric, however, used specific structural evidence, including a count of suitably positioned histidine pairs across the interface. Those two quantities need not agree. The scatter plots in my original analysis reported a Pearson correlation of just **0.11** across the twenty EGFR designs between the in-house ranking energy and the parsed histidine-pair count.

The same problem appeared at the confidence gate. All twenty EGFR designs passed my AlphaFold3 ipTM-based gate (0.82–0.92). The organizers instead screened ipSAE calculated from ESMFold2-Fast predictions. Four designs were flagged for failing that interface screen. The reported correlation between the two confidence scores was also **0.11**.

<figure class="post-figure"><img src="/assets/img/grader/fig4_proxy.png" alt="In-house ranking and confidence metrics versus organizer metrics" title="In-house ranking and confidence metrics versus organizer metrics" class="img-fluid rounded z-depth-1" loading="lazy" /><figcaption class="caption">Each panel shows the twenty EGFR designs. The original analysis reports r = 0.11 in both comparisons. These correlations cannot be independently recalculated from the supplied archive because the underlying evidence table is missing.</figcaption></figure>
These are not two measurements of the same physical quantity. They involve different metrics and different structure-prediction pipelines. A weak sample correlation does not establish statistical independence or tell me which score better predicts experimental binding. Also, the original evidence table needed to recalculate these correlations is not included in the current archive. I treat them as results reported by my original analysis, not as independently reproduced values here.

The underlying mistake was not necessarily choosing the wrong energy function. It was treating a proxy as if it were interchangeable with the selection criterion, without measuring their relationship. Next time I would compute both, quantify their agreement, and explicitly test whether each contributes to eventual experimental success. Where a rubric gives a geometric rule, I can at least compute that rule directly before ranking.

## 5. Failure #3: I paid attention to sophisticated models and overlooked cheap checks

The competition used three preliminary screens: predicted structural confidence (pLDDT), interface confidence (ipSAE, where applicable), and mean sequence hydropathy. The last one is almost embarrassingly easy to calculate: assign each amino acid a fixed Kyte–Doolittle hydropathy value and take the sequence average.

In the archived feedback table, sixteen designs were marked set aside. Of the remaining 84 records, **39 were flagged as failing at least one screen**, including four hydropathy failures. This count includes one TNF-α record marked not graded, so it is not a count of 84 designs that contributed to panel scores.

<figure class="post-figure"><img src="/assets/img/grader/fig6_screens.png" alt="Screening outcomes across five challenges" title="Screening outcomes across five challenges" class="img-fluid rounded z-depth-1" loading="lazy" /><figcaption class="caption">Of the 84 records not set aside, 39 were flagged as failing at least one screen. The original figure calls all 84 “graded designs,” but one TNF-α record was marked not graded. A screening flag is not an experimental failure.</figcaption></figure>
A failed screen can affect more than the score you might expect. In TNF-α, twelve of twenty records were flagged for ipSAE failure. The rubric explicitly allowed an applicable ipSAE failure to result in zero for functional epitope, even though interface confidence and biological epitope choice are conceptually different questions.

I should have had a preflight stage: first, inexpensive deterministic checks; second, the organizer-specific prediction and screening protocol; third, more costly ranking and mechanistic analysis. The original documents identified the ipSAE variant (`d0res`), PAE cutoff (10 Å), the smaller of two chain directions, and the use of the highest result across five ESMFold2-Fast seeds. Those implementation details are part of the screen, not interchangeable settings.

## 6. Failure #4: a promising idea is not the same thing as admissible evidence

Two things I underestimated were the evidence format and the definition of method novelty.

The rubric stated that text alone could earn at most level 1 on a design criterion. A persuasive explanation of a pH-switch energy, a predicted pKa shift, or a mutation experiment does not substitute for the actual coordinates when the rubric asks to inspect a structural relationship. I needed to treat matching structure files, sequence consistency and criterion-specific evidence as first-class deliverables, not as documentation to assemble at the end.

Method novelty was similarly consequential. Its maximum contribution was four points, and a genuinely new method also affected the tier. Both my EGFR and TNF-α campaigns used a hand-written geometric histidine-placement step after sequence design. Yet the method was graded as standard in EGFR (M = 0) and adapted in TNF-α (M = 1). The difference is two weighted points. The original retrospective attributed this to how the methods were described; without the full method descriptions and reviewer records I cannot establish that as the sole cause. But it is a good reason to make the exact algorithmic contribution, where it sits in the loop and what it changes, explicit and inspectable. Better reporting is not a substitute for genuine methodological innovation.

GLP1R illustrated a different constraint. Sixteen of my designs were set aside under the rule concerning grafted N-terminal segments derived from known GLP-1 or exendin-4 binders. The four remaining candidates all received level 3 on the route-to-activation criterion and were recommended for testing. The submission was ranked 13th. It was both a success and an expensive lesson: I had spent much of the design budget on a motif strategy that conflicted with eligibility requirements. I should have checked that before generation, not after selection.

Finally, selection had a method-family quota. According to the original selection-report summary, EGFR's joint sequence–structure generation family took 109 of 375 Track 2 lab slots, with the cap adjusted to fill places; forty submissions were recorded as excluded because their method family was full. My EGFR submission was among the affected entries. I cannot control the other competitors' choices, but I can avoid treating a raw score as a guaranteed selection outcome.

## 7. What even the first-place result did not get right

The most revealing problem was not exclusive to the losing submissions. In the KRAS G12D pMHC panel, rows 3, 4 and 6 received zero on both peptide dependence and functional site. Rows 14 and 15, outside the original graded window, received full marks on both.

This is a reminder that selecting a collection for a competition and selecting a collection for a wet-lab experiment are related but different problems. A higher submission score is useful only insofar as it helps get scientifically interesting molecules tested. A group of candidates should also cover distinct structural hypotheses, manage uncertainty and provide informative comparisons when experiments fail. Those goals may not coincide with maximizing points.

The reconstruction was not perfect, either: it missed GLP1R’s published total by one point. I have left that discrepancy visible rather than fitting the code to the answer. The technical notes explain which parts of the analysis can be reproduced from the archived data and which cannot.

## 8. What I would change in my next campaign

I would keep the generator as a source of candidates, but rebuild the decision-making around it. Before committing GPU time, I would translate the task into a short table of eligibility rules, observable evidence, screening protocols, group-level thresholds and laboratory objectives. Each one should have an explicit test or a documented reason why it cannot be computed.

At the candidate stage, I would run cheap checks first and compare my internal metrics against the actual selection metrics on a small pilot panel. I would retain the score distributions and uncertainty, rather than declare every surviving candidate equally convincing. At the panel stage, I would select a diverse group that satisfies the threshold constraints without sacrificing the experimental comparisons I care about. Spare eligible candidates can be useful if the rules allow them; they should be intentional backups, not accidental replacements. Finally, I would build the evidence files from the pipeline itself so that each claim can be traced back to a sequence, structure or calculation.

After the competition, the audit does not stop at the grading function. The real objective is experimental behavior. When measurements become available, I want to know whether my original energy, the organizer's geometric criteria, the confidence screens, or some combination of them actually predicts the outcomes we care about.

## Closing thoughts

There is a tempting interpretation of these results: I could have achieved more points if I had read the rules more carefully. That is true of the reconstructed EGFR example, but it is not the most useful scientific conclusion.

What I really learned is that a protein-design pipeline contains a series of decisions about what to generate, what to measure, what to reject, what to prioritize and what to test. Every one of those decisions relies on assumptions. A powerful generator can produce interesting molecules while a poorly aligned selection process wastes the opportunity to learn from them.

The competition gave me the unusual gift of being able to inspect that gap. I am grateful that the organizers shared such detailed feedback. My next step is not just to design better proteins. It is to design a better process for deciding which proteins are worth testing, and then let the experiments tell me whether I got it right.

---

## Technical notes & reproducibility

The total was reconstructed as `T = EB + 2·G1 + G2 + G3 + NV + DV + 2·M`, with G2 omitted when not applicable. EB is express-and-bind; G1 the primary design goal; G2 the secondary goal; G3 functional site; NV design novelty; DV diversity; M method novelty. Tiers are ranked before totals: Tier 1 requires EB ≥ 1, G1 ≥ 2 and M = 2; Tier 2 requires EB ≥ 1 and G1 ≥ 2 without Tier 1; Tier 3 requires EB ≥ 1 and M = 2 without Tier 1; Tier 4 has EB ≥ 1 and neither distinction; Tier 5 has EB = 0. For ten graded candidates, the per-criterion aggregate is the fifth-best level, except EB, which is the sixth-best. For smaller eligible panels the thresholds scale with the actual panel size.

Two specific discrepancies are worth recording. GLP1R reconstructs to 10/16 rather than 11/16 because the archived per-design novelty levels yield 1 under the half rule, while the published summary records 2. A possible EGFR mouse cross-reactivity discrepancy described in the original analysis cannot be checked without the raw contact-position feedback. Also, EGFR row 12 has an awarded switch grade of 2 but a parsed histidine-pair count of zero; the parser defaults unmatched counts to zero. Thus the eight awarded level-2 grades should not be confused with eight independently confirmed histidine-pair counts.

The original analysis archive includes the derived per-design table (`designs.csv`), screen summary (`screens.csv`), original figures, and the parsing, scoring and plotting scripts. The original rubric, raw per-design feedback, selection reports and `evidence_20.csv` are not in that archive. Thus aggregation, reordering and screen counts can be checked from the archived data, while the original correlations, published-report claims and feedback parsing cannot all be independently verified. This blog reproduces the six original data figures without modification; corrections to their original captions are noted in the text.
