---
published: true
tags: [operations, performance]
lastUpdated: 2026-07-09
---
# Performance analysis

Two methodologies cover most incidents: the 60-second checklist for triage (what is obviously wrong right now) and the USE method for systematic coverage (what did the checklist miss). Run the checklist first; it is ordered so that each command narrows the search. Capture the output as you go, the same evidence rule as [[incident-response]]: most mitigations destroy the state you are looking at.

## Linux 60-second analysis

| # | Command | Shows | Red flags |
| --- | --- | --- | --- |
| 1 | `uptime` | Load averages, 1/5/15 min | Compare the three: rising means it is getting worse, falling means you missed it. Load counts runnable *and* uninterruptible tasks, so high load is CPU or disk, not proof of either |
| 2 | `dmesg -T \| tail` | Kernel ring buffer | OOM kills, TCP SYN drops, IO errors, hung task warnings. Ten seconds to check, embarrassing to find last |
| 3 | `vmstat -SM 1` | System-wide: run queue, memory, swap, IO, CPU | `r` > CPU count (saturation), `si`/`so` nonzero (swapping), high `sy` (kernel time, often IO or lock churn), `us+sy+id` not adding up to what `wa` and `st` claim |
| 4 | `mpstat -P ALL 1` | Per-CPU breakdown | One hot CPU with the rest idle: single-threaded bottleneck or interrupt/softirq concentration (`%irq`, `%soft` pinned to one core is a network story, not an application one) |
| 5 | `pidstat 1` | Per-process CPU, rolling | Which process, and the user/system split. Rolling output beats `top` for evidence: nothing clears the screen |
| 6 | `iostat -xz 1` | Per-device IO | `await` above the device baseline (queueing), `aqu-sz` growing, an imbalance across devices that should be striped |
| 7 | `free -m` | Memory | Read the `available` column, not `free`. Near-zero available with high cache churn means reclaim pressure, the step before the OOM killer |
| 8 | `sar -n DEV 1` | Network throughput per interface | rx/tx approaching the NIC or instance limit; throughput ceilings look like application latency long before anything errors |
| 9 | `sar -n TCP,ETCP 1` | TCP connections and errors | `retrans/s` nonzero (lossy path or an overwhelmed receiver), `active/s` vs `passive/s` tells you which direction the connection storm is |
| 10 | `top` | Everything, briefly | The catch-all for what 1-9 missed. Use last: it clears the screen and buries evidence |

If nothing is red after ten commands, the problem is probably not this host: look at its dependencies, or at the client's measurement.

## USE method

For every resource, check **U**tilization, **S**aturation, **E**rrors. Saturation is the column that finds problems utilization hides: a resource at 60% utilization with a growing queue is in worse shape than one flat at 90%.

| Resource | Utilization | Saturation | Errors |
| --- | --- | --- | --- |
| **CPU** | `mpstat` per-CPU `%usr+%sys` | `vmstat` `r` > cores; `/proc/pressure/cpu` | MCEs in `dmesg` (rare) |
| **Memory** | `free -m` `available` | `si`/`so` swapping; `/proc/pressure/memory`; reclaim in `sar -B` | OOM kills in `dmesg` |
| **Disk** | `iostat` `%util` (see caveat below) | `await` vs baseline, `aqu-sz`; `/proc/pressure/io` | IO errors in `dmesg`, `smartctl` |
| **Network** | `sar -n DEV` vs NIC/instance limit | `retrans/s`; drops in `ip -s link` | `ethtool -S` error counters |

PSI (`/proc/pressure/{cpu,memory,io}`, kernel 4.20+) is the modern saturation column in one place: "some" is the share of time at least one task stalled on that resource, "full" the share where all did. It answers directly what load average only gestures at.

## Numbers that lie

The standard tools predate the hardware they now measure, and several headline numbers mislead:

- **Load average** has counted uninterruptible (D-state) tasks since 1993, so it conflates CPU demand with disk wait and some kernel locks. Load 30 on a 32-core box might be an IO storm with idle CPUs. Disambiguate with `vmstat`'s `r` (CPU) vs `b` (blocked), or PSI.
- **`%iowait`** is idle CPU time while IO happens to be outstanding. Add CPU load and iowait vanishes while the IO problem remains. Low iowait proves nothing; measure the disks directly.
- **`%util` in iostat** means "the device had at least one request in flight". A serial spinning disk at 100% is saturated; an NVMe device, EBS volume, or RAID array serves requests in parallel and can take far more at "100%". Trust `await` and `aqu-sz` instead.
- **`free`** near zero is a healthy kernel using spare memory as page cache. The number that matters is `available`, which already accounts for what is reclaimable.
- **`%st` (steal)** on EC2: on Nitro fixed-size instances, sustained steal is essentially absent by design. On T-family burstable instances, exhausted CPU credits surface as steal, and the fix is credits or an instance family change, not application tuning.
- **Averages** hide the tail that pages you. A p99 of 2 s averages away under a p50 of 5 ms; use histograms (`biolatency`, application-side percentile metrics) when latency is the complaint.

## When the checklist is clean but the service is slow

The 60-second tools see resource consumption. Three problem classes are invisible to them:

- **Off-CPU time.** A thread blocked on a lock, a downstream call, or a full connection pool consumes nothing and shows nowhere in `top`. On-CPU analysis is `perf record -g` and a flame graph; off-CPU analysis is `offcputime` (BCC) when you need to know what threads are *waiting on*.
- **Short-lived process churn.** Processes that live milliseconds never appear in `top`'s sampling. `execsnoop` (BCC) catches them; a misbehaving cron or a shell-out-per-request pattern shows up here and nowhere else.
- **The wrong host.** Client-measured latency includes DNS, connection establishment, TLS, and every hop. Confirm the server actually sees slow requests (access log latency fields) before spending an hour proving a healthy host is healthy. Baseline expectations against [[numbers]].

A note on `strace`: it can slow the target by orders of magnitude, which is a poor trade during an incident. `perf trace` or bpftrace get the same answers at production-safe overhead.

> [!tip] The senior tell
> Juniors read utilization; seniors read saturation. "CPU is at 85%" is a fact. "The run queue is empty, PSI is zero, so 85% is fine" is an analysis. The first question about any resource is not how busy it is, but whether anything is waiting for it.
