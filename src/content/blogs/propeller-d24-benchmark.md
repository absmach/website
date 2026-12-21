---
slug: "propeller-d24-benchmark"
title: "Propeller vs WasmCloud vs SpinKube: Benchmarking Edge WebAssembly Orchestration"
description: "We benchmarked Propeller v0.6.4 against WasmCloud and SpinKube on steady-state resource use, cold starts, execution patterns and update-on-scale. Here is what the ELASTIC D2.4 repeat found — and how event-driven delivery, digest-revalidated caches and TCP_NODELAY changed Propeller's numbers."
date: "2026-12-21"
author:
  name: "Rodney Osodo"
  picture: "https://avatars.githubusercontent.com/u/28790446?v=4"
coverImage: "/img/blogs/propeller-d24-benchmark/cover.jpg"
ogImage:
  url: "/img/blogs/propeller-d24-benchmark/cover.jpg"
tags:
  - Propeller
  - WebAssembly
  - WasmCloud
  - SpinKube
  - Benchmark
  - Performance
  - Edge Computing
  - ELASTIC
category: blog
featured: false
draft: false
---

Edge WebAssembly orchestration has a resource problem hiding in plain sight. Running a Wasm module is cheap; running an orchestrator that can place, start, update and observe thousands of those modules on constrained devices is where the footprint and latency come from.

