# Phase 2 — Reflection: where does parallelism stop helping?

Copy this file to `submission/phase2_reflection.md`, fill in every answer slot, and commit it:

```bash
cp phase-2-tiny-gpt/reflection_template.md submission/phase2_reflection.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or your threading plot freely.

Numbers in section 1 must **match `submission/phase2_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Your measurements

| | Value |
|---|---|
| Naive attention, ms (`attention.naive_ms`) | <!--answer:attn_naive_ms-->258.143<!--/answer--> |
| Vectorized attention, ms (`attention.vectorized_ms`) | <!--answer:attn_vectorized_ms-->1.048<!--/answer--> |
| CPU training, ms for 100 steps (`devices.cpu_ms`) | <!--answer:cpu_ms-->439353.2<!--/answer--> |
| GPU training, ms for 100 steps (`devices.gpu_ms`) | <!--answer:gpu_ms-->13106.6<!--/answer--> |
| Final training loss (`training.final_loss`) | <!--answer:final_loss-->1.472<!--/answer--> |

**The thread sweep.** Give your four timings from `threads` — 1, 2, 4 and 8 threads — and say
which count was fastest. (verbatim: the numbers, in order)

<!--answer:thread_sweep-->
1 thread: 3482.973 ms, 2 threads: 2201.988 ms, 4 threads: 2670.58 ms, 8 threads: 2705.952 ms. Fastest: 2 threads.
<!--/answer-->

---

## 2. Intra-node parallelism, three ways

**Why vectorizing wins.** Both attention implementations do the same arithmetic and produce the
same result (the unit test checks that). Explain where the naive version's time actually goes,
and what the vectorized one does differently — in terms of the machine, not the Python.
(~70 words)

<!--answer:vectorization_why-->
The naive version runs two nested Python loops over T x T = 65,536 query/key pairs (twice: once for the scores, once for the weighted sum of V), so almost all of its time goes to the interpreter: bytecode dispatch, a function call and temporary objects for every tiny 64-element operation, and scalars handled one at a time. The vectorized version makes a few calls (Q @ K^T, weights @ V) into compiled BLAS, which streams through cache-friendly blocks with SIMD (AVX/FMA) instructions that process several floats per instruction: 258.143 ms down to 1.048 ms, about 246x.
<!--/answer-->

**Where the thread curve flattens, and why.** Using your sweep: more threads stopped helping —
or started hurting — at some point. Say where, and give the reason. Your Colab runtime's vCPU
count is part of the answer; so is what the threads have to coordinate on. (~80 words)

<!--answer:threading_plateau-->
Going from 1 to 2 threads helped (3483 to 2202 ms, 1.58x), but 4 and 8 threads were slower than 2 (21% and 23% worse). The Colab runtime has only 2 vCPUs, so beyond 2 the extra threads do not get extra cores: they time-share the same two, and every intra-op parallel region (each matmul, each layer, forward and backward) still has to split work, synchronise at a barrier and share caches and memory bandwidth. Past the core count that coordination is pure overhead. Even 2 threads gave less than 2x because part of each step is serial (see section 3).
<!--/answer-->

**What made the GPU faster.** The model, the data and the step count were identical; only the
device changed. Say what about a transformer training step suits a GPU, and name one workload
that would *not* see this speed-up. (~70 words)

<!--answer:gpu_why-->
A transformer training step is dominated by large dense matrix multiplications (Q/K/V and output projections, attention scores, the MLP, and their gradients): millions of independent multiply-adds with the same instruction, exactly what a GPU's thousands of SIMT cores and high memory bandwidth are built for. 100 steps took 439 s on the CPU and 13.1 s on the T4 (33.5x). A workload that would not benefit: the Phase 1 echo bot, or generating text one token at a time with batch size 1, where each step is tiny, sequential and dominated by Python and kernel-launch overhead rather than arithmetic.
<!--/answer-->

---

## 3. The question

**Where does parallelism stop helping, and why?** Pull the three experiments together. Your
answer should distinguish the *kinds* of limit you met — work that cannot be divided, hardware
you do not have, coordination that costs more than it saves, data that has to move — and say
which one bound each experiment. One concrete number from section 1 per claim. (~150 words)

<!--answer:parallelism_limit-->
Each experiment hit a different kind of limit. Vectorization had none in reach: the work is perfectly divisible and the hardware has SIMD units, so removing interpreter overhead gave 246x (258.143 to 1.048 ms). Threads hit two limits. First, work that cannot be divided: 2 threads gave only 1.58x, which by Amdahl's law means roughly 26% of each step is serial (Python, batch sampling, small ops not worth splitting). Second, hardware I do not have: with 2 vCPUs, 4 and 8 threads (2671 and 2706 ms) were slower than 2 (2202 ms), so coordination cost more than it saved. The GPU gave a large 33.5x (439353 vs 13107 ms per 100 steps), but about 131 ms per step is still slow for a 5M-parameter model: with a small batch (32 x 256 tokens) the T4 is likely starved, its time going to kernel launches, Python and moving each batch from host to device rather than arithmetic, so data movement and overhead bound it.
<!--/answer-->

**What you would measure next.** One experiment this phase did not run that would sharpen the
answer, and what result would change your mind. (~50 words)

<!--answer:next_experiment-->
Sweep the batch size (16, 64, 256) on both CPU and GPU and compare time per training sample. If the GPU speed-up grows well beyond 33.5x as batches get bigger, the GPU was starved by small batches and launch/transfer overhead; if it stays flat, the limit is raw compute and my explanation above is wrong.
<!--/answer-->
