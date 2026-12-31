---
title: '[Morning Reading] Paxos Made Simple'
date: 2026-12-19
permalink: /posts/2026/12/paxos-made-simple/
published: true
tags:
  - distributed-systems
  - consensus
  - paper-reading
  - UIUC CS 525
---

**Paper:** [Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf) — Leslie Lamport, ACM SIGACT News 32(4), 2001

## TL;DR

### Problem
Machines have to agree on one value while machines crash and messages get lost or delayed. If each acceptor votes only once, a split vote gets stuck forever. If they can change votes, two values can both get a majority.

### Key insight
Nobody can see whether a value was chosen, but any two majorities overlap. So a proposer first asks a majority what they accepted and reuses the highest-numbered value. A chosen value always shows up in that answer, so it can't be replaced.

### How it works
- A value is chosen when a majority of acceptors accept it. Proposal numbers are unique, and each new try uses a higher one.
- Phase 1: send prepare(n). Acceptors promise to ignore anything below n and reply with their highest-numbered accepted proposal.
- Phase 2: with a majority of replies, send accept(n, v), where v is the highest-numbered reported value or your own if there is none. Acceptors accept unless they promised a higher number.
- Acceptors save promises to disk before replying. One leader does the proposing, so proposers don't keep cancelling each other.
- For a log, each slot is a Paxos instance. A new leader runs Phase 1 for all open slots once, re-proposes accepted values, and fills gaps with no-ops. Then each command needs only Phase 2.

### Evidence
No experiments. §2.2 strengthens P2 step by step until it becomes P2c, a rule a proposer can follow. P2c is safe because the asked majority overlaps any majority that chose a value, and the Phase 1 promise keeps the answer from going stale.

### Limitations & assumptions
Progress needs one leader, and by FLP electing one needs timeouts (§2.4). Crash faults only. Reads, disk corruption, log growth and changing the set of acceptors are mostly left out. Paxos Made Live covers them.

### Takeaways
It's [DLS](/posts/2026/11/partial-synchrony/) for crash faults: phase = proposal number, lock = accepted value. [Dynamo](/posts/2026/12/dynamo/) lets replicas disagree, and Paxos would rather stop. §3 is the replicated state machine from [Lamport clocks](/posts/2026/11/lamport-clock/), with the order coming from consensus. Chubby and DynamoDB use Multi-Paxos, and Raft is a close relative.

## Deep dive

### How would I design this myself?

There are two goals that pull against each other. Safety: never choose two different values. Liveness: still choose a value when machines crash and messages get lost. Each simple design only gets one of them, so each step fixes the other side.

1. **One machine decides.** Safe, but if it crashes nothing gets decided. Fix liveness: use several acceptors, and a value is chosen when a majority accepts it.
2. **Each acceptor votes once.** Still safe, because two majorities overlap. But X gets 1 vote, Y gets 1 vote, the third acceptor crashes, and nobody can change. Fix liveness: let acceptors accept more than once, and give each proposal a unique number. Each number has one value.
3. **Acceptors can change votes.** Now it can't get stuck, but X can be chosen and then Y chosen in a later round. Fix safety: once v is chosen, every later round must pick v (P2).
4. **Who enforces that?** Acceptors only know their own vote, so they can't. The proposer can't see "chosen" either, but it can ask before it proposes. Fix safety: ask a majority what they accepted and use the highest-numbered value, or your own if there is none (P2c). If v was chosen, that majority overlaps the one you asked, so v shows up. The proposer never needs to know whether v was chosen.
5. **The answer can go stale.** Someone can accept an older proposal right after you ask. Fix safety: acceptors promise not to accept anything numbered below n (Phase 1). An acceptor then only checks numbers, never values.
6. **Two proposers keep cancelling each other.** Fix liveness: one leader proposes.
7. **Electing a leader.** By FLP this needs timeouts or randomness. So Paxos is always safe, but only makes progress when the system is stable enough to have one leader.
8. **Restarts.** An acceptor that forgets a promise breaks safety. Fix: write promises and accepted values to disk before replying.