As part of the [ELASTIC project](https://elasticproject.eu/), we compared three very different answers to that problem: [Propeller](https://www.absmach.eu/products/propeller/), WasmCloud and SpinKube. IMEC's baseline study introduced the comparison in D2.4; AMA then repeated the measurements with the current Propeller implementation, first on v0.6.3 and then on the changes released as **v0.6.4**.

This post walks through the experiment, the results, and what changed between v0.6.3 and v0.6.4. All raw measurements, summaries and reproducibility details are archived in the ELASTIC D2.4 benchmark package.

## At a glance

- **Propeller v0.6.4 has the smallest worker footprint** in the repeat: **8.04 MiB** and **2.03 mCPU** idle, compared with WasmCloud's 21.50 MiB / 0.33 mCPU and SpinKube's 129.44 MiB / 5.11 mCPU.
- **WasmCloud still has the lightest control plane** in steady state: 14.32 mCPU and 52.95 MiB. Propeller's Atom/FluxMQ control plane used 45.90 mCPU and 167.16 MiB — far below the SuperMQ-based baseline's 1295.04 MiB, but still heavier than WasmCloud.
- **Propeller v0.6.4 is fastest for cold starts** in this local-registry repeat: **133.3 / 200.0 / 527.4 ms** uncached and **32.2 / 39.7 / 59.7 ms** cached for 1/5/25 MiB artefacts, versus roughly 1.4–2.0 s for WasmCloud and SpinKube.
- **Event-driven chunk delivery and caches transformed Propeller's tail metrics.** Cached cold starts dropped to **32–60 ms**; one-shot tasks take **28.9 ms**; repeated latent invokes take **8.7 ms**.
- **Broadcast update-on-scale now works on 5–100 devices.** With caches disabled to isolate propagation, Propeller updated 5/25/50/100 devices in **179 / 294 / 499 / 1288 ms**, with 35/35 iterations successful.
- **The trade-off is unchanged in shape:** Propeller keeps the edge worker tiny, while the broker, database and proxy live on the control-plane node. WasmCloud is the leanest control plane; SpinKube offers Kubernetes integration at the cost of a heavier worker and slower pod-based deployment.

## Three platforms, three design points

The comparison is deliberately not a race between equivalent architectures. Each platform makes a different bet about where complexity should live.

| Platform      | Control plane                                                      | Worker                                                                  | Artefact and task model                                                                                                                                           |
| ------------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Propeller** | Go Manager, Atom + FluxMQ MQTT broker, PostgreSQL, nginx and proxy | Rust Proplet with embedded Wasmtime                                     | OCI artefacts fetched by the proxy and delivered in MQTT chunks; tasks support one-shot, latent/precompiled and daemon modes; broadcast tasks update all proplets |
| **WasmCloud** | Three-node NATS JetStream cluster and wadm                         | WasmCloud host with in-process Wasmtime and an HTTP capability provider | wadm declarative application models; component/provider artefacts pulled from an OCI registry                                                                     |
| **SpinKube**  | k3s server, Spin Operator and cert-manager                         | k3s agent running containerd-shim-spin                                  | Kubernetes `SpinApp` custom resources; pods scheduled and probed through the Kubernetes API                                                                       |

Propeller puts orchestration intelligence in a central Manager and keeps the proplet small enough for constrained Linux nodes and gateways. WasmCloud leans on a lightweight publish/subscribe backbone. SpinKube turns Wasm workloads into ordinary Kubernetes workloads and inherits the Kubernetes control plane and worker stack.

That difference predicts the results before we measure anything: WasmCloud should have the smallest control plane, Propeller the smallest worker, and SpinKube the largest per-node footprint with the strongest Kubernetes integration.

## The experiment

### Infrastructure and measurement setup

SLICES-RI access was not available for the AMA repeat, so the measurements ran on equivalent lab infrastructure with the same logical CPU isolation as the baseline: a control-plane CPU set, a support-stack CPU set and a worker CPU set.

| Item                | Propeller and WasmCloud repeat                                                                                    | SpinKube repeat                                                                       |
| ------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Host                | `uv-intel`, shared 64-vCPU Intel Xeon Gold 6526Y, 243 GiB RAM, Linux 6.8.0-1028-intel                             | `elgon`, 16-vCPU AMD Ryzen 7 5700U, 22 GiB RAM, Arch Linux kernel 7.3.8               |
| Topology            | Manager pinned to CPUs 8,9; Atom/FluxMQ/PostgreSQL/nginx/proxy pinned to CPUs 10,12; Proplet pinned to CPUs 13,14 | k3d with one k3s server node and one k3s agent node                                   |
| Registry            | Local TLS OCI registry (`registry:2`) on the benchmark network                                                    | Same local TLS OCI registry                                                           |
| Monitoring          | cgroup v2 CPU and working-set memory, 1 s sampling, endpoint snapshots                                            | cgroup v2 node-container CPU and memory, 1 s sampling, endpoint snapshots             |
| Deployment boundary | Deployment command to first successful HTTP response plus a 2 s observation window                                | `SpinApp` apply to first HTTP response through `kubectl port-forward` plus 2 s window |

The local registry replaces the baseline's GitHub Packages default US region, and the shared lab hosts replace dedicated 2 vCPU / 4 GB / 20 GB SLICES-RI VMs. Those substitutions matter: absolute numbers are not directly comparable to the baseline study, and SpinKube ran on a different host from the other two platforms. The cross-platform repeat is still useful because all three used the same local-registry network path and the same metric definitions, while the version-to-version Propeller comparison keeps the Propeller stack and host constant.

### Workloads and scenarios

The OCI artefacts were padded to **1 MiB, 5 MiB and 25 MiB** as valid WebAssembly components. For cold-start and daemon scenarios we used an HTTP proxy server component served by Proplet's embedded Wasmtime runtime; for one-shot and latent patterns we used a small `greet` component; for update-on-scale we deployed a 1 MiB HTTP component and updated it to a V2 artifact serving a different response body.

| Scenario                 | What was measured                                                                                                                             |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **Steady state**         | 30 s idle window, 30 samples: control-plane and worker CPU and memory                                                                         |
| **Cold start, uncached** | 20 iterations per size for Propeller v0.6.4 with artefact and compiled-module caches disabled; 10 per size for WasmCloud and SpinKube         |
| **Cold start, cached**   | 20 iterations per size for Propeller v0.6.4 with caches enabled and each size prewarmed; 10 per size for WasmCloud and SpinKube               |
| **Execution patterns**   | 20 iterations each for one-shot, latent (precompile then 20 invokes) and daemon HTTP readiness, with Propeller's default module cache enabled |
| **Update on scale**      | Broadcast V1→V2 update on 5, 25, 50 and 100 proplets, caches disabled; 10 iterations at 5/25/50 and 5 at 100                                  |

We report **means ± standard deviations with medians** in the tables; raw JSON summaries also include p95, minimum and maximum. All cold cells succeeded (60/60 Propeller uncached, 60/60 Propeller cached, 60/60 WasmCloud and 60/60 SpinKube), all 60 pattern runs succeeded, and all 35 scale iterations succeeded.

### Software versions

The Propeller results use the changes from **PR #322**, released as **Propeller v0.6.4** (release commit `9f0e08a1107cc7e2464ed921fbc81ed0ac39a23d`, tag object `87a7b0dc73aff0b7c48399867a7bf44612b6db69`). The benchmark images were built from the PR #322 head commit `5050f5352fd8aa3ca5c192f014724f8e73ea6542`; the v0.6.4 release commit differs only in release version metadata, so the campaign was not repeated after tagging.

| Component          | Version                                                                                                               |
| ------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Propeller          | v0.6.4 (PR #322 code, commit `5050f5352fd8aa3ca5c192f014724f8e73ea6542`)                                              |
| Atom / FluxMQ      | v1.0.0 / v1.0.0                                                                                                       |
| PostgreSQL / nginx | 18.0-alpine3.22 / 1.31.5-alpine3.24                                                                                   |
| Embedded runtime   | Wasmtime 50.0.0 crate in Proplet                                                                                      |
| WasmCloud          | Host 1.9.0, wadm 0.21.0, NATS 2.11.6 (3 nodes), http-server 0.22.0                                                    |
| SpinKube           | k3d/k3s v1.31.5+k3s1, containerd 1.7.23-k3s2, Spin Operator 0.6.1, containerd-shim-spin v0.28.0, cert-manager v1.21.3 |
| Registry           | Local `registry:2` with CA-signed TLS                                                                                 |

The previous v0.6.3 repeat used the same stack with Propeller v0.6.3 (commit `80bca8d8259fd13a15c3fc2bee2a56376bb56d5c`), measured both as the stock 5 s-polling proplet and as an adapted 100 ms-polling build.

## Results

### Steady state: tiny worker, heavier control plane

![Steady-state memory footprint](/img/blogs/propeller-d24-benchmark/figure1-steady-resources.png)

_Figure 1. Steady-state memory footprint (MiB) over a 30 s idle window. Propeller v0.6.4 uses the default cache configuration; the idle window precedes any task deployment._

| Platform / configuration     | Control-plane CPU (mCPU) | Control-plane memory mean (peak) MiB | Worker CPU (mCPU) | Worker memory mean (peak) MiB |
| ---------------------------- | ------------------------ | ------------------------------------ | ----------------- | ----------------------------- |
| WasmCloud 1.9.0              | 14.32                    | 52.95 (52.95)                        | 0.33              | 21.50 (21.50)                 |
| SpinKube (k3s server)        | 7.03                     | 375.38 (379.64)                      | 5.11              | 129.44 (141.88)               |
| **Propeller v0.6.4 (total)** | **45.90**                | **167.16 (168.38)**                  | **2.03**          | **8.04 (8.04)**               |
| — Manager only               | 14.75                    | 10.13 (10.55)                        | —                 | —                             |
| — supporting stack           | 31.15                    | 157.03 (157.84)                      | —                 | —                             |

Propeller's worker is the smallest of the three by a wide margin: **8.04 MiB** idle compared with 21.50 MiB for WasmCloud and 129.44 MiB for SpinKube. That is the design goal of the Rust proplet, and it is why Propeller can run on gateway-class and constrained edge devices that would not comfortably host a Kubernetes agent.

The control-plane story is more nuanced. Atom and FluxMQ reduced Propeller's idle control-plane working set from the baseline's **1295.04 MiB** SuperMQ stack to **167.16 MiB** mean, with the Manager itself at 10.13 MiB. Most of what remains is PostgreSQL (106.06 MiB), FluxMQ (24.76 MiB), nginx (12.27 MiB), Atom (8.76 MiB) and the proxy (5.18 MiB). WasmCloud's three NATS processes plus wadm still fit in 52.95 MiB at 14.32 mCPU, so WasmCloud wins the control-plane footprint comparison; Propeller wins the worker comparison. SpinKube sits at 375.38 MiB control-plane memory and 129.44 MiB worker memory because it runs the Kubernetes stack on both sides.

A practical way to read this table is: **if the edge device is the scarce resource, Propeller's split is attractive; if the control-plane host is the scarce resource, WasmCloud is leaner.** Propeller's control-plane CPU (45.90 mCPU) is also higher than WasmCloud's 14.32 mCPU and SpinKube's 7.03 mCPU in this repeat, again because the broker, database and proxy are separate containers.

### Cold starts: polling was the old bottleneck

![Cold-start deployment latency by artifact size](/img/blogs/propeller-d24-benchmark/figure2-cold-latency.png)

_Figure 2. Cold-start deployment latency (ms, log scale) for 1/5/25 MiB artefacts. Propeller v0.6.4 uncached disables the artefact and module caches; cached prewarms both caches once per size._

**Uncached cold start (ms, mean ± stddev (median)):**

| Platform                      | 1 MiB                   | 5 MiB                   | 25 MiB                   |
| ----------------------------- | ----------------------- | ----------------------- | ------------------------ |
| WasmCloud                     | 1655.8 ± 484.1 (1509.0) | 1609.8 ± 470.4 (1447.5) | 1511.5 ± 86.9 (1522.7)   |
| SpinKube                      | 2037.7 ± 373.5 (1928.0) | 1699.6 ± 349.8 (1695.4) | 1853.5 ± 289.6 (1846.5)  |
| **Propeller v0.6.4 uncached** | **133.3 ± 8.1 (131.6)** | **200.0 ± 9.3 (201.0)** | **527.4 ± 21.9 (524.2)** |

**Cached cold start (ms, mean ± stddev (median)):**

| Platform                    | 1 MiB                   | 5 MiB                   | 25 MiB                  |
| --------------------------- | ----------------------- | ----------------------- | ----------------------- |
| WasmCloud cached            | 1647.6 ± 309.1 (1541.2) | 1539.0 ± 89.8 (1541.6)  | 1737.2 ± 343.7 (1609.6) |
| SpinKube cached             | 1774.0 ± 180.6 (1762.9) | 1401.3 ± 253.7 (1307.0) | 1542.1 ± 264.2 (1662.3) |
| **Propeller v0.6.4 cached** | **32.2 ± 2.6 (31.7)**   | **39.7 ± 4.6 (38.4)**   | **59.7 ± 7.0 (57.2)**   |

Propeller v0.6.4 is faster than both WasmCloud and SpinKube at every artefact size, both uncached and cached. The uncached numbers are dominated by the local registry fetch, proxy chunk delivery over MQTT and Wasmtime instantiation; the cached numbers remove almost all of the fetch and compilation work.

Worker memory and CPU show the same split as steady state:

| Metric (mean ± stddev)          | Propeller v0.6.4 uncached 1/5/25 MiB          | Propeller v0.6.4 cached 1/5/25 MiB            | WasmCloud uncached 1/5/25 MiB                 | SpinKube uncached 1/5/25 MiB                  |
| ------------------------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| Worker memory peak (MiB)        | 27.8 ± 5.2 / 46.4 ± 9.5 / 165.1 ± 42.4        | 21.7 ± 0.7 / 40.2 ± 2.5 / 126.6 ± 10.9        | 80.2 ± 13.0 / 93.3 ± 3.4 / 96.2 ± 2.2         | 162.5 ± 17.6 / 148.5 ± 0.6 / 171.7 ± 1.1      |
| Control-plane CPU time (core-s) | 0.066 ± 0.010 / 0.180 ± 0.016 / 0.705 ± 0.032 | 0.026 ± 0.005 / 0.028 ± 0.004 / 0.028 ± 0.004 | 0.100 ± 0.018 / 0.105 ± 0.016 / 0.104 ± 0.010 | 0.004 ± 0.002 / 0.005 ± 0.005 / 0.007 ± 0.005 |
| Worker CPU time (core-s)        | 0.152 ± 0.006 / 0.173 ± 0.007 / 0.264 ± 0.014 | 0.005 ± 0.001 / 0.010 ± 0.001 / 0.031 ± 0.006 | 7.671 ± 0.464 / 7.527 ± 0.251 / 7.955 ± 0.139 | 0.155 ± 0.032 / 0.136 ± 0.017 / 0.151 ± 0.036 |

WasmCloud's worker CPU time is much higher because the WasmCloud host compiles and instantiates the component in-process on the worker node, and on our shared 64-vCPU host the host process can use many cores. SpinKube's control-plane CPU is very low in this measurement because most of the work happens on the k3s agent, but its deployment latency is dominated by pod start and the `kubectl port-forward` probe used by the harness. Propeller's control-plane CPU is higher than SpinKube's because the proxy, broker and Manager all participate in each deployment.

The caching result is worth calling out explicitly. Propeller v0.6.4 revalidates a cached artefact before use: for registry artefacts the proplet sends the digest it holds and the proxy answers “not modified” or sends the new chunks; HTTP artefacts are revalidated with their ETag. Only artefacts with a digest/ETag and a valid Wasm header are cached. The compiled-module cache is keyed by the SHA-256 of the binary and is invalidated by binary content rather than by URL, so a new build under the same tag is not served from a stale cache entry.

### Execution patterns: TCP_NODELAY and module reuse

![Propeller execution patterns](/img/blogs/propeller-d24-benchmark/figure3-execution-patterns.png)

_Figure 3. Propeller execution-pattern latency (ms) for the v0.6.3 adapted 100 ms build and v0.6.4 default configuration; 20 iterations per pattern._

| Config                            | One-shot latency (ms)  | One-shot worker CPU (core-s) | Latent precompile ready (ms) | Latent invoke mean (ms) | Daemon ready (ms)      |
| --------------------------------- | ---------------------- | ---------------------------- | ---------------------------- | ----------------------- | ---------------------- |
| Propeller v0.6.3 adapted (100 ms) | 168.6 ± 9.2 (166.6)    | 0.087 ± 0.003 (0.086)        | 125.3 ± 21.5 (122.9)         | 50.7 ± 1.1 (50.6)       | 81.9 ± 3.8 (81.5)      |
| **Propeller v0.6.4 default**      | **28.9 ± 15.6 (23.9)** | **0.008 ± 0.021 (0.003)**    | **23.2 ± 1.8 (23.4)**        | **8.7 ± 0.6 (8.5)**     | **21.8 ± 16.4 (18.1)** |

The one-shot path is the clearest demonstration of the PR #322 changes. In v0.6.3, every non-latent start recompiled the Wasm binary, the result path could be delayed by a 100 ms monitoring attach sleep, and QoS 2 control packets could sit behind Nagle's algorithm. v0.6.4 keeps compiled modules keyed by digest, cancels the pending monitoring attach when a short task finishes, and enables `TCP_NODELAY` on the MQTT connection. One-shot latency fell from **168.6 ms** to **28.9 ms**, and repeated latent invokes fell from **50.7 ms** to **8.7 ms**. Latent precompile readiness is now **23.2 ms**, and daemon HTTP readiness is **21.8 ms**. All 20 iterations per pattern succeeded.

### Updating on scale: broadcast tasks close the old gap

![Propeller broadcast update on scale](/img/blogs/propeller-d24-benchmark/figure4-scale-update.png)

_Figure 4. Propeller v0.6.4 broadcast V1→V2 update latency and control-plane CPU time by device count, with caches disabled to isolate artifact propagation. Error bars show ± one standard deviation._

| Devices | Iterations / success | Update latency (ms)     | Control-plane CPU active (core-s) | Control-plane CPU window (core-s) | Worker CPU / device (core-s) | Control-plane peak memory (MiB) | Worker memory / device (MiB) |
| ------- | -------------------- | ----------------------- | --------------------------------- | --------------------------------- | ---------------------------- | ------------------------------- | ---------------------------- |
| 5       | 10 / 10              | 179.4 ± 3.1 (180.1)     | 0.155 ± 0.079 (0.123)             | 0.295 ± 0.108 (0.279)             | 0.158 ± 0.005 (0.159)        | 298.1 ± 27.6 (311.4)            | 19.7 ± 1.4 (20.0)            |
| 25      | 10 / 10              | 293.8 ± 20.8 (288.9)    | 0.601 ± 0.121 (0.585)             | 0.978 ± 0.147 (0.985)             | 0.220 ± 0.005 (0.219)        | 414.2 ± 10.2 (418.6)            | 21.5 ± 1.1 (21.7)            |
| 50      | 10 / 10              | 498.5 ± 37.2 (491.5)    | 0.965 ± 0.106 (0.920)             | 1.709 ± 0.226 (1.677)             | 0.234 ± 0.003 (0.234)        | 439.9 ± 14.1 (438.5)            | 22.1 ± 0.8 (22.4)            |
| 100     | 5 / 5                | 1288.4 ± 280.4 (1374.7) | 2.780 ± 0.358 (2.730)             | 4.179 ± 0.624 (3.922)             | 0.249 ± 0.007 (0.252)        | 501.2 ± 33.9 (503.5)            | 21.8 ± 0.8 (22.1)            |

This is the scenario where the baseline study had a genuine gap: Propeller could not perform a cluster-wide update at the time, so it was absent from the comparison. In v0.6.4, a broadcast task updates all proplets and the driver waits until every device serves the V2 response.

At 5 devices the update completes in **179 ms**; 25 devices take **294 ms**, 50 devices **499 ms**, and 100 devices **1.29 s** on average. All 35 iterations succeeded. The API create and start calls contribute only a few milliseconds to 129 ms on average (mean start request 7.5, 7.8, 41.8 and 129.0 ms at 5, 25, 50 and 100 devices); most of the latency is artefact propagation and component start.

Control-plane CPU grows from **0.155 core-s** at 5 devices to **2.780 core-s** at 100 devices, while worker CPU stays roughly flat at **0.16–0.25 core-s per device** and worker memory at **20–22 MiB per device**. Control-plane peak memory grows from **298 MiB** to **501 MiB** because the measurement includes the 5–100 active proplet sessions and the proxy/broker/database work of serving them; those numbers should not be compared directly with the single-proplet idle figures in the steady-state table.

For context, the baseline study reported WasmCloud cluster-wide update latency growing from **1.5 s at 5 devices to 6.4 s at 100 devices**, while SpinKube needed **5.3 s at 5 devices and 8.5 s at 25 devices** and saturated its control-plane node beyond 25 devices. Propeller's broadcast path is therefore sub-second through 50 devices and 1.29 s at 100 devices in this lab repeat. WasmCloud and SpinKube update-on-scale were not repeated on the lab hosts; those numbers are cited from the baseline and remain subject to the infrastructure caveats.

## From v0.6.3 to v0.6.4: what actually changed

The v0.6.4 release contains a focused set of performance changes from PR #322. They address different parts of the deployment path rather than a single bottleneck.

![Propeller cold-start evolution](/img/blogs/propeller-d24-benchmark/figure5-version-evolution.png)

_Figure 5. Cold-start latency evolution across the AMA repeat configurations (ms, log scale). The v0.6.4 uncached cell disables the artifact and module caches; the cached cell prewarms them._

| Propeller configuration         | 1 MiB (ms)   | 5 MiB (ms)   | 25 MiB (ms)   |
| ------------------------------- | ------------ | ------------ | ------------- |
| v0.6.3 stock (5 s polling)      | 5091.5 ± 5.4 | 5095.7 ± 4.8 | 5102.7 ± 10.3 |
| v0.6.3 adapted (100 ms polling) | 198.0 ± 17.9 | 286.3 ± 12.8 | 483.0 ± 34.1  |
| v0.6.4 uncached                 | 133.3 ± 8.1  | 200.0 ± 9.3  | 527.4 ± 21.9  |
| v0.6.4 cached                   | 32.2 ± 2.6   | 39.7 ± 4.6   | 59.7 ± 7.0    |

The headline change is that **the 5 s polling loop is gone**. Stock v0.6.3 waited up to 5 s for artefact chunks to appear, so its cold-start latency was essentially 5.1 s regardless of artefact size. The adapted 100 ms build showed that polling interval was the bottleneck; v0.6.4 replaces polling with event-driven completion notifications from the chunk handler, so the proplet wakes as soon as the last chunk arrives.

The other changes explain the rest of the table and the pattern results:

- **Digest-revalidated artefact cache.** A bounded in-memory cache (32 MiB default, 300 s TTL) serves repeated deployments without downloading chunks again, while still checking the registry layer digest (or HTTP ETag) so a new build under the same URL is fetched rather than silently reused.
- **Compiled-module cache.** Wasmtime compiled modules/components are cached by the SHA-256 of the binary, with a 32 MiB default budget and the same TTL. Repeated starts of the same binary skip recompilation; the cached module is still instantiated with fresh state per task.
- **`TCP_NODELAY` on the MQTT connection.** Control messages are small and QoS 2 needs several packets; disabling Nagle's algorithm removes a large part of the start-to-result delay for short cached components.
- **No 100 ms monitoring attach delay for short tasks.** Monitoring previously slept 100 ms before attaching to a task and could hold up result publication; v0.6.4 cancels the pending attach when the task ends while keeping daemon monitoring unchanged.
- **Proxy digest/not-modified protocol.** The proxy now understands a digest supplied by the proplet and can answer “not modified” instead of resending chunks; it also honours the requested image tag rather than always resolving `latest`.

The uncached 25 MiB cell is slightly slower in the v0.6.4 campaign than in the earlier adapted v0.6.3 run (527 ms versus 483 ms). That is run-to-run variation across separate campaigns on a shared host rather than a regression introduced by event-driven delivery; the 1 MiB and 5 MiB cells improved, and the cached 25 MiB cell drops to **59.7 ms**. We report the raw measurements as captured rather than smoothing across campaigns.

The steady-state worker also improved: idle worker CPU fell from about **4.0 mCPU** in the v0.6.3 captures to **2.03 mCPU**, and worker memory from 11.2 MiB in the adapted capture to **8.04 MiB**. This follows from lighter sysinfo/monitoring refreshes and cached discovery metadata, not from the caches, because the steady window runs before any task deployment.

## What this means for deploying Propeller

1. **Propeller is a strong fit when the worker is the bottleneck.** The proplet's 8 MiB idle footprint and low worker CPU leave room for workloads on gateways and constrained devices. Expect a heavier control-plane node: the Atom/FluxMQ/PostgreSQL/nginx stack is the price of keeping the worker small.
2. **Use the cache-aware deployment path for repeated work.** With v0.6.4, repeated deployments of the same binary can be an order of magnitude faster than uncached ones. Keep the default digest/ETag revalidation enabled so tag updates are not missed; use `PROPLET_ARTIFACT_CACHE_ENABLED=false` and `PROPLET_MODULE_CACHE_MAX_BYTES=0` only when you specifically want uncached measurements or cold-cache behaviour.
3. **Broadcast tasks are now a practical update mechanism.** Updating 5–100 devices completes in 0.18–1.29 s in this repeat, with control-plane CPU scaling roughly linearly with the number of devices. For very large fleets, watch the control-plane broker and proxy rather than the proplet CPU.
4. **Choose WasmCloud when the control plane is the scarce resource.** WasmCloud had the lowest idle control-plane memory and CPU in the repeat and its declarative model is mature. Its cold-start and worker CPU costs were higher than Propeller's in this setup.
5. **Choose SpinKube when Kubernetes integration matters more than footprint.** SpinKube gives you Kubernetes CRDs, scheduling and tooling, at the cost of a heavier worker and slower pod-based deployment in this experiment.

## Reproducibility

The benchmark package contains the runner scripts, per-iteration JSONL files, summary JSON, environment manifests and a SHA-256 manifest:

- Propeller v0.6.4 results: `propeller-pr322-cached/`, `propeller-pr322-uncached/` and `propeller-scale-pr322/` in the D2.4 result package.
- Previous v0.6.3 repeat: `propeller-stock/`, `propeller-adapted/` and `propeller-scale/`.
- Reference WasmCloud and SpinKube repeats: `wasmcloud/` and `spinkube/`.
- Aggregation and figures: `d2.4/analysis/generate_report.py` and the generated Markdown/CSV tables; all raw files are checksummed in `SHA256SUMS`.

Propeller v0.6.4 source is at [github.com/absmach/propeller](https://github.com/absmach/propeller); the release commit is `9f0e08a1107cc7e2464ed921fbc81ed0ac39a23d` and the benchmarked PR #322 head is `5050f5352fd8aa3ca5c192f014724f8e73ea6542`.

## Limitations and threats to validity

We want the caveats to travel with the numbers:

- **Lab hosts, not SLICES-RI VMs.** Propeller and WasmCloud ran on a shared 64-vCPU host and SpinKube on a separate 16-vCPU host. CPU sets isolated the main groups, but the hosts are not identical to the baseline's dedicated 2 vCPU / 4 GB / 20 GB VMs, and the shared host had background load during parts of the campaign.
- **Local registry, not GitHub Packages.** All three platforms pulled from a local TLS registry on the benchmark network. That makes the cross-platform repeat consistent, but absolute cold-start times are much lower than a WAN registry path and are not directly comparable to the baseline study.
- **Different measurement implementations.** Propeller and SpinKube used cgroup v2 CPU and working-set memory; WasmCloud used `/proc` process-tree CPU and RSS. WasmCloud's worker CPU number includes in-process compilation on the shared host and should not be read as a pure runtime cost.
- **Sample sizes.** Propeller cold cells used 20 iterations; WasmCloud and SpinKube cold cells used 10 per cell; the 100-device scale cell used 5 iterations (10 at 5/25/50). All runs are included in the raw data and no failed runs were discarded.
- **Scale comparison is partial.** WasmCloud and SpinKube update-on-scale numbers come from the baseline study and were not repeated on the lab hosts; they used different infrastructure. Propeller's scale cell disabled caches to isolate artifact propagation, so it does not represent a cache-warm repeated update of the same V2 artifact.
- **No energy or physical edge hardware.** These are virtualised/lab measurements of latency, CPU and memory, not power or real radio/edge-device measurements.

## Try Propeller

Propeller is open source at [github.com/absmach/propeller](https://github.com/absmach/propeller), with documentation at [propeller.absmach.eu/docs](https://propeller.absmach.eu/docs). If you are running WebAssembly workloads across edge infrastructure, or evaluating lightweight orchestrators for constrained devices, we would love to hear what your workloads and constraints look like.

---

_This work was partially supported by the ELASTIC project, which has received funding from the Smart Networks and Services Joint Undertaking (SNS JU) under the European Union's Horizon Europe research and innovation programme under Grant Agreement No 101139067. Views and opinions expressed are those of the author(s) only and do not necessarily reflect those of the European Union or the SNS JU._

_Cover photo: [Taylor Vick](https://unsplash.com/@tvick) on [Unsplash](https://unsplash.com/photos/cable-network-M5tzZtFCOfs)._
