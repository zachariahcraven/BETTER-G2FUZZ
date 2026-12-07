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
