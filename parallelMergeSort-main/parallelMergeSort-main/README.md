# Parallel Merge Sort Implementation

## Overview

This repository contains a clean, portable C++ implementation of **Merge Sort** enhanced with parallelism. The implementation uses a lightweight thread pool and an adaptive threshold to split work across multiple CPU cores while avoiding excessive task overhead. The result is a practical example you can compile, run, and benchmark to observe real-world speedups on multi-core machines.

---

## Features

- **Parallel Processing** — splits the sorting work across multiple threads to reduce wall-clock time for large inputs.  
- **Thread Pool** — reuses worker threads to avoid the high cost of creating/destroying threads during recursion.  
- **Performance Benchmarking** — simple harness to compare sequential and parallel runtimes.  
- **Tunable Parameters** — configurable thread count and recursion threshold so you can tune for your hardware and dataset.  
- **Minimal Allocations** — merges use a reusable temporary buffer to reduce allocation overhead.

---

## Implementation Details

This implementation follows the standard divide-and-conquer Merge Sort and adds parallel execution where beneficial:

- **Recursive Division** — the array is split into two halves repeatedly until subarrays are small enough.  
- **Threshold** — when a subarray length ≤ `THRESHOLD`, sorting falls back to `std::sort` (sequential) to avoid task overhead.  
- **Parallel Sorting** — for larger subarrays, left and right halves are scheduled as tasks to the thread pool and executed concurrently.  
- **Merging** — once both halves are sorted, they are merged using a temporary buffer (reused across merges where possible) and written back into the main array.

**Design trade-offs considered**:
- Task granularity vs scheduling overhead (controlled by `THRESHOLD`).  
- Memory usage vs allocation overhead (reusing a buffer reduces repeated allocations).  
- Synchronization cost (thread pool + condition variable provide safe, efficient task dispatch).

---

### Thread Pool

A compact, robust thread pool manages sorting tasks:

- **Fixed worker threads** (default: `std::thread::hardware_concurrency()`, overridable).  
- **Task queue** of `std::function<void()>` protected by a mutex and a condition variable.  
- Workers sleep when the queue is empty and wake when new tasks arrive.  
- **Graceful shutdown**: the pool stops accepting tasks and joins all workers on destruction.

Using a thread pool keeps CPU usage predictable and avoids the overhead of spawning many short-lived threads from recursion.

---

## Performance Comparison

Performance varies by CPU, memory bandwidth, input size, and tuning parameters (threshold, thread count). Example (illustrative only):

- **Sequential (std::sort or classic merge)** — large input might take ~25s on some machines.  
- **Parallel (thread pool + tuned threshold)** — same input can finish in ~1s on high-core machines with high memory bandwidth (example observed on a high-end laptop).


4. Tune `THRESHOLD` (typical starting values: 512, 1024, 4096).

