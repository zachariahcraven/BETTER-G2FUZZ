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

writes generator code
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

UCB and random selection tied.

<ResultsChart />

<!--
~5 min total for the results section · Presenter: Owen

~1.5 min

How to read it: each row is a model. Orange diamond is random selection, blue circle is UCB.
Left is coverage gain over AFL++ alone, averaged (geometric mean) over the 15 targets. Right is unique bugs summed over the targets.
If UCB worked, the blue circles would sit to the right of the orange diamonds in every row. They don't.

- Coverage: UCB is ahead for 6 of 8 models, but behind for our best model, gpt-oss-20b
- Bugs: 4 models each
- For 6 of 8 models, one scheduler wins coverage and the other wins bugs
- Bottom row: AFL++ never uses a generator, and it still moved by 10 bugs between the studies. That is the noise ruler.

Every model beats AFL++ on average coverage with either scheduler, so G2Fuzz itself still helps.

If asked about gpt-oss-20b's drop (10.5% to 7.4%): most of it comes from one target, lcms. Runs there either get stuck at roughly 650 to 800 edges or reach about 1,500.
With AFL++ alone, 2 of 5 runs got stuck in the random study and none in the UCB study, which shifts the reference.
-->

---

# Is any difference real?

| Average over the 8 models   | Random | UCB  |
| --------------------------- | :----: | :--: |
| Coverage gain over AFL++    | 4.3%   | 4.9% |
| Unique bugs                 | 95     | 93   |
| LLM calls per campaign      | 177    | 176  |
| Failed calls per campaign   | 1.5    | 1.5  |

<v-clicks>

- **Coverage:** 6 of 120 model–target pairs differ at p < 0.05, and chance alone predicts 6
- **Bugs:** a gap of 2, when AFL++ alone moved by 10
- **LLM cost:** we expected smarter picks to need fewer calls, but nothing changed

</v-clicks>

<!--
~1 min

Same data, averaged over the 8 models.

The test is a Mann-Whitney U test on edges for each model and target, 5 runs against 5 runs.
8 models × 15 targets = 120 tests. At a 5% threshold, about 6 come out "significant" even if the schedulers are identical. We got exactly 6.

We also expected a better scheduler to waste less LLM time. The number of calls and the number of failures are both the same.

So there is no evidence that UCB helps, and no evidence that it hurts.
-->

---
layout: two-cols
---

# Why it tied, and takeaways

**Why it tied**

<v-clicks>

- **Coverage comes early:** in our replication, about 80% of the final coverage is reached in the first 15 minutes
- **The scheduler acts late:** it only picks after AFL++ stalls
- **Too few pulls:** about 18 picks per 24 h campaign, among about 50 generators

</v-clicks>

::right::

<div class="pl-6 pt-16">

**Takeaways**

<v-clicks>

- Our hypothesis did not hold: generator history did not improve G2FUZZ
- UCB does no harm, but it adds complexity for no gain, so we don't recommend it
- **Model benchmark:** gpt-oss-20b ranked first in coverage and bugs with both schedulers

</v-clicks>

</div>

<!--
~1.5 min

Why it tied:
- The initial generators are diverse, and their seeds open up most of the code right away. What is left for the scheduler is a small slice at the end.
- 80% is the median over the G2Fuzz campaigns in study A, where we replayed coverage over time. It holds for both the 6 h and the 24 h runs.
- Back to Wyatt's slot machines: this is like 50 machines and 18 pulls. You can't try each machine once, so UCB has little history to learn from.

Takeaways:
- This is a negative result, but a well-tested one: 1,350 campaigns of 24 h.
- The overhead of UCB is negligible. It is just extra code that doesn't pay for itself.
- The original paper mainly used GPT models through an API. We add a benchmark of 8 open-weight models that run locally. The other seven are roughly even.
-->

---

# Where could a scheduler still matter?

<v-clicks>

- **Longer campaigns:** run past 24 h, where a small coverage gain could still reach a new bug
- **Measure after the initial seeds:** compare only the coverage found once mutation starts
- **Test the mutation step itself:** does G2FUZZ need to rewrite generators during fuzzing at all?

</v-clicks>

<div v-click class="pt-8 text-xl">

**In short:** G2FUZZ's strength is its first set of generators, not which one it rewrites later.

</div>

<!--
~1 min

Our result covers 24 h campaigns. It doesn't prove that a scheduler can never help.

- After the plateau, total coverage barely moves, so unique bugs are the better thing to measure.
- Removing the initial seeds from the comparison would isolate the part that the scheduler controls.
- If random and informed choices do equally well, the next question is whether the mutation step matters at all. We didn't test that.

The last line is our interpretation of the results, not something we tested directly.

Close: "Thank you. We're happy to take questions."
-->
