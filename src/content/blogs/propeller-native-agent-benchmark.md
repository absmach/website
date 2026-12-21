---
slug: "propeller-native-agent-benchmark"
title: "Benchmarking Propeller's Native Agent: Warm WebAssembly vs Cold Deployments on Intel TDX and Bare Metal"
description: "We ran 86,400 measured WebAssembly jobs through Propeller's native agent on a Google Cloud Intel TDX confidential VM and an 8-core bare-metal Xeon slice. Here is what compiled-code reuse, per-request deployment, concurrency and the cloud/TEE boundary actually cost."
date: "2026-12-18"
author:
  name: "Rodney Osodo"
  picture: "https://avatars.githubusercontent.com/u/28790446?v=4"
coverImage: "/img/blogs/propeller-native-agent-benchmark/cover.jpg"
ogImage:
  url: "/img/blogs/propeller-native-agent-benchmark/cover.jpg"
tags:
  - Propeller
  - WebAssembly
  - Intel TDX
  - TEE
  - Benchmark
  - Performance
  - Edge Computing
  - Confidential Computing
  - ELASTIC
category: blog
featured: false
draft: false
---

[Propeller](https://www.absmach.eu/products/propeller/) orchestrates WebAssembly workloads across the cloud–edge continuum. A central Manager decides where work goes, lightweight Proplet agents run it on the target devices, and everything talks over MQTT. As part of the [ELASTIC project](https://elasticproject.eu/) we have been asking a deceptively simple question about that native agent path:

> When the orchestration layer is real, Manager, MQTT broker, Proplet, Wasmtime, what does a request actually cost?

There are two very different cases hiding behind that question. In a **steady-state** system the compiled WebAssembly component is already resident, and every request just runs it. In a **cold** system every request also has to upload or fetch the module, compile it, instantiate it and manage a task lifecycle.

We measured both cases on two platforms that share the same Intel Xeon Gold 6526Y CPU family: a Google Cloud Intel TDX confidential VM and a bare-metal server restricted to an equivalent 8-logical-CPU slice. The campaign produced **86,400 measured jobs** across 15 compute workloads, two execution paths and three concurrency levels, with zero errors, mismatches or timeouts in the final merged dataset.

Here is what we found, how the benchmark was built, and where the numbers should - and should not - be read too far.

## At a glance

- **86,400 measured jobs** (43,200 per platform), all validated against deterministic outputs, with **zero errors**.
- On the mixed 15-function suite at concurrency `q = 4`, **GCP Intel TDX** delivered:
  - `warm_invoke`: **155.0 ms** median latency, **26.00 jobs/s**
  - `cold_task`: **216.6 ms** median latency, **16.81 jobs/s**
  - That is a **28.4% latency reduction** and **1.55× throughput** for warm invocation.
- On **uv-intel bare metal** at `q = 4`:
  - `warm_invoke`: **155.0 ms**, **24.92 jobs/s**
  - `cold_task`: **187.4 ms**, **19.33 jobs/s**
  - A **17.3% latency reduction** and **1.29× throughput**.
- Warm-path mixed-suite medians were within about **1.5%** between the two platforms at every concurrency level.
- Cold-path medians on GCP TDX were **9.1%–15.6% higher** than on uv bare metal. That is a real measured difference in these deployments, but it is **not** a pure Intel TDX hardware overhead measurement.

## What we are comparing

Propeller's native agent path has two natural execution profiles, which we named `warm_invoke` and `cold_task`.

| Property           | `warm_invoke`                                                                                                                    | `cold_task`                                                                                                 |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Task path          | A latent task is created once and precompiled; each measured job calls `POST /tasks/{id}/invoke`                                 | A normal task is created and started per job (`POST /tasks` + `/start`); the result is polled to completion |
| Code preparation   | The compiled WebAssembly component is reused from the latent precompile cache; each invocation gets a fresh `Store` and instance | The module is uploaded/transferred, compiled, instantiated and executed for every job                       |
| Lifecycle work     | Manager invocation path only; no new task lifecycle per request                                                                  | Includes Manager task persistence and task lifecycle; task cleanup happens outside the timed batch          |
| What it represents | Steady-state request handling with reusable compiled code                                                                        | Native baseline path where deployment and compilation happen on every request                               |

Both paths run the same WebAssembly components through the same Propeller stack. The comparison covers the complete deployed configurations preparation, lifecycle, isolation and resource boundaries rather than isolating one software factor such as caching or compilation.

![Mixed compute-suite median client latency across concurrency levels](/img/blogs/propeller-native-agent-benchmark/figure1-mixed-latency.png)

_Figure 1. Mixed compute-suite median client latency (ms) with 95% bootstrap confidence intervals, by concurrency `q`._

## The test environments

The two platforms were chosen to share CPU family while representing two common deployment models.

| Item               | GCP Intel TDX                                                                                                                                                | uv-intel bare metal                                                                                                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hardware / VM      | Google Cloud `c3-standard-8` Confidential VM, Intel TDX, 8 vCPU (4 cores × 2 SMT), 32 GiB RAM                                                                | 2× Intel Xeon Gold 6526Y server (32 cores / 64 threads total, 243 GiB RAM); benchmark stack pinned to logical CPUs `0,1,2,3,32,33,34,35` (4 cores + SMT siblings = 8 logical CPUs) |
| Kernel / OS        | Linux 7.0.0-1021-gcp, Ubuntu 24.04 LTS                                                                                                                       | Linux 6.8.0-1028-intel (Ubuntu)                                                                                                                                                    |
| TEE evidence       | `/dev/tdx_guest` present; TDX device reported                                                                                                                | No TEE device; bare-metal baseline                                                                                                                                                 |
| Propeller stack    | Propeller v0.6.3 Manager / Proplet / Proxy images; in-process Wasmtime (`PROPLET_EXTERNAL_WASM_RUNTIME=""`); Atom v1.0.0 + FluxMQ v1.0.0 + nginx; MQTT QoS 2 | Same stack and image versions; alternate compose subnet and ports to coexist with existing host services                                                                           |
| Workload execution | Unencrypted WASI P2 components executed by Proplet's in-process Wasmtime runtime                                                                             | Same                                                                                                                                                                               |

All components, benchmark driver, Manager, Proplet, Proxy, broker and supporting services, ran on the same host and communicated over loopback. That removes WAN and network-topology variance from the measurement, but it also means these numbers characterise the orchestration and runtime path rather than end-to-end network latency.

The TDX host ran with `PROPLET_TEE_ENABLED=false` for these unencrypted benchmark tasks; the whole VM was still the confidential execution environment. The uv-intel host was shared with other k3s and container workloads, so the benchmark containers were pinned to the CPU set above. At capture time the bare-metal host had a load average around 5–7, compared with roughly 0.5–1.7 on the GCP VM. That difference matters when interpreting the cross-platform numbers.

## Workload suite and measurement plan

We compiled 15 deterministic `wasm32-wasip2` Rust components covering numerical work, graph algorithms, data processing, compression, cryptography and clustering. Every component returns a checksum; every job result was compared with the expected output before being counted as successful.

| Function            | Workload                                                        |
| ------------------- | --------------------------------------------------------------- |
| `matrix_multiply`   | Dense matrix multiplication (448 × 448, modulo 1,000,000,007)   |
| `integer_sort`      | Heapsort over 1,200,000 pseudo-random `u32` values              |
| `prime_sieve`       | Sieve of Eratosthenes up to 20,000,000                          |
| `dijkstra`          | 40,000-node graph, binary-heap single-source shortest paths     |
| `floyd_warshall`    | 600-node dense all-pairs shortest paths                         |
| `knapsack`          | 0/1 knapsack dynamic programming, 5,000 items, capacity 20,000  |
| `edit_distance`     | Levenshtein distance on two 8,000-byte sequences                |
| `kmeans`            | k-means, 140,000 four-dimensional points, k = 12, 10 iterations |
| `nbody`             | Integer N-body simulation, 600 bodies, 80 steps                 |
| `image_convolution` | 1024 × 1024 grayscale image, 11 × 11 kernel                     |
| `pagerank`          | PageRank, 10,000 nodes, 40 edges/node, 120 iterations           |
| `json_aggregation`  | Parse and aggregate 250,000 generated JSON records              |
| `rle_roundtrip`     | 20 MiB run-length encode/decode round trip with verification    |
| `merkle_tree`       | 131,072-leaf SHA-256 Merkle tree                                |
| `pbkdf2_sha256`     | PBKDF2-HMAC-SHA-256, 80,000 iterations                          |

The full matrix followed a D3.2-aligned measurement plan:

| Parameter                  | Value                                                                                                 |
| -------------------------- | ----------------------------------------------------------------------------------------------------- |
| Concurrency `q`            | 1, 2 and 4 outstanding requests                                                                       |
| Jobs per batch `N`         | 150 (mixed batch: 10 jobs × 15 functions; individual batch: 150 jobs of one function)                 |
| Repetitions `r`            | 3 per (platform, path, population, `q`) cell                                                          |
| Populations                | 1 mixed batch + 15 individual functions = 16                                                          |
| Measured jobs per platform | 16 × 3 × 3 × 150 × 2 = **43,200**                                                                     |
| Measured jobs overall      | **86,400** across both platforms                                                                      |
| Warm-up                    | Latent tasks precompiled once per campaign; per-batch warm-up invocations excluded from measured jobs |
| Cooldown                   | 1 s between batches                                                                                   |
| Statistics                 | Pooled 450-job latencies per cell (150 × 3): median, p90, p95, p99; 95% bootstrap CI                  |
| Throughput                 | `N / batch wall time`, reported as the median of the three batch rates                                |

Client latency is the monotonic interval from HTTP request submission at the driver until the parsed response is received, including local checksum validation. No outlier trimming was applied; warm-up and startup records are excluded by design.

### The orchestration floor

One result from early smoke runs is worth calling out: a no-op Warm component still took roughly **45 ms** at the client, almost all of it Manager/MQTT/Proplet orchestration and transport overhead rather than Wasm execution. That number itself is useful, it is a floor for anything running through this stack, but it would have flattened the signal from small functions.

We therefore calibrated each workload so that its pure Wasm execution time was in the roughly **80–210 ms** range. The suite still spans short graph/structure operations through heavier sorts and sieves, but all of them are large enough to be visible above the orchestration floor.

## Results

### Mixed compute suite

The mixed batch runs all 15 functions with 10 jobs each in every 150-job batch.

| Platform            | Path          | q   | Median ms [95% CI]  | P95 ms | Throughput jobs/s [95% CI] |
| ------------------- | ------------- | --- | ------------------- | ------ | -------------------------- |
| GCP Intel TDX       | `warm_invoke` | 1   | 116.4 [115.3–118.0] | 235.0  | 8.22 [8.20–8.22]           |
| GCP Intel TDX       | `warm_invoke` | 2   | 122.4 [120.6–126.8] | 243.8  | 15.17 [15.04–15.26]        |
| GCP Intel TDX       | `warm_invoke` | 4   | 155.0 [152.2–157.4] | 263.3  | 26.00 [25.43–26.48]        |
| GCP Intel TDX       | `cold_task`   | 1   | 149.7 [148.1–151.6] | 271.2  | 6.01 [5.97–6.12]           |
| GCP Intel TDX       | `cold_task`   | 2   | 167.2 [165.7–169.4] | 293.0  | 10.97 [10.81–10.99]        |
| GCP Intel TDX       | `cold_task`   | 4   | 216.6 [210.6–224.7] | 362.6  | 16.81 [16.48–17.32]        |
| uv-intel bare metal | `warm_invoke` | 1   | 118.2 [111.0–120.3] | 240.4  | 8.06 [7.59–8.33]           |
| uv-intel bare metal | `warm_invoke` | 2   | 122.2 [114.5–126.9] | 238.3  | 15.34 [14.87–15.39]        |
| uv-intel bare metal | `warm_invoke` | 4   | 155.0 [150.5–158.3] | 282.6  | 24.92 [24.78–25.10]        |
| uv-intel bare metal | `cold_task`   | 1   | 137.2 [136.6–138.1] | 229.2  | 6.61 [6.57–6.66]           |
| uv-intel bare metal | `cold_task`   | 2   | 150.0 [147.0–152.8] | 257.2  | 11.91 [11.84–12.22]        |
| uv-intel bare metal | `cold_task`   | 4   | 187.4 [182.9–191.2] | 320.5  | 19.33 [19.17–19.64]        |

![Mixed compute-suite throughput across concurrency levels](/img/blogs/propeller-native-agent-benchmark/figure2-mixed-throughput.png)

_Figure 2. Mixed compute-suite throughput (jobs/s, median of three batch rates) with 95% confidence intervals._

Latency increased with concurrency on both platforms while throughput scaled up from `q = 1` to `q = 4`. That is the expected shape for a short-request system: more outstanding requests keep the orchestration and Wasm runtime pipelines busier, at the cost of queueing and higher tail latency.

### Warm versus cold

![Warm-invoke latency reduction versus cold-task on the mixed suite](/img/blogs/propeller-native-agent-benchmark/figure3-warm-reduction.png)

_Figure 3. Reduction in mixed-suite median client latency from `warm_invoke` relative to `cold_task`._

| Platform            | q   | Warm median ms | Cold median ms | Latency reduction | Warm jobs/s | Cold jobs/s | Throughput ratio |
| ------------------- | --- | -------------- | -------------- | ----------------- | ----------- | ----------- | ---------------- |
| GCP Intel TDX       | 1   | 116.4          | 149.7          | 22.2%             | 8.22        | 6.01        | 1.37×            |
| GCP Intel TDX       | 2   | 122.4          | 167.2          | 26.8%             | 15.17       | 10.97       | 1.38×            |
| GCP Intel TDX       | 4   | 155.0          | 216.6          | 28.4%             | 26.00       | 16.81       | 1.55×            |
| uv-intel bare metal | 1   | 118.2          | 137.2          | 13.9%             | 8.06        | 6.61        | 1.22×            |
| uv-intel bare metal | 2   | 122.2          | 150.0          | 18.5%             | 15.34       | 11.91       | 1.29×            |
| uv-intel bare metal | 4   | 155.0          | 187.4          | 17.3%             | 24.92       | 19.33       | 1.29×            |

The direction is clear and consistent: keeping a compiled component resident and invoking it removes a meaningful per-request cost. The benefit is largest at higher concurrency, where avoiding repeated preparation also avoids CPU contention between concurrent cold jobs.

The size of the gap is itself informative. Cold `q = 4` mixed-suite medians were **61.6 ms** higher than warm on GCP TDX and **32.4 ms** higher on uv bare metal. That difference includes file upload, Wasmtime compilation, instantiation, Manager task creation/persistence and task lifecycle work, not just compiler time. A production system that receives bursts of ad-hoc tasks will see a much bigger deployment bill than the steady-state path.

### GCP Intel TDX versus bare metal

| q   | Path          | GCP median ms | uv median ms | GCP median delta | GCP jobs/s | uv jobs/s | GCP throughput delta |
| --- | ------------- | ------------- | ------------ | ---------------- | ---------- | --------- | -------------------- |
| 1   | `warm_invoke` | 116.4         | 118.2        | −1.5%            | 8.22       | 8.06      | +2.0%                |
| 1   | `cold_task`   | 149.7         | 137.2        | +9.1%            | 6.01       | 6.61      | −9.1%                |
| 2   | `warm_invoke` | 122.4         | 122.2        | +0.1%            | 15.17      | 15.34     | −1.1%                |
| 2   | `cold_task`   | 167.2         | 150.0        | +11.4%           | 10.97      | 11.91     | −8.0%                |
| 4   | `warm_invoke` | 155.0         | 155.0        | −0.0%            | 26.00      | 24.92     | +4.3%                |
| 4   | `cold_task`   | 216.6         | 187.4        | +15.6%           | 16.81      | 19.33     | −13.0%               |

On the warm path the two platforms are essentially indistinguishable in this experiment: mixed-suite medians differ by at most about 1.5%, and throughput differences are small. On the cold path, GCP TDX is 9–16% slower in median latency and 8–13% lower in throughput.

We should be careful about what that does **not** mean. The GCP side is a confidential cloud VM; the uv side is a shared bare-metal host with background workloads and a much higher load average. The cold path also includes cloud VM storage, task persistence and lifecycle differences. This comparison is therefore a property of the two **deployments**, not a measurement of Intel TDX hardware overhead in isolation. A clean TEE-overhead study would need a third point (for example, a local confidential VM on the same bare-metal host) and a quieter, more controlled bare-metal baseline. We have documented that as follow-up work rather than over-claiming from this dataset.

### Individual workloads at `q = 4`

The 15 functions behave very differently once the calibration is large enough to see them through the orchestration layer.

![GCP Intel TDX individual workloads at q = 4](/img/blogs/propeller-native-agent-benchmark/figure4-gcp-individual-q4.png)

_Figure 4. GCP Intel TDX individual-workload median client latency at `q = 4` (ms), `warm_invoke` versus `cold_task`._

![uv-intel bare metal individual workloads at q = 4](/img/blogs/propeller-native-agent-benchmark/figure5-uv-individual-q4.png)

_Figure 5. uv-intel bare-metal individual-workload median client latency at `q = 4` (ms)._

A selection of the `q = 4` medians shows the spread:

| Function            | GCP warm ms | GCP cold ms | uv warm ms | uv cold ms |
| ------------------- | ----------- | ----------- | ---------- | ---------- |
| `matrix_multiply`   | 150.5       | 214.0       | 153.3      | 187.9      |
| `integer_sort`      | 257.9       | 342.5       | 253.8      | 293.8      |
| `prime_sieve`       | 184.9       | 253.8       | 158.6      | 207.8      |
| `dijkstra`          | 61.4        | 197.0       | 58.7       | 183.6      |
| `floyd_warshall`    | 227.0       | 333.3       | 314.5      | 311.0      |
| `knapsack`          | 155.9       | 234.4       | 175.7      | 202.1      |
| `edit_distance`     | 158.5       | 238.6       | 165.3      | 185.8      |
| `kmeans`            | 116.4       | 202.5       | 142.9      | 169.1      |
| `nbody`             | 155.4       | 232.1       | 179.9      | 205.2      |
| `image_convolution` | 111.7       | 201.5       | 131.3      | 171.5      |
| `pagerank`          | 60.8        | 190.1       | 101.5      | 184.3      |
| `json_aggregation`  | 108.7       | 201.1       | 107.7      | 182.5      |
| `rle_roundtrip`     | 155.0       | 209.7       | 149.7      | 177.8      |
| `merkle_tree`       | 198.0       | 279.5       | 200.6      | 232.1      |
| `pbkdf2_sha256`     | 166.0       | 252.2       | 175.8      | 205.3      |

On GCP TDX, warm medians range from about **61 ms** (`dijkstra`, `pagerank`) to **258 ms** (`integer_sort`). Cold medians range from **190 ms** to **343 ms**. Warm-invoke latency reductions range from **24.7%** (`integer_sort`) to **68.9%** (`dijkstra`): the shorter the calibrated function, the more dominant the fixed deployment/preparation cost becomes, which is exactly what you would expect.

The one value that stands out is `floyd_warshall` on uv bare metal, where warm was 314.5 ms and cold was 311.0 ms, a slightly negative 1.1% reduction. Given the function itself is long-running on that platform and the bare-metal host was shared, that is consistent with run-to-run variance dominating a relatively small preparation delta. It is a useful reminder not to read a single cell as a universal law; the aggregate mixed-suite result and the other 14 functions all point in the same direction.

## What this means for deploying Propeller

A few practical takeaways come out of the data.

1. **Use latent tasks for steady request paths.** The `warm_invoke` path is consistently faster and higher-throughput. For functions that are called repeatedly, precompiling once and invoking a resident task is a clear win.
2. **Treat cold deployment as a distinct budget.** Cold tasks are not “just a slower Wasm call”; they pay upload, compile, instantiate, persistence and lifecycle costs. A scheduler that mixes cold jobs with latency-sensitive warm traffic should separate or bound them.
3. **Concurrency helps throughput, but watch tail latency.** From `q = 1` to `q = 4`, throughput roughly triples while median latency rises; p95 climbs too. The sweet spot depends on your SLO, not just peak jobs/s.
4. **Do not use cloud-versus-bare-metal benchmarks as TEE overhead numbers.** Warm-path equality across our two platforms is encouraging, but the cold-path delta mixes TEE isolation, cloud VM effects, storage/lifecycle and shared-host load. Measure the comparison you actually need.

## Reproducing the benchmark

The benchmark harness drives the Propeller Manager HTTP API and uses the same Propeller v0.6.3 stack on both machines. The main ingredients are:

- **Workloads:** 15 Rust `wasm32-wasip2` components with deterministic outputs and expected checksums, built with a fixed release profile.
- **Runner:** a small Go matrix driver that creates latent tasks for warm invocations, creates/starts/deletes tasks for cold jobs, supports `q` workers, validates every output, records per-job JSONL, batch summaries and optional Prometheus scrapes, and can resume a partially completed matrix with `-skip-batches`.
- **Analysis:** Python scripts that merge partial runs, compute pooled quantiles and bootstrap confidence intervals, emit Markdown/CSV/JSON summaries, and generate the charts in this post.
- **Stack setup:** Docker Compose over Atom, FluxMQ, nginx, Propeller Manager, Proplet and Proxy with in-process Wasmtime, exposed on loopback; a separate override isolates the benchmark from existing services on shared hosts.

The campaign ran on a Google Cloud `c3-standard-8` Intel TDX CVM in `us-central1-a` and on the uv-intel bare-metal Xeon Gold 6526Y host. Every platform ran 288 batches (144 per path) and 43,200 measured jobs. Two transient cold-path batches, one per platform, hit a liveness race while the Proplet heartbeat interval was being corrected; those cells were rerun and the final merged data contains zero errors.

## Limitations and what comes next

We want the caveats to travel with the numbers:

- **Same-host loopback only.** No WAN or multi-node network latency is included.
- **Shared bare-metal host.** The uv-intel server hosted other workloads; the benchmark was pinned to 4 cores + SMT siblings and its load average was around 5–7 during capture, versus roughly 0.5–1.7 on the GCP VM.
- **Version alignment.** Propeller v0.6.3 bundles the Wasmtime 50 line; the earlier ELASTIC D3.2 Wasm-agent campaign used Wasmtime 25.0.3. Keep that in mind before putting the two sets of figures side by side.
- **Orchestration floor.** The warm path includes a ~45 ms fixed orchestration/MQTT QoS 2 floor; workloads were sized above it. Very small functions will be dominated by this cost.
- **Coverage.** This campaign measured unencrypted workloads through the native agent. It did not exercise the attestation/KBS/encrypted workload path, proplet-internal preparation-versus-call phase timing, a standalone direct-Wasmtime baseline, a local QEMU TDX CVM control, or the Wasm orchestration agent itself.

The natural follow-ups are a matched-version comparison with the Wasm agent, an internal host-time breakdown (preparation wait vs function call), and a local confidential-VM control on the same bare-metal host. Those would let us separate TEE overhead from cloud-VM overhead cleanly and line the native-agent numbers up with the rest of the ELASTIC D3.2 evaluation.

## Try Propeller

Propeller is open source at [github.com/absmach/propeller](https://github.com/absmach/propeller), with documentation at [propeller.absmach.eu/docs](https://propeller.absmach.eu/docs). If you are deploying WebAssembly workloads across edge infrastructure or evaluating confidential-computing platforms for them we would love to hear what your workloads look like and what you need measured next.

---

_This work was partially supported by the ELASTIC project, which has received funding from the Smart Networks and Services Joint Undertaking (SNS JU) under the European Union's Horizon Europe research and innovation programme under Grant Agreement No 101139067. Views and opinions expressed are those of the author(s) only and do not necessarily reflect those of the European Union or the SNS JU._

_Cover photo: [Brian Kostiuk](https://unsplash.com/@briankost) on [Unsplash](https://unsplash.com/photos/computer-processor-held-by-tweezers-S4jSvcHYcOs)._
