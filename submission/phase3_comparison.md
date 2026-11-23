# Phase 3 — Comparison Writeup

Copy this file to `submission/phase3_comparison.md`, fill in every answer slot, and commit it:

```bash
cp phase-3-mapreduce-spark/comparison_template.md submission/phase3_comparison.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or images freely.

Numbers in section 1 must **match `submission/phase3_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only (e.g. `12`, `20.3`, `0.041`).

| | Value |
|---|---|
| Map tasks in the cloud job (`mapreduce.num_splits`) | <!--answer:num_map_tasks-->12<!--/answer--> |
| Reduce tasks in the cloud job (`mapreduce.num_reducers`) | <!--answer:num_reduce_tasks-->4<!--/answer--> |
| Cloud MapReduce wall time, seconds (`mapreduce.cloud_elapsed_s`) | <!--answer:cloud_elapsed_s-->39.1<!--/answer--> |
| Local single-process wall time, seconds (`mapreduce.local_elapsed_s`) | <!--answer:local_elapsed_s-->0.012<!--/answer--> |
| Spark wall time for the `collect`, seconds (`tfidf.spark_elapsed_s`) | <!--answer:spark_elapsed_s-->5.6<!--/answer--> |
| Number of **stages** in the Spark job (read off notebook 2b / 3a) | <!--answer:num_stages-->4<!--/answer--> |
| Task **retries** you counted in your `--chaos` run (0 if none happened) | <!--answer:chaos_retries-->10<!--/answer--> |

**Explain the timings.** The three wall times above cover the same 60 documents, but not the
same job: the single-process run and the cloud MapReduce are *the same word count*; Spark's
time is for *TF-IDF*, which is more work (two `reduceByKey`s and a `join`). Rank the three and
explain what each is spending its time on. Say which comparison is like-for-like, and what the
Spark number — a heavier job, on one machine — tells you about where the cloud job's time goes.
(~80 words)

<!--answer:timing_explanation-->
Fastest to slowest: local word count (0.012 s), Spark TF-IDF (5.6 s), cloud MapReduce (39.1 s). The like-for-like pair is local vs cloud: the same word count on the same 60 documents. Locally it is pure computation in one process. The cloud job spends almost all its time on coordination: Workflows making 16 authenticated HTTP calls (plus retries and backoff in the chaos run), function cold starts, about 65 Cloud Storage reads/writes for inputs, shuffle files and outputs, and the barrier waiting for the slowest mapper. Spark does more work (two reduceByKeys and a join) yet finishes in 5.6 s on one machine, mostly JVM/worker start-up and scheduling. So the cloud job's time is overhead, not arithmetic: on a corpus this small, distribution costs far more than it saves.
<!--/answer-->

**What the counts tell you.** From your stage count: how many shuffles did the Spark job have,
and which operations in `spark_tfidf.py` caused them? From your retry count: roughly what
fraction of the 16 task attempts was retried, and is that what `--chaos 0.3` should produce?
(~50 words)

<!--answer:counts_interpretation-->
4 stages means 3 shuffles, caused by the reduceByKey in term_freq, the reduceByKey in doc_freq, and the join in build_tfidf_rdd. The 10 retries on 16 tasks mean 26 attempts, of which 38% failed. That is roughly what --chaos 0.3 should produce: each attempt fails with probability 0.3; the gap is random variation over only 26 attempts.
<!--/answer-->

---

## 2. Spark: transformations, actions, lineage

**Transformations vs actions.** Go through `spark_tfidf.py` and the notebook's Spark cells.
Name each RDD operation and say whether it is a transformation or an action. What happened
when you ran `build_tfidf_rdd` — and what happened when you ran `collect`? (~60 words)

<!--answer:transformations_vs_actions-->
parallelize only creates the source RDD from the driver's list, lazily. Transformations (they only extend the lineage): flatMap and reduceByKey in term_freq, map and reduceByKey in doc_freq, then map, join and map in build_tfidf_rdd. Action: collect. Running build_tfidf_rdd returned instantly and computed nothing; toDebugString just printed the recorded graph. Calling collect made Spark cut that lineage into 4 stages at the shuffle boundaries, run them as tasks and send the rows back to the driver.
<!--/answer-->

**Lineage and recovery.** Using the lineage you printed in 2b and the timeline in 3a: if the
worker holding one output partition of the *first* `reduceByKey` died, what would Spark have
to recompute, and what could it reuse? Name the stage or shuffle boundary where the recovery
starts. (~50 words)

<!--answer:lineage_recovery-->
The first reduceByKey's output (ShuffledRDD in term_freq) is the boundary between stage 0 and the stages that read it. If the worker holding one of its partitions died, Spark would re-run only that partition's reduce task, re-fetching its slice of the stage-0 shuffle files from the surviving nodes, and then the downstream tasks for that partition (doc_freq, join, map). Other partitions and the stage-0 map output are reused; only stage-0 map outputs that were on the dead worker would be re-run.
<!--/answer-->

---

## 3. Your cloud MapReduce, mapped onto Hadoop

Name the GCP service or file that played each role (one line each):

- **JobTracker** (schedules tasks, waits for the map phase, retries failures):
  <!--answer:role_jobtracker-->Cloud Workflows: the mr-wordcount workflow defined in workflow.yaml.<!--/answer-->
- **Workers** (run your map and reduce code):
  <!--answer:role_workers-->The mr-worker Cloud Run function (gen 2), code in main.py, invoked once per map or reduce task.<!--/answer-->
- **HDFS** (holds inputs, shuffle files, outputs):
  <!--answer:role_hdfs-->Cloud Storage: the eurecomgpt-514200-eurecomgpt bucket, with `<job>/input/`, `<job>/shuffle/` and `<job>/output/` prefixes.<!--/answer-->
- **Partitioner** (decides which reducer owns a key):
  <!--answer:role_partitioner-->partition() in mapreduce.py: crc32(word) % num_reducers, a hash that is stable across machines.<!--/answer-->

**The barrier.** There is no explicit "wait for all mappers" step in `workflow.yaml`. Where,
exactly, is the barrier between the map and reduce phases — which construct provides it?
(~30 words)

<!--answer:barrier_location-->
The barrier is the map_phase parallel step itself: a parallel step only completes when every branch has finished, so reduce_phase, the next step, cannot start until the last mapper (including its retries) is done.
<!--/answer-->

**Idempotence.** The workflow retries a task that failed. Why is that safe with the worker as
written, and what would go wrong if `run_map` *appended* its pairs to the shuffle file instead
of overwriting it? (~60 words)

<!--answer:idempotence-->
Each task is a pure function of its input: a map task always reads the same split and writes the same files, shuffle/split-i/part-r.json, with the same content, overwriting any previous attempt; a reduce task overwrites output/part-r.json. Re-running a task, even one that crashed halfway or actually finished before a timeout, gives the same final state. If run_map appended instead, a retried map would add its pairs twice, reducers would double-count those words, and the result would no longer match the local reference.
<!--/answer-->

**The chaos run.** What did you see in the execution log and in Logs Explorer when you ran
with `--chaos 0.3`? Did the job still succeed, and was the final answer still identical to the
local reference? (~50 words)

<!--answer:chaos_observations-->
The chaos run still SUCCEEDED, in 39.1 s versus 26.5 s without chaos, and the result was identical to the local reference (2221 words, matches_local true). The workflow's own log only shows ACTIVE then SUCCEEDED, but Logs Explorer shows the mr-worker service answering 10 requests with HTTP 503 (simulated worker crash); each was retried by the try/retry policy, which explains the extra time.
<!--/answer-->
