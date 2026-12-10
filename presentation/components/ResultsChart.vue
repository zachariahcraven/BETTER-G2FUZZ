<!-- The report's Figure 1: each model with the random (study 05) and UCB (study 04) schedulers. -->
<script setup>
// [name, coverage gain % random, UCB, unique bugs random, UCB]
const data = [
  ['gpt-oss-20b', 10.5, 7.4, 103, 110],
  ['Qwen3.8-27B', 5.5, 7.1, 102, 87],
  ['Llama-3.1-8B', 1.0, 2.2, 88, 105],
  ['DS-Coder-V2-Lite', 3.9, 2.4, 88, 96],
  ['Gemma-4-31B', 4.6, 6.6, 88, 86],
  ['Phi-4', 3.2, 3.3, 92, 99],
  ['Mistral-Small-3.1', 3.9, 5.9, 98, 83],
  ['Seed-Coder-8B', 1.8, 4.4, 101, 80],
  ['AFL++ (no LLM)', 0, 0, 81, 71],
]
const top = 40
const step = 29
const bottom = top + step * data.length + 8
const y = (i) => top + step * (i + 0.5) + (i === data.length - 1 ? 8 : 0)
const panels = [
  { title: 'Coverage gain over AFL++ (%)', x0: 170, x1: 490, min: -0.6, max: 12, ticks: [0, 3, 6, 9, 12], r: 1, u: 2 },
  { title: 'Unique bugs, all 15 targets', x0: 530, x1: 850, min: 66, max: 114, ticks: [70, 80, 90, 100, 110], r: 3, u: 4 },
]
const x = (p, v) => p.x0 + ((v - p.min) / (p.max - p.min)) * (p.x1 - p.x0)
</script>

<template>
  <svg class="results-chart" viewBox="0 0 860 352" role="img"
    aria-label="Coverage gain and unique bugs for each model, random versus UCB scheduler">
    <g transform="translate(170 12)">
      <path class="random" d="M6 -7 L13 0 L6 7 L-1 0 Z" />
      <text x="20" y="5">Random</text>
      <circle class="ucb" cx="106" cy="0" r="6" />
      <text x="119" y="5">UCB</text>
    </g>
    <text v-for="(d, i) in data" :key="d[0]" x="155" :y="y(i) + 5" text-anchor="end">{{ d[0] }}</text>
    <g v-for="p in panels" :key="p.title">
      <g v-for="t in p.ticks" :key="t">
        <line class="grid" :x1="x(p, t)" :x2="x(p, t)" :y1="top" :y2="bottom" />
        <text class="tick" :x="x(p, t)" :y="bottom + 17" text-anchor="middle">{{ t }}</text>
      </g>
      <text :x="(p.x0 + p.x1) / 2" :y="bottom + 39" text-anchor="middle">{{ p.title }}</text>
      <g v-for="(d, i) in data" :key="d[0]">
        <title>{{ d[0] }}: random {{ d[p.r] }}, UCB {{ d[p.u] }}</title>
        <line class="link" :x1="x(p, d[p.r])" :x2="x(p, d[p.u])" :y1="y(i)" :y2="y(i)" />
        <path class="random" :transform="`translate(${x(p, d[p.r])} ${y(i)})`" d="M0 -9 L9 0 L0 9 L-9 0 Z" />
        <circle class="ucb" :cx="x(p, d[p.u])" :cy="y(i)" r="5.5" />
      </g>
    </g>
    <line class="divider" x1="20" x2="850" :y1="y(data.length - 1) - 18" :y2="y(data.length - 1) - 18" />
  </svg>
</template>

<style>
.results-chart { width: 100%; --ucb: #2563eb; --random: #ea580c; --surface: #fff; }
.dark .results-chart { --ucb: #3b82f6; --surface: #121212; }
.results-chart text { fill: currentColor; font-size: 15px; }
.results-chart .tick { font-size: 13px; opacity: 0.7; }
.results-chart .grid { stroke: currentColor; opacity: 0.12; }
.results-chart .link { stroke: currentColor; stroke-width: 2; opacity: 0.35; }
.results-chart .divider { stroke: currentColor; stroke-dasharray: 4 4; opacity: 0.35; }
.results-chart .ucb { fill: var(--ucb); stroke: var(--surface); stroke-width: 1.5; }
.results-chart .random { fill: var(--random); stroke: var(--surface); stroke-width: 1.5; }
</style>
