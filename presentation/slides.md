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

# G2Fuzz review

```mermaid
flowchart LR
  A[LLM writes generator code] --> B[Python generators]
  B --> C[Seed files]
  C --> D[AFL++ mutates inputs and tests the target]
  D -->|Progress stalls| E[Choose a parent generator]
  E -->|LLM rewrites it| B
```

- **LLM:** creates and modifies generator programs
- **AFL++:** mutates input files and runs the target
- **Original selection:** choose the parent generator randomly

<!--
Presenter: Niklas

Build on Zach's earlier presentation

G2Fuzz introduces another level of mutation: the LLM modifies programs that generate test inputs.
When it requests a rewrite, it must select a parent generator.
The original implementation chooses randomly from the eligible candidates.
-->

---

# Can generator history improve G2Fuzz?

At a stall, which generator should the LLM rewrite?

| Original G2Fuzz | Our extension |
| --- | --- |
| Random parent selection | Selection guided by feedback |
| Choose uniformly from eligible generators | Use previous discoveries to inform the choice |

**Goal:** Improve coverage and crash discovery within the same configured fuzzing budget.

<!--
Our research question is whether previous discoveries contain useful information for making that choice.
A generator's inputs may have descendants that keep contributing useful retained inputs,
but that does not guarantee that rewriting that generator will be the best next action.

The goal is to test whether using that history improves the complete fuzzing run.
-->

---

# Our hypothesis and scope

Using generator history may improve coverage and crash discovery.

```mermaid
flowchart LR
  A[Progress stalls] --> B[Select parent generator]
  B --> C[LLM rewrites generator]
  C --> D[New seed files]
  style B fill:#2563eb,color:#fff,stroke:#2563eb
```

**Our change:** UCB selects the parent generator during an in-run mutation step.

- AFL++ keeps its existing input mutation process
- Generator mutation strategy remains random

<!--
Presenter: Niklas

Right here is where our scheduler chooses which generator the LLM should rewrite.
The rewritten generator produces new seed files, which AFL++ then mutates and tests against the target program.

The parent generator is the program being rewritten.
The mutation strategy determines the kind of rewrite requested.
Our UCB policy controls the parent choice, while strategy selection remains random.


Handoff: "That leaves the question of how to turn generator history into a selection policy. Wyatt will explain our UCB scheduler."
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
layout: two-cols
---

# Setup

**Where it runs**

- **Tempest** (MSU HPC): per campaign, 2 CPUs, 8 GB, 24 h
- **Local LLMs:** open-weight models served with vLLM on H100s (no API costs)
- **Reference:** AFL++ (cmplog) alone, with no LLM, the yardstick for coverage gain

**What we measure**

- Average edges covered per target
- Unique crashes over all 5 runs

::right::

<div class="pl-6 pt-16">

**8 driver models**

gpt-oss-20b · Qwen3.8-27B · Llama-3.1-8B · DeepSeek-Coder-V2-Lite · Gemma-4-31B · Phi-4 · Mistral-Small-3.1 · Seed-Coder-8B

**15 targets from the G2FUZZ paper**

- **UNIFUZZ:** jhead, imginfo, gdk-pixbuf-pixdata, mp3gain, mp42aac, pdftotext, tiffsplit
- **FuzzBench:** bloaty, freetype2, lcms, libpcap, vorbis, woff2
- **MAGMA:** libpng, sndfile

</div>

<!--
Benchmark suits: 
- UNIFuzz academic benchmark suits
- FuzzBench these libraries come with few starting seeds
- MAGMA tells you whether the fuzzer found actual known bugs.
-->

---

# Studies / process

| Study | What it tests                          | Campaigns              |
| :---: | -------------------------------------- | ---------------------- |
| A - 01 | Replicate the G2FUZZ paper             | 200 × 6 h, 50 × 24 h   |
| B - 05 | **Random** scheduler (G2FUZZ default): our baseline | 675 × 24 h |
| C - 04 | **UCB** scheduler                      | 675 × 24 h             |

<v-clicks>

- **Replication first:** our results agree with the direction of the paper's Table 1 in 32 of 40 cells
- **One switch:** B and C are identical except the scheduler: 9 arms (8 models + AFL++) × 15 targets × 5 runs
- **A noise ruler:** AFL++ alone runs in both studies, so its change between them is run-to-run noise
- **Failures:** Segfaults and Heap corruption. A failed campaign is rerun once and excluded after a second failure.
- **Per study:** 649 full 24 h runs, 18 with no seeds (kept as a result), 8 excluded

</v-clicks>

<!--
Why segfaults occur: G2Fuzz added code (not our code) skips AFL++ check on rejecting a queue with seeds over 1MB so generators that write large seeds crash AFL

Why heap corruption: mabey similar to the segfault reason but idk

- 1,350 campaigns in the comparison, 32,400 campaign-hours.
-->

---

# Results

<!--

-->

---

# Why it tied, and takeaways

<!--
-
-->
