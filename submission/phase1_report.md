# Phase 1 — Comparison Report

Copy this file to `submission/phase1_report.md`, fill in every answer slot, and commit it:

```bash
cp phase-1-echo-bot/report_template.md submission/phase1_report.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or images freely.

Numbers must **match `submission/phase1_report.json`** exactly — that file is produced by
`measure.py` and is what your figures are checked against. Copy them across; do not retype from
memory.

---

## 1. Setup facts

**Your image size**, in MB, from `gcloud artifacts docker images list` (number only, e.g. `142`):

<!--answer:image_size_mb-->
48
<!--/answer-->

**The custom VPC and subnet you created** (names only):

<!--answer:vpc_name-->
echo-net
<!--/answer-->

<!--answer:subnet_name-->
echo-subnet
<!--/answer-->

---

## 2. Measurements

Copy these from `submission/phase1_report.json`. Cold is `cold_ms`; warm median is
`stats.median`. Numbers only, in milliseconds (e.g. `812.4`).

| Platform | Cold (ms) | Warm median (ms) |
|---|---|---|
| IaaS VM | <!--answer:vm_cold_ms-->242.7<!--/answer--> | <!--answer:vm_warm_median_ms-->211.8<!--/answer--> |
| Cloud Run | <!--answer:cloudrun_cold_ms-->1704.4<!--/answer--> | <!--answer:cloudrun_warm_median_ms-->378.4<!--/answer--> |
| Cloud Function | <!--answer:function_cold_ms-->1416.1<!--/answer--> | <!--answer:function_warm_median_ms-->123.4<!--/answer--> |

Include your histogram or plot of the warm distribution below (an image, or the ASCII chart
`measure.py` prints). This is read by a human, not the grader:

<!--answer:latency_plot-->
Warm-request latency histogram (20 sequential GETs per platform, from measure.py):

```
IaaS VM (n=20, min 209.3 / median 211.8 / max 231.7 ms)
      <150 ms |                                0
   150-250 ms | ############################## 20
   250-400 ms |                                0
   400-700 ms |                                0
      >700 ms |                                0

Cloud Run (n=20, min 118.2 / median 378.4 / max 659.9 ms)
      <150 ms | ############################## 10
   150-250 ms |                                0
   250-400 ms |                                0
   400-700 ms | ############################## 10
      >700 ms |                                0

Cloud Function (n=20, min 117.9 / median 123.4 / max 633.2 ms)
      <150 ms | ############################## 16
   150-250 ms |                                0
   250-400 ms |                                0
   400-700 ms | ########                       4
      >700 ms |                                0
```

The VM has no real cold start (its container never stops): its first request (242.7 ms) is only slightly slower than its warm median (211.8 ms), and its warm samples are very stable (209-232 ms). The two serverless paths behave differently: most of their warm requests are faster than the VM's (about 120 ms), most likely because the *.run.app endpoints terminate the connection at a nearby Google front end and ride Google's backbone, while the VM is reached over plain HTTP straight to its us-central1 IP (urllib opens a new connection for every request, so each one pays a TCP handshake plus the round trip to the US). But both serverless paths also show a second cluster around 630 ms (10 of 20 requests for Cloud Run, 4 of 20 for the function). For Cloud Run, this bimodal shape is why its median (378.4 ms) falls between the two clusters and ends up above the VM's; for the function, most samples sit in the fast cluster, so its median (123.4 ms) is the lowest of the three.
<!--/answer-->

---

## 3. Per-platform analysis

**Scaling behaviour.** Imagine requests arriving one at a time, then ten at once, then a
hundred. For each of the three platforms, answer concretely:

- Does anything get created automatically to absorb the load — and if so, *what* exactly?
  (One platform here creates nothing at all.)
- What is the hard limit, and where does it come from — a flag you passed yourself, or the
  size of the machine you picked?

(~80 words. Your `--machine-type=e2-micro` and `--max-instances=3` are both concrete answers
to the second question.)

<!--answer:scaling_behaviour-->
**VM:** nothing is created automatically. One e2-micro (2 shared vCPUs, 1 GB) runs one container; ten or a hundred simultaneous requests queue on gunicorn's single worker with 8 threads. The hard limit is the machine I picked (`--machine-type=e2-micro`); scaling means resizing it or adding VMs and a load balancer by hand. **Cloud Run:** new instances of my container image are started on demand (each can take up to 80 concurrent requests by default), from 0 up to the cap I set with `--max-instances=3`; beyond that, requests queue and are eventually rejected. **Function:** same mechanism, but each instance handles one request at a time (`maxInstanceRequestConcurrency: 1`), so ten simultaneous requests need ten instances; the limit is the function's default max-instances (100), not a flag I set.
<!--/answer-->

**Deployment effort.** What did you have to build, configure and maintain to get each of the
three running? (~100 words)

<!--answer:deployment_effort-->
**VM (most effort):** I built a custom VPC, a subnet and two firewall rules targeting the `echo-http` tag, granted the VM's service account read access to Artifact Registry, SSHed in, installed Docker, configured registry authentication and ran the container with a restart policy. I also own everything afterwards: OS and Docker patching, monitoring, restarts, and the billed external IP. **Cloud Run:** I wrote a multi-stage Dockerfile and built and pushed the image (through Cloud Build, after a direct `docker push` from Cloud Shell kept failing and the build service account needed an extra IAM role), then a single `gcloud run deploy`; Google handles HTTPS, scaling and the OS. **Function (least effort):** no Dockerfile at all, just the source folder, a runtime and an entry point; Google builds the container for me.
<!--/answer-->

---

## 4. Why do two of your three numbers look alike?

With Cloud Run and your Function both deployed, run `gcloud run services list` and paste the
**complete output** here, unedited:

<!--answer:run_services_list-->
```
✔
SERVICE: echo
REGION: us-central1
URL: https://echo-123361282490.us-central1.run.app
LAST DEPLOYED BY: service-123361282490@gcf-admin-robot.iam.gserviceaccount.com
LAST DEPLOYED AT: 2026-11-22T16:09:27.174324Z

✔
SERVICE: echo-bot
REGION: us-central1
URL: https://echo-bot-123361282490.us-central1.run.app
LAST DEPLOYED BY: yasmine.gharsallah.fr@gmail.com
LAST DEPLOYED AT: 2026-11-22T16:08:09.626194Z
```
<!--/answer-->

Now explain what that output tells you about how your Function is actually being run, why its
cold start resembles Cloud Run's so closely, and what — if anything — genuinely differs between
the two deployment paths. (~120 words)

<!--answer:convergence_explanation-->
The list shows two Cloud Run services: `echo-bot`, deployed by me, and `echo`, my Cloud Function, deployed by the Cloud Functions service agent (`gcf-admin-robot`). A gen-2 Cloud Function *is* a Cloud Run service: `gcloud functions deploy` uploads my source, Cloud Build turns it into a container image with Google's Python buildpack (stored in the `gcf-artifacts` repository) and deploys that image to Cloud Run. Both cold starts therefore pay the same steps (allocate an instance, start the container, boot Python, import Flask), which is why they are close (1704.4 ms vs 1416.1 ms) and both far above the VM. What genuinely differs: who builds the image (my Dockerfile vs buildpacks, so only on Cloud Run do I control the base image and size), the server process (gunicorn vs the Functions Framework), and the defaults: the function gets one request per instance, 0.17 vCPU, 256 MB and a 60 s timeout, while my Cloud Run service gets 80 concurrent requests per instance, 1 vCPU and 512 MB.
<!--/answer-->
