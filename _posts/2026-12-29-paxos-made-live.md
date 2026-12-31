---
title: '[Morning Reading] Paxos Made Live: An Engineering Perspective'
date: 2026-12-29
permalink: /posts/2026/12/paxos-made-live/
published: true
tags:
  - distributed-systems
  - consensus
  - paper-reading
  - UIUC CS 525
---

**Paper:** [Paxos Made Live: An Engineering Perspective](https://static.googleusercontent.com/media/research.google.com/en//archive/paxos_made_live.pdf) — Tushar Chandra, Robert Griesemer, Joshua Redstone, PODC 2007

## TL;DR

### Problem
Chubby, Google's lock service for GFS and Bigtable, replicated its data with a third-party database that had a history of replication bugs. Google replaced it with a Paxos log. Paxos fits on one page, but a real system also has to deal with bad disks, reads, master changes, a log that keeps growing and changing replicas, and the papers don't cover those.

### Key insight
Paxos only keeps the logs the same. Everything around it has to be designed and tested separately, and most of the work and bugs are there. Keeping the core algorithm small and separate from the rest makes it easier to check and change.

### How it works
- Multi-Paxos with a long-lived master skips Phase 1, so each value needs one disk flush per replica. Many requests are batched into one instance.
- Bad disk: checksums and a marker in GFS detect it. The replica catches up without voting until one full new instance has finished, so it can't break a promise it forgot.
- Reads: replicas that ack the master's instance give it a lease and ignore other replicas until it expires. The master serves reads locally and uses a shorter timeout to cover clock drift.
- Epoch numbers make a request fail if the master changed while handling it.
- Snapshots trim the log. The app takes them, and a snapshot handle ties each one to a log position.
- MultiOp (a list of checks, then one list of operations or another) goes into Paxos as one value, which gives atomic updates.
- The core is written in a small state-machine language. Tests inject failures from a random seed in one thread, so any failing run can be replayed.

### Evidence
Against the old 3DB version on the same 5 machines, write throughput is 1.2× with one client and up to 3.7× with many, mostly from batching (Table 1). Replica checksums caught three real inconsistencies (§6.2). Over 100+ machine-years, none of the data-loss incidents came from Paxos itself (§7).

### Limitations & assumptions
Lease reads depend on bounded clock drift and no long pauses, so read safety now depends on time, unlike basic Paxos. Group membership changes are described as subtle but left out. The benchmark is writes only, 3DB didn't batch even though it could have, and there are no latency or failure numbers. The data loss they had came from rollbacks, upgrade scripts and operator mistakes, not from the algorithm.

### Takeaways
This fills in what [Paxos Made Simple](/posts/2026/12/paxos-made-simple/) leaves out. The lease breaks the [DLS](/posts/2026/11/partial-synchrony/) rule that safety shouldn't depend on time. Epoch numbers work like a fencing token for writes. The seeded, replayable tests are an early version of FoundationDB's simulation testing. Raft later made membership changes, snapshots and reads part of the algorithm.

## Deep dive

### How a request is handled

The paper only gives the layers (Figure 1) and the log API (Figure 2). This is my sketch of the full path, built from §3–§5.

A Chubby cell has 5 replicas. Each one runs the same three layers, and one of them is the master.

```mermaid
flowchart TB
    C["Chubby client (GFS, Bigtable)"]
    subgraph A["Replica A: master"]
        AC["Chubby layer<br/>locks, files, sessions"]
        AD["Database layer<br/>snapshot + log of ops<br/>MultiOp with epoch guard"]
        AL["Paxos log layer<br/>Multi-Paxos, lease,<br/>snapshots, catch-up"]
        AK[("Local disk")]
    end
    subgraph B["Replicas B to E"]
        BC["Chubby layer<br/>redirects to the master"]
        BD["Database layer<br/>runs the same ops"]
        BL["Paxos log layer<br/>flush, then ack"]
        BK[("Local disk")]
    end
    C -->|"1. request"| AC
    AC -->|"2. read: local lookup if lease held"| AD
    AC -->|"3. write: build a MultiOp"| AD
    AD -->|"4. submit(value)"| AL
    AL <-->|"5. accept / ack"| BL
    AL -->|"6. flush"| AK
    BL -->|"flush"| BK
    AL -->|"7. callback"| AD
    BL -->|"7. callback"| BD
```

Each layer knows one thing. Chubby knows locks and files. The database knows key-value data and MultiOp. The Paxos log only keeps every replica's log the same and doesn't know what's in it.

### Write path

```python
# Chubby layer, on the master
def handle_write(req):
    if not i_am_master():
        return Redirect(current_master())
    e = db.read_epoch()                         # epoch when handling starts
    op = MultiOp(guard=[Epoch == e, NotExists(req.path)],
                 t_op=[Insert(req.path, req.data)],
                 f_op=[])
    return db.multiop(op)

# Database layer
def multiop(op):
    paxos_log.submit(serialize(op))             # the whole MultiOp is one value
    return wait_for_result(op)

# Paxos log layer, on the master (Phase 1 was already done)
def submit(value):
    batch = collect_pending(value)              # batch values from many threads
    slot = next_slot()
    send_to_all(Accept(slot, my_number, batch))
    flush_to_disk(slot, batch)
    wait_for_majority_acks(slot)
    send_to_all(Commit(slot))
    deliver(slot)                               # in slot order

# Paxos log layer, on other replicas
def on_accept(slot, n, batch):
    if n < promised:
        return Reject()
    flush_to_disk(slot, batch)                  # flush before replying
    grant_lease_to(sender)                      # implicit lease (§5.2)
    return Ack(slot)

# Callback, on every replica, in log order
def on_log_entry(value):
    op = deserialize(value)
    if all(check(local_db, t) for t in op.guard):
        apply(local_db, op.t_op)
    else:
        apply(local_db, op.f_op)
    if i_submitted(value):
        wake_waiter(value)                      # only the master replies to the client
```

Every replica runs the same MultiOp in the same order and checks the guard against the same state, so they all get the same result. The guard is checked when the entry is applied, not when it's submitted.

| Step | Where | What happens |
|---|---|---|
| 1 | Client → A | "create foo" |
| 2 | A, Chubby | reads epoch = 7, builds the MultiOp |
| 3 | A, log | batches it into slot 501, sends Accept |
| 4 | B, C, ... | flush, ack, and renew A's lease |
| 5 | A, log | flushes, gets a majority, slot 501 is decided |
| 6 | All replicas | callback: epoch == 7 and foo doesn't exist, so insert |
| 7 | A | replies "OK" to the client |

### Read path

```python
def handle_read(req):
    if not i_am_master():
        return Redirect(current_master())
    if lease_valid():                           # a majority promised to ignore others
        return local_db.lookup(req.path)        # no network, no disk flush
    wait_for_lease()
```

Reads never touch Paxos. That's why the benchmark in §8 only tests writes.

### When the master changes

```python
def become_master():
    run_phase1_for_all_open_slots(higher_number())
    repropose_accepted_values()
    fill_gaps_with_noop()
    paxos_log.submit(serialize(MultiOp([], [IncrementEpoch()], [])))
    wait_for_lease()
```

If A loses mastership and gets it back, the epoch goes from 7 to 8. A request that started at epoch 7 then fails its `Epoch == 7` guard in the callback, which is what §5.3 wants. A's new proposal number is valid, so Paxos alone wouldn't stop it.

### Background work

```python
def maybe_snapshot():                           # §5.5
    h = paxos_log.get_snapshot_handle()         # log position + membership
    spawn(write_snapshot, local_db, h)          # in the background
    paxos_log.snapshot_done(h)                  # after it's verified: trim the log

def catch_up():                                 # lagging replica
    try:
        fetch_log_entries_from(leader)
    except TooOld:
        install_snapshot_from(leader)
        fetch_log_entries_from(leader)

def checksum_round():                           # §6.2
    paxos_log.submit(ChecksumRequest())         # every replica computes it at the same log position
```

### Which layer handles what

| Problem | Layer |
|---|---|
| Slow disk flushes: Multi-Paxos, batching | Paxos log |
| Corrupted disk: rejoin without voting | Paxos log |
| Reads: lease | Paxos log provides it, Chubby uses it |
| Master change mid-request: epoch | Database (stored in the DB, checked by the MultiOp guard) |
| Growing log: snapshots | App takes them, log trims |
| Atomic updates: MultiOp | Database |
| Consistency check: checksums | Goes through the log, runs on every replica |
