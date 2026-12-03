---
title: '[Morning Reading] Consensus in the Presence of Partial Synchrony'
date: 2026-11-26
permalink: /posts/2026/11/partial-synchrony/
published: true
tags:
  - distributed-systems
  - consensus
  - paper-reading
  - UIUC CS 525
---

**Paper:** [Consensus in the Presence of Partial Synchrony](https://groups.csail.mit.edu/tds/papers/Lynch/jacm88.pdf) — Cynthia Dwork, Nancy Lynch, Larry Stockmeyer, Journal of the ACM 35(2), 1988

## TL;DR

### Problem
[FLP](/posts/2026/11/flp-impossibility/) says consensus is impossible in a fully async system, and synchronous protocols need time bounds that real networks don't promise. This paper looks at the middle: the bounds exist but are unknown, or they only hold after some unknown time (GST).

### Key insight
Safety and liveness can be handled separately: safety comes from quorum overlap and never depends on time, and time is only needed for liveness after GST.

### How it works
- Leaders take turns, one per phase.
- The leader proposes v only if N−t nodes find v acceptable (not locked on another value).
- Nodes that get "lock v" lock it and ack. The leader decides v after t+1 acks.
- In the lock-release round, a node drops its lock if it sees a higher-phase lock on another value.
- If Δ is unknown, each round waits a bit longer, so eventually a round is long enough.

### Evidence
Theorem 3.1 proves Algorithm 1 is always safe and decides within 4(N+1) rounds after GST. Theorem 4.3 shows N ≥ 2t+1 is needed: with N ≤ 2t, delaying messages between two halves causes split brain. Table I sums it up: 2t+1 for crash faults, 3t+1 for Byzantine.

### Limitations & assumptions
Before GST it may make no progress at all. If messages can be lost, nodes can never safely stop sending (Remark 2), and the clock part (§5) is very hard to follow.

### Takeaways
This is the model Paxos and Raft live in: phase = ballot/term, lock = accepted value, and the N−t / t+1 overlap = majority quorums. Algorithm 2 (3t+1 nodes, 2t+1 acks) looks like PBFT.

## Deep dive

### How would I design this myself?

1. Simplest idea: the leader broadcasts a value and everyone decides. But if the leader crashes halfway, some nodes have decided v and the next leader may pick w. So before deciding, the leader has to leave a trace: nodes lock v first, then the leader decides.
2. How many nodes need the lock? A new leader can only wait for N−t replies, since t nodes may be dead. To be sure it sees at least one lock, the lock has to be on t+1 nodes, because (t+1) + (N−t) > N. This is also where N ≥ 2t+1 comes from.
3. If two nodes act as leader at the same time, they can lock different values. The paper avoids this by giving each phase a fixed leader (node k mod N), so one phase can only lock one value.
4. Locks can get stuck (example below). So a node drops its lock when it sees a higher-phase lock on another value. That newer lock could only exist if the old value was never decided, so dropping it is safe.
5. Time comes last. If a timeout is too short, the message just looks lost, and steps 1–4 never assumed messages arrive.

### Example: stuck locks (N=5, t=2)

| Phase | What happens | Locks after |
|---|---|---|
| 1 (leader A, value 0) | lock reaches A, B; acks lost | A, B → 0 |
| 2 (leader C, value 1) | C, D, E find 1 acceptable; lock reaches C, D; acks lost | C, D → 1 |
| E crashes | | |

Now only A and B accept 0, and only C and D accept 1. A leader needs 3, so nothing can move. With lock-release, A and B see "1 @ phase 2", drop their locks, and 1 can be decided.

### Why safety never needs time

> If an algorithm solves the consensus problem when Δ holds from time GST onward, then that algorithm cannot possibly violate a safety property even if the message system is completely asynchronous. (§1.2, p. 290)

A safety bug happens at one specific moment. If the protocol could break before GST, it would also break in a run where GST just comes later, so it wouldn't be correct in the GST model either.

### What does FLP do to Algorithm 1?

FLP can't make it decide wrong, but it can stop it from deciding. Take N=3, t=1, so the leader needs 2 acks. In a fully async network, the adversary lets the lock through but delays the one ack the leader needs until the round is over. The late ack gets ignored, and the phase fails. It does the same in every phase, forever.

The leader can't just wait longer, because that node might have crashed. Nobody actually crashes in this run; the chance of a crash is enough to force a timeout. This is FLP's "slow vs dead" again, and the ack is the step FLP's Lemma 3 keeps delaying.

After GST the trick stops working, because messages arrive within Δ. So Algorithm 1 doesn't beat FLP. It accepts that bad run and assumes the network calms down at some point.

### My take
The paper is long, but the core is Algorithm 1 (§3.2.1) and the lower bound (Theorem 4.3). The rest repeats the same idea for other fault models. I skipped the distributed clocks in §5.
