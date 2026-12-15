---
title: 'The Missing Layer in RL Post-Training: Why Frontier Models Still Struggle to Innovate'
date: '2026-12-15 09:00:00'
description: Labs are buying execution-level RL data at industrial scale, from verifiable sandboxes to expert-written rubrics. A new CMU and NVIDIA preprint, PESTO, mines the research decisions inside published papers instead, and shows what that insight-level data can and cannot do.
tags:
  - AI
  - post-training
categories:
  - research
toc: false
relatedPosts: true
---

Frontier AI labs and their backers are putting enormous sums into post-training data, and the money is moving from static preference labels toward interactive reinforcement learning (RL) environments and expert-written grading rubrics. In June 2025 Meta paid [\$14.3 billion for a 49% stake in Scale AI](https://fortune.com/2025/06/13/meta-scale-ai-alexandr-wang-superintelligence-team/). That September, [TechCrunch reported](https://techcrunch.com/2025/09/16/silicon-valley-bets-big-on-environments-to-train-ai-agents/), citing The Information, that Anthropic's leaders had discussed spending more than \$1 billion on RL environments over the following year. A month later Mercor, which supplies domain experts to AI labs, [raised \$350 million at a \$10 billion valuation](https://techcrunch.com/2025/10/27/mercor-quintuples-valuation-to-10b-with-350m-series-c/).

These vendors have industrialized the production of high-signal RL tasks: repository patches, terminal workflows, simulated enterprise apps, and granular evaluation rubrics. Models trained on them have improved sharply on verifiable benchmarks. Yet when asked to do genuinely novel work, they still look far stronger as executors than as originators. They can implement a complex specification, debug a distributed training run, or pass a domain exam, but they rarely originate a compelling research direction, spot a subtle methodological blind spot, or propose a creative experimental intervention.

My argument is that the bottleneck is not only the RL algorithms but the **epistemic level of the training data**. Current pipelines are saturated with _execution-level_ data and short of _insight-level_ data. A December 2026 preprint from Carnegie Mellon University and NVIDIA, **PESTO** ([_Training LLMs to Guide Research by Studying AI Research Papers_](https://arxiv.org/abs/2612.15445), by Yuxiao Qu, David Acuna, Jan Kautz, Ruslan Salakhutdinov and Aviral Kumar), makes this gap concrete, and shows how the decision chains latent in scientific papers can be mined to train research judgment.

---

## The execution ceiling of expert-authored RL data

Look at how commercial RL data is built. Whether a lab licenses off-the-shelf environments or commissions custom tasks, the data rests on two pillars.

**1. Verifiable sandboxes.** Containerized coding, terminal or enterprise-software environments where success is checked mechanically, by unit tests, state checks or deterministic end states. [SWE-bench](https://arxiv.org/abs/2310.06770) built this pattern from real GitHub issues, scoring a patch by whether the repository's own tests pass. [Terminal-Bench 2.0](https://arxiv.org/abs/2601.11868) packages 89 hard terminal tasks, each with its own environment and verifier. Vendors now build such environments to order: Scale AI, Surge and Mercor all supply them, [per TechCrunch](https://techcrunch.com/2025/09/16/silicon-valley-bets-big-on-environments-to-train-ai-agents/), and Mercor bought Deeptune, which recreates enterprise applications as [agent-training environments](https://research.contrary.com/company/mercor).

**2. Self-contained expert rubrics.** Checklists written by domain experts that decompose an ideal answer into discrete scoring criteria (for example, `[+5] states X`, `[-1] commits reasoning error Y`). OpenAI's [HealthBench](https://arxiv.org/abs/2505.08775) is the canonical example: 262 physicians from 60 countries wrote 48,562 unique rubric criteria across 5,000 health conversations, graded by a model. Scale AI's [Rubrics as Rewards](https://arxiv.org/abs/2507.17746) turns such checklists into the RL reward itself, reporting relative gains of up to 31% on HealthBench over LLM-as-judge baselines. The same expert-sourcing machine builds evaluations: [Humanity's Last Exam](https://arxiv.org/abs/2501.14249), from the Center for AI Safety and Scale AI, drew more than 70,000 submissions from nearly 1,000 experts at over 500 institutions, kept about 13,000 that stumped frontier models, and released 2,500 public questions after expert review ([Scale's summary](https://scale.com/leaderboard/humanitys_last_exam)).

The supply side is large. Mercor told TechCrunch that it pays its contractors more than \$1.5 million a day, with [more than 30,000 experts on its roster](https://techcrunch.com/2025/10/27/mercor-quintuples-valuation-to-10b-with-350m-series-c/) earning over \$85 an hour on average, and its lead investor put its revenue run rate above \$500 million in September 2025.

This machinery is extraordinarily good at teaching **closed-world execution**. But a self-contained rubric presupposes a well-posed problem, one whose target criteria are known in advance and bounded by the prompt.

Innovation runs the other way. Breakthroughs happen _before_ execution begins, in the underdetermined steps where someone surveys a fragmented literature, notices what everyone else missed, states a falsifiable hypothesis, designs an ablation that isolates a mechanism, and interprets an ambiguous failure.

Commercial annotation pipelines struggle to supply this **insight-level data**, for three structural reasons:

- **The authoring bottleneck.** Paying a PhD contractor to invent dozens of frontier-grade research gaps and novel hypotheses a week is unnatural and hard to scale. Research taste grows out of months of immersion in a problem, not on-demand prompt writing.
- **Prescriptiveness versus open-endedness.** Rubrics written from scratch for open-ended ideation tend either to be too prescriptive, penalizing valid creative alternatives, or too vague to yield a clean reward.
- **The experimental feedback loop.** Real discovery is hard to place inside an RL loop, because physical or large-scale GPU experiments are slow, expensive and noisy, which makes credit assignment across individual research decisions nearly impossible. Even RL environments built for execution are [prone to reward hacking and hard to scale](https://techcrunch.com/2025/09/16/silicon-valley-bets-big-on-environments-to-train-ai-agents/), as General Reasoning co-founder Ross Taylor warned.

The result is models that excel at executing human-supplied ideas and remain weak at originating their own.

---

## PESTO: mining decisions instead of manufacturing prompts

PESTO (Paper-Extracted Surrogate Task Optimization) takes a different route. Rather than paying experts to manufacture insight tasks, it extracts the **chains of research decisions already recorded in strong published papers**.

A finished paper is the surviving trace of an expert navigating an open search space: finding a limitation in prior work, proposing a method to address it, designing experiments to test it, and analyzing what worked. Show a model the upstream part of a paper and ask for the next scientific move, and the downstream part of the same paper becomes the reference answer. No new experiment has to be run. The authors frame this explicitly as a way to avoid costly execution-grounded training.

The pipeline has four stages.

- **A curated corpus of 10,596 papers.** It starts from 1,625 oral and spotlight papers from ICLR, ICML and NeurIPS (2024–2025) and adds arXiv ML papers. About 269,000 arXiv candidates are scored on citation percentile within their publication month, venue, authors, semantic similarity to top-tier conference papers, and recency.
- **Papers as dependency graphs.** Each paper is parsed into a directed acyclic graph whose nodes carry scientific roles, such as motivation, method idea, method detail, experimental result and limitation, and whose edges record which sections depend on which.
- **336,840 decision-level tasks.** Transition rules turn graph edges into single-step research decisions: seven standard operations (direction to idea, literature to gap, gap to method, method to experiments, results to analysis, method to critique, and critique to fix) plus four cross-stage rules. An LLM rewrites the upstream nodes into a self-contained problem, and the downstream nodes supply the reference answer.
- **Rubrics refined against frontier models.** Each reference answer becomes ten binary criteria. The authors then test the rubrics on responses from Claude Opus 4.8, OpenAI o4-mini and Gemini 3.1 Pro Preview: criteria every model passes are sharpened, and criteria every model fails are repaired. This changed 51.2% of individual criteria and at least one criterion in 97.1% of rubrics.

They train **Qwen3.6-27B** on two disjoint halves of the corpus. Supervised fine-tuning (SFT) on one half uses reference answers rewritten by the base model, to avoid a shift in response style. Asynchronous **CISPO** RL on the other half rewards the fraction of rubric criteria satisfied, judged by `gpt-oss-20B`. The RL run took about two weeks on 16 GPU nodes.

---

## Does insight-level training transfer to real execution?

PESTO is evaluated in four increasingly open-ended settings. In the three that need code, its proposals are implemented by an independent coding agent, GPT-5.6-Sol running in the Codex CLI, so better ideas have to survive real implementation.

| Setting                      | Setup                                                                                   | Result                                                                                                                                                                                     |
| ---------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Held-out research QA**     | 3,964 questions from 221 unseen ICLR 2026 oral papers, judged by Gemini 3.1 Pro Preview | Average rubric score rises from **41.0% to 54.0%**, above GPT-5.5 (52.7%) and Claude Opus 4.8 (52.7%). Continued pretraining on the same papers gives 40.3%; SFT alone gives 19.4–34.2%.   |
| **Local guidance**           | 7 tasks from MLS-Bench and NatureBench, 8 proposals per task                            | Mean score improves on **6 of 7** tasks and the best-of-8 score on **all 7**. On point-cloud clustering the mean ratio to the human reference rises from 0.953 to **1.073**, exceeding it. |
| **Fixed-objective research** | nanoGPT pretraining and GRPO math post-training                                         | Mean nanoGPT validation loss falls from **3.443 to 3.269** (best: a fixed-base RoPE variant at 3.237). Mean GRPO MATH accuracy rises from **38.2% to 45.8%** (best 48.4%).                 |
| **Open-ended extension**     | Extending an unseen ICML 2026 oral paper, _AI Engram_, best of 8 trajectories           | Overall score rises from **0.814 to 0.840**; Privacy from 0.640 to 0.692 (95% CI +0.040 to +0.062, conditional on the selected trajectory).                                                |

Three findings matter for anyone thinking about post-training data.

**1. Reading the papers is not enough; RL on the decisions is what helps.** Continued pretraining on the same papers changes nothing (40.3% versus 41.0%), and SFT alone makes things worse (19.4–34.2%). Models do not acquire research judgment by imitating the prose of scientific writing. Most of the gain comes from RL against structured decision rubrics: an RL-only baseline on the same data already reaches 53.7%, close to PESTO's 54.0%.

**2. A 27B model edges out frontier generalists on the held-out benchmark, by a small margin.** On the ICLR 2026 questions PESTO scores 54.0% against 52.7% for both GPT-5.5 and Claude Opus 4.8, a gap of about 1.3 points on a rubric scored by an LLM judge. The human evaluation is narrower than it may sound. Two ML PhD students compared PESTO with **its own base model**, not with frontier models, on 48 held-out questions with model identities, reference answers and rubrics hidden; they preferred PESTO 60% and 65% of the time. GPT-5.5 and Claude Opus-5, given the same protocol, preferred it 56% and 71% of the time. The paper itself calls this preliminary evidence.

**3. Separating strategy from implementation works.** With high-level guidance from the 27B policy and code written by a separate agent, better upstream ideas translate into lower validation loss and higher downstream accuracy. Against a baseline that gives the same RL recipe and compute PaperGym's paper-derived data instead of PESTO's, PESTO scores 5.3 points higher on the QA benchmark and higher on all four execution tasks.

---

## Where insight-level data still falls short

PESTO is a strong proof of concept, not a blueprint for automated discovery, and its own limits show how hard it is to grade creativity with RL. Its authors say as much: the gains "do not establish independent progress beyond human research."

- **Rubrics locked to one paper's path.** Each rubric is anchored to the route one published paper took, so it cannot cleanly adjudicate the full space of valid alternatives. In an audit of 100 triplets (a reference answer, a valid alternative and an invalid control), the rubric behaved correctly on all three for only 71. Sixteen invalid controls still scored above 0.1, and one valid alternative scored near zero. When the goal is novelty, rejecting good new ideas and rewarding plausible-sounding nonsense are both live risks.
- **Extension, not invention.** In the _AI Engram_ case study the model succeeded by proposing principled extensions to a human-designed foundation, and on 2 of the 3 NatureBench tasks it still trailed the human reference. Improving an existing architecture is a much easier step than inventing a new paradigm.
- **Small execution samples.** The QA set is large, but the execution evidence is small: seven local-guidance tasks, two fixed-objective tasks, and one open-ended case study reported as the best of eight trajectories. Claims of broader idea diversity are qualitative rather than measured across a population.

---

## Rethinking the post-training data stack

Expert-data marketplaces such as Mercor and Scale AI showed that post-training quality is bounded by the sophistication of human supervision. When labs needed cleaner code, reliable tool use and faithful domain reasoning, hiring experts to build verifiable sandboxes and atomic rubrics was the right answer.

But moving AI from tireless research assistant toward a genuine engine of scientific and engineering innovation means moving the data stack one layer upstream. Execution rubrics teach a model to finish a race once the track is laid; they do not teach it where to lay the track. By showing that decision graphs can be mined from existing human research and used as a scalable RL signal before expensive execution-grounded training, PESTO points at the next frontier of post-training: teaching models not only how to solve problems, but which problems are worth solving.

---

## Sources

- Qu, Acuna, Kautz, Salakhutdinov and Kumar, [_Training LLMs to Guide Research by Studying AI Research Papers_](https://arxiv.org/abs/2612.15445), arXiv:2612.15445, December 2026. Preprint, not peer reviewed. All PESTO figures above are from this paper.
- Jimenez et al., [_SWE-bench: Can Language Models Resolve Real-World GitHub Issues?_](https://arxiv.org/abs/2310.06770), arXiv:2310.06770.
- Merrill et al., [_Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces_](https://arxiv.org/abs/2601.11868), arXiv:2601.11868 (introduces Terminal-Bench 2.0).
- Arora et al., [_HealthBench: Evaluating Large Language Models Towards Improved Human Health_](https://arxiv.org/abs/2505.08775), arXiv:2505.08775; and [OpenAI's announcement](https://openai.com/index/healthbench/).
- Gunjal et al. (Scale AI), [_Rubrics as Rewards: Reinforcement Learning Beyond Verifiable Domains_](https://arxiv.org/abs/2507.17746), arXiv:2507.17746.
- Phan et al., [_Humanity's Last Exam_](https://arxiv.org/abs/2501.14249), arXiv:2501.14249; and [Scale AI's leaderboard summary](https://scale.com/leaderboard/humanitys_last_exam).
- TechCrunch, [Silicon Valley bets big on 'environments' to train AI agents](https://techcrunch.com/2025/09/16/silicon-valley-bets-big-on-environments-to-train-ai-agents/), September 2025.
- TechCrunch, [Mercor quintuples valuation to \$10B with \$350M Series C](https://techcrunch.com/2025/10/27/mercor-quintuples-valuation-to-10b-with-350m-series-c/), October 2025.
- Fortune, [Meta's investment in Scale AI](https://fortune.com/2025/06/13/meta-scale-ai-alexandr-wang-superintelligence-team/), June 2025.
- Contrary Research, [Mercor company profile](https://research.contrary.com/company/mercor), for the Deeptune acquisition.
