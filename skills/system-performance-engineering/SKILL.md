---
name: system-performance-engineering
description: "Measure and improve responsiveness, gaming performance, resource use, startup time and power efficiency for any Linux system or app using reversible, evidence-based changes."
---

# System Performance Engineering

## Purpose
Make a system or app faster or lighter, using measurements to pick and prove each change. This skill applies to any Linux project or machine.

## When to use
- Slow boot, slow login, stutter, high idle CPU or RAM, high power draw.
- Tuning an app or a set of defaults for speed.
- Checking that a change made things better.

## Principles
- Measure first. Write down the baseline numbers and how you got them.
- Change one thing at a time, then measure again.
- Keep only changes that show a real gain. Revert the rest.
- Every change must be reversible and documented.
- Prefer config and defaults over removing features or packages. Only remove what the project owns.
- Watch for tradeoffs: speed against battery, latency against throughput, or quiet fans against temperature.

## Tools
- Boot time: `systemd-analyze`, `systemd-analyze blame`, `systemd-analyze critical-chain`.
- Processes: `top`, `htop`, `ps`, `systemctl list-units --failed`, `systemctl --user`.
- I/O: `iotop`, `iostat`, `fio` for tests.
- GPU: `nvidia-smi`, `intel_gpu_top`, `nvtop`, Vulkan tools; frame times with a HUD such as MangoHud.
- Power: `powertop`, `turbostat`, battery stats over a fixed workload.
- Tracing: `perf`, `strace -c`, `bpftrace`.
- Memory: `free -h`, `smem`, `/proc/meminfo`, `vmstat`.

## Method
1. Define the metric and the workload. Same scene, same settings, same conditions each run.
2. Run at least 3 trials and report the spread, not one number.
3. Find the top cost. Fix the biggest one first.
4. Apply one change through the repo's config, not by hand on a live system.
5. Re-measure with the same method. Keep or revert.
6. Update the record with before and after numbers and the commit.

## Common wins that are safe
- Disable unneeded services or timers, through the image or config.
- Trim startup apps and login scripts.
- Tune I/O scheduler or kernel params for the workload, with numbers to back it.
- Update drivers and firmware where they are the bottleneck.
- Set sensible app defaults: GPU acceleration, caching, frame caps.

## Anti-patterns
- "Optimizer" scripts that delete caches or blanket-disable services.
- Copying kernel params from a forum without measuring.
- Reporting percent gains from different workloads.
- Fake or estimated metrics. Report only measured numbers.

## Deliverables
Baseline, method, changes with before and after numbers, and what was reverted. Say plainly what was measured in a VM and what needs real hardware.
