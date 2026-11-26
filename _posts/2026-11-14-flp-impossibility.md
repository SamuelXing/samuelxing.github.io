---
title: '[Morning Reading] Impossibility of Distributed Consensus with One Faulty Process'
date: 2026-11-14
permalink: /posts/2026/11/flp-impossibility/
published: true
tags:
  - distributed-systems
  - consensus
  - paper-reading
  - UIUC CS 525
---

**Paper:** [Impossibility of Distributed Consensus with One Faulty Process](https://groups.csail.mit.edu/tds/papers/Lynch/jacm85.pdf) — Michael J. Fischer, Nancy A. Lynch, Michael S. Paterson, Journal of the ACM 32(2), 1985

## TL;DR

### Problem
Consensus means all nodes agree on the same value. In an async system a message can be delayed for any long time, so a node can't tell if another node crashed or is just slow.

### Key insight
Before the decision is fixed, the adversary can always delay the one message that would decide it, because a slow node looks the same as a crashed node.

### How it works
- Bivalent = both 0 and 1 are still possible.
- Lemma 2: there is a bivalent start. Take two starts that differ only in node p's input. If p never runs, nobody can tell them apart, so they decide the same value.
- Lemma 3: from a bivalent state, we can delay any message and still be bivalent after it's delivered. (Lemma 1: steps on different nodes can be swapped.)
- Repeat Lemma 3 forever: every node runs and every message is delivered, but nobody ever decides.

### Evidence
Theorem 1 is a proof by contradiction: assume a protocol always decides, then build a fair run that never decides. Only one crash is needed.

### Limitations & assumptions
It assumes no clocks or timeouts, deterministic nodes, and that a node can crash in the middle (§4: if nodes are dead from the start, consensus works). It only says some run never decides, not every run.

### Takeaways
Paxos and Raft get around FLP with timeouts (partial synchrony), and Ben-Or uses randomness. Safety always holds; progress needs the network to be stable for a while. Lemma 1 is the same "swap concurrent steps" idea as [Chandy–Lamport](/posts/2026/11/distributed-snapshot/).


### Notes

What is consensus?

Every process starts with an input bit, 0 or 1, and must decide on a value. A correct protocol needs three properties:

* Agreement: no two processes decide different values.
* Validity (non-triviality): both 0 and 1 must be possible outcomes. "Always decide 0" doesn't count.
* Termination: for this proof, only *some* process has to eventually decide (p. 375). This weak requirement makes the impossibility result stronger.
