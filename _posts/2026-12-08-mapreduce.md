---
title: '[Morning Reading] MapReduce: Simplified Data Processing on Large Clusters'
date: 2026-12-08
permalink: /posts/2026/12/mapreduce/
published: false
tags:
  - distributed-systems
  - data-processing
  - paper-reading
  - UIUC CS 525
---

**Paper:** [MapReduce: Simplified Data Processing on Large Clusters](https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf) — Jeffrey Dean, Sanjay Ghemawat, OSDI 2004

## TL;DR

### Problem
Google had hundreds of jobs over terabytes of data (crawls, logs) that were simple in logic but had to run on thousands of cheap machines. Each job had to handle splitting the data, moving it between machines, and machine failures on its own, so the simple logic got buried in that code.

### Key insight
If the user only writes two functions with no side effects, map and reduce, the framework can cut a job into many small tasks and just re-run any task that fails or is slow, because running it again gives the same result.

### How it works
- The input is split into M pieces of 16–64 MB. A master hands out M map tasks and R reduce tasks to workers.
- Map task: run map on its piece and write the output to local disk, split into R parts by hash(key) mod R.
- Reduce task: pull its part from every map worker, sort by key, call reduce once per key, and write the result to GFS.
- If a worker dies, the master re-runs its in-progress tasks and also its finished map tasks, because their output was on that worker's disk. Finished reduce tasks are already safe in GFS.
- Near the end, the master starts backup copies of the last slow tasks and takes whichever finishes first.
- Map tasks run on a machine that already has a copy of their input in GFS, to save network bandwidth.

### Evidence
Sorting 1 TB on about 1,800 machines takes 891 s. Without backup tasks it takes 1,283 s (44% slower), and after killing 200 workers it takes 933 s, only 5% slower (§5, Figure 3). Rewriting Google's indexing on MapReduce cut one phase from 3,800 to 700 lines of C++ (§6.1).

### Limitations & assumptions
There is only one master, and if it dies the whole job fails (§3.3). It is batch only: map output always goes to disk, and a multi-step job is a chain of MapReduces that pass data through GFS. "Same result as a sequential run" only holds if map and reduce are deterministic.

### Takeaways
Same mindset as Chord and Dynamo: machines will fail, so design for it. Re-running a task is safe because tasks are pure, which is the same idea as making an operation idempotent. Hadoop copied this design, and Spark later kept the data in memory between steps. The database side's critique is in the next reading, "A Major Step Backwards".