| Step | Design | Safe | Live | Next fix |
|---|---|---|---|---|
| 1 | One machine decides | ✓ | ✗ | Many acceptors, majority wins |
| 2 | Vote once | ✓ | ✗ | Vote again, with numbers |
| 3 | Change votes freely | ✗ | ✓ | Once chosen, always the same value |
| 4 | Ask a majority, reuse the highest value | ✓ | ✓ | The answer can go stale |
| 5 | Add the promise (Phase 1) | ✓ | ✓ | Proposers can cancel each other |
| 6 | One leader | ✓ | ✓ | How to elect it? |
| 7 | Elect with timeouts | ✓ | ✓ when stable | Restarts can lose promises |
| 8 | Save promises to disk | ✓ | ✓ when stable | |

### Example: a value survives a crash

Acceptors A1, A2, A3. P uses odd numbers and Q uses even numbers, so numbers never collide.

| Step | What happens | A1 | A2 | A3 |
|---|---|---|---|---|
| 1 | P: prepare(1), A1 and A2 reply first | promised 1 | promised 1 | |
| 2 | P: accept(1, X), only A1 gets it, then P crashes | accepted (1,X) | | |
| 3 | Q: prepare(2), A2 and A3 reply with nothing accepted | | promised 2 | promised 2 |
| 4 | Q: accept(2, Y) | | accepted (2,Y) | accepted (2,Y) |
| | **Y is chosen** | | | |
| 5 | P restarts, prepare(3), A1 reports (1,X), A2 reports (2,Y) | promised 3 | promised 3 | |
| 6 | Highest is 2, so P must send accept(3, Y) | accepted (3,Y) | accepted (3,Y) | |

P wanted X but had to send Y. Its majority {A1, A2} overlaps Y's majority {A2, A3} at A2.

### Example: two proposers that never finish (§2.4)

| Step | What happens |
|---|---|
| 1 | P finishes Phase 1 with n = 1 |
| 2 | Q finishes Phase 1 with n = 2, so P's accept(1) is rejected |
| 3 | P finishes Phase 1 with n = 3, so Q's accept(2) is rejected |
| 4 | Repeat forever |

Nothing unsafe happens. It just never ends. A single leader fixes it.

### Example: a new leader and gaps (§3)

The old leader crashes. Slots 1–134 and 138–139 are chosen. Slots 135–137 and 140 are not.

| Slot | Phase 1 finds | New leader proposes |
|---|---|---|
| 135 | someone accepted a command | that command |
| 136, 137 | nothing | no-op |
| 140 | someone accepted a command | that command |
| 141 and up | nothing | new client commands, Phase 2 only |

Commands have to run in order, so 138–140 wait until 135–137 are filled. A no-op lets them run.

### Pseudocode

Based on Phase 1 and Phase 2 in §2.2.

```python
class Acceptor:
    promised = 0          # highest prepare answered, saved on disk
    accepted = None       # (n, v) of highest proposal accepted, saved on disk

    def on_prepare(self, n):
        if n > self.promised:
            self.promised = n
            save_to_disk()
            return Promise(n, self.accepted)
        return Reject(self.promised)          # tell proposer to try higher

    def on_accept(self, n, v):
        if n >= self.promised:
            self.promised = n
            self.accepted = (n, v)
            save_to_disk()
            return Accepted(n, v)
        return Reject(self.promised)

class Proposer:
    def propose(self, my_value):
        n = self.next_number()                # unique, higher than any I used
        replies = send_to_all(Prepare(n)).wait_for_majority()
        reported = [r.accepted for r in replies if r.accepted]
        if reported:
            v = max(reported, key=lambda p: p[0])[1]   # highest-numbered value
        else:
            v = my_value
        acks = send_to_all(Accept(n, v)).wait_for_majority()
        return v                              # chosen
```

The acceptor only compares numbers. It's safe because the proposer reuses `v` and the acceptor keeps its promise.
