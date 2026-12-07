---
theme: seriph
title: "Extending G2Fuzz: Implementing Thoughtful Generator Selection"
info: CSCI 591 final project talk (25 min)
class: text-center
transition: slide-left
mdc: true
---

# Extending G2Fuzz

## Implementing Thoughtful Generator Selection

Owen Cool · Zachariah Craven · Wyatt Olson · Niklas Reiswig

CSCI 591 · December 8, 2026

---

# Goal

<!--
4 min · Presenter: TBD

Topics from the outline:
- G2FUZZ: an LLM writes Python generators whose files become AFL++'s seeds
- When AFL++ stalls, G2FUZZ mutates one generator, chosen uniformly at random
- The gap: generator selection is unexplored; some generators matter more than others
- Our question: does a thoughtful choice (a multi-armed bandit) reach coverage faster?
- Hook: 1,350 campaigns of 24 h, and no difference
-->

---

# The UCB scheduler

<!--
5 min · Presenter: TBD

Topics from the outline:
- Bandit framing: arm = generator, pull = mutating it
- The arm pool changes during the run (new children, invalid children)
- Utility: Δp(g), the unique paths from seeds g produced, traced through AFL++'s seed names, log-normalized to 0–1
- Exploitation term Q(g): own utility plus children's, averaged over 1 + |C(g)|
- Exploration term: c · √(ln N / (1 + |C(g)|)), with c = 1
- Invalid child generators count against the parent (penalty for fragile generators)
- Worked example from one campaign: which generators UCB picked and why
-->

---

# Setup

<!--
4 min · Presenter: TBD

Topics from the outline:
- Tempest (MSU HPC) and Slurm: one job per campaign (2 CPUs, 8 GB)
- Open-weight models served locally with vLLM on H100s, so no API costs
- 8 driver models: gpt-oss-20b, Qwen3.8-27B, Llama-3.1-8B, DeepSeek-Coder-V2-Lite, Gemma-4-31B, Phi-4, Mistral-Small-3.1, Seed-Coder-8B
- 15 targets from the G2FUZZ paper, at the oldest available versions
- AFL++ (cmplog) alone as the no-LLM baseline
- Metrics: mean edges per cell, unique crashes over all runs
-->

---

# Studies / process

<!--
4 min · Presenter: TBD

Topics from the outline:
- Replication first: our setup agrees with the direction of the paper's Table 1 (32 of 40 cells)
- Baseline (random selection) vs. experiment (UCB): identical except the scheduler
- 24 h per campaign, 5 campaigns per target–model pair
- AFL++ alone runs in both studies, so its change is run-to-run noise
- Failures: two upstream afl-fuzz crash bugs (G2F-1, G2F-3); a failed campaign is rerun once, and excluded after a second failure
- Campaigns whose generators made no seeds are kept as a result
-->

---

# Results

<!--
5 min · Presenter: TBD

Topics from the outline:
- Figure 1: coverage gain over AFL++ per model, UCB vs. random, with no clear distinction
- Bugs: per model, UCB and random split the wins, and no difference is statistically significant
- Big per-target swings are noise: runs land on two coverage levels (imginfo, lcms)
- LLM calls and failures: no reduction with UCB (our intuition was wrong)
- Side result, a model benchmark: gpt-oss-20b clearly outperforms; the rest are roughly even
-->

---

# Why it tied, and takeaways

<!--
3 min · Presenter: TBD

Topics from the outline:
- Initial seeds give most of the coverage; G2FUZZ's lead appears immediately
- Fuzzing plateaus at about 15 minutes; the scheduler only acts after that
- Few decisions: about 18 per 24 h campaign, among about 50 generators
- UCB doesn't hurt, but adds overhead, so we don't recommend it
- Future work: a scheduler for long campaigns past the plateau; measuring coverage beyond the initial pool; repository refactoring for reuse
-->
