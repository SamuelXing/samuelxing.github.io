---
title: '[Morning Reading] MapReduce: Simplified Data Processing on Large Clusters'
date: 2026-12-08
permalink: /posts/2026/12/mapreduce/
published: true
tags:
  - distributed-systems
  - data-processing
  - databases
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
Like Chord and Dynamo, it assumes machines fail all the time. Re-running a task is safe because tasks have no side effects, which is the same idea as an idempotent operation. Hadoop copied this design, and Spark later kept data in memory between steps. The database side's critique is below.

## Commentary: "MapReduce: A Major Step Backwards"

**Paper:** [MapReduce: A Major Step Backwards](https://courses.cs.washington.edu/courses/csep544/21sp/papers/map-reduce-step-backwards-2008.pdf) — David J. DeWitt, Michael Stonebraker, The Database Column (blog), 2008

Two database researchers say MapReduce ignores what databases learned over 40 years. It's a blog post with no experiments, on Vertica's blog. Stonebraker's company sold a parallel database, so they are not neutral.

| Their claim | Fair? | My take |
|---|---|---|
| No schema and no high-level language, like CODASYL | Partly | MapReduce was built for raw crawls and logs, not tables. But people did want SQL, and Hive and Pig were built on Hadoop soon after. |
| No indexes, only brute force | Partly | Most MapReduce jobs read all the data anyway, like sorting or building an index. Indexes help when you only need a small part. |
| Skew: one hot key makes one reducer slow | Yes | Backup tasks don't help here, because the same key always goes to the same reduce task. |
| Pulling map output from local disks causes many disk seeks | Yes | But writing map output to disk is what makes recovery simple. The authors say this too. |
| Not new: hash partitioning and parallel aggregation are from the 1980s (Gamma, Teradata) | Yes, for the algorithms | The MapReduce paper doesn't claim new algorithms. The new part was running on thousands of cheap machines with failures handled for you. |
| Missing DBMS features (updates, transactions, constraints, views) | Not really | MapReduce is not a database. |
| Doesn't work with DBMS tools (BI, reporting) | True in 2008 | Later fixed by adding SQL on top. |

They were right that people want SQL. It came back on top of Hadoop and Spark. Google was right that fault tolerance on cheap machines matters at this scale, and the post itself says databases "can also learn something valuable" from it. A 2009 benchmark by Pavlo et al., with DeWitt and Stonebraker as co-authors, found parallel databases faster at queries but much slower at loading data.

## Deep dive

### Pseudocode

What the user writes (§2.1):

```python
def map(doc_name, contents):
    for w in contents.split():
        emit_intermediate(w, 1)

def reduce(word, counts):       # counts is an iterator
    emit(word, sum(counts))
```

What the master does. The paper doesn't show this code; this is my sketch from §3.1–3.6.

```python
# One row per task: state is idle / in-progress / completed
tasks = {M0..M(M-1), R0..R(R-1)}

loop:
    # Worker failure (§3.3)
    for w in workers:
        if ping(w) times out:
            for t in tasks on w:
                if t.state == in_progress:
                    t.state = idle
                if t.is_map and t.state == completed:
                    t.state = idle          # its output was on w's local disk

    # Hand out work (§3.1, §3.4)
    for w in idle_workers:
        if any idle map task:
            t = idle map task whose input is on w's disk
                or else on the same switch
                or else any idle map task
        elif any idle reduce task:
            t = any idle reduce task
        t.state, t.worker = in_progress, w

    # Task finished (§3.2, §3.3)
    on "map t done, R files at X":
        if t.state == completed: ignore      # duplicate run
        else:
            t.state = completed
            tell running reduce workers: t's region j is at X
    on "reduce t done":
        t.state = completed                  # worker already did an atomic rename in GFS

    # Stragglers (§3.6)
    if only a few tasks are left:
        start a backup copy of each in-progress task; first one to finish wins

    if all tasks completed: return to user program
```

The master only passes around where the data is. Reduce workers read map output straight from the map workers' disks, so the data never goes through the master.
