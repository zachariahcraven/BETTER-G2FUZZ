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

# Exploit or explore?

Three slot machines, 12 pulls so far. Which one do you pull next?

| Machine | Pulls | Average payout |
| :-----: | :---: | :------------: |
| A       | 10    | 60¢            |
| B       | 2     | 40¢            |
| C       | 0     | ?              |

<v-clicks>

- **Exploit:** pull A, the best you know of
- **Explore:** pull B or C, because two pulls (or none) tell you almost nothing
- Each pull you spend learning is a pull you don't spend winning

</v-clicks>

<!--
~8 min total for the UCB section · Presenter: Wyatt
-->

---

# G2FUZZ Relation

When AFL++ stalls, G2FUZZ must pick one generator to mutate.

| Slot machines        | G2FUZZ                                   |
| -------------------- | ---------------------------------------- |
| Machine (arm)        | Generator $g$                            |
| Pull                 | Mutate $g$ with the LLM                  |
| Payout               | New paths found from the seeds $g$ wrote |
| Total pulls $N$      | Mutations so far in the campaign         |

<v-click>

Two differences from the casino:

- The pool of arms grows: each mutation adds a child generator
- Some children are invalid (they crash or write no files)

</v-click>


---

# The UCB score

Pick the generator with the highest score:

<div class="text-2xl py-8">

$$
\text{UCB}(g)=\frac{U_{seed}(g)+\sum_{c\in C(g)}U_{seed}(c)}{1+|C(g)|}+c_{explore}\cdot\sqrt{\frac{\ln(N)}{1+|C(g)|}}
$$

</div>

<v-click>

<div class="text-2xl py-8">

$$
U_{seed}(x) = \begin{cases} 0 & \text{if } \Delta p_{max}=0 \text{ or } \Delta p(x)=0 \\ \frac{\ln(1+\Delta p(x))}{\ln(1+\Delta p_{max})} & \text{otherwise} \end{cases}
$$

</div>

</v-click>

<!--
- Payout: Δp(g), the unique paths found from seeds g produced. We trace them through AFL++'s seed names, then log-normalize to 0–1.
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
