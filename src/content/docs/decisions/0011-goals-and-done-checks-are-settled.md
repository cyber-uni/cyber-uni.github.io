---
title: "0011: A request settles only its goal and its done check"
description: "In every package, a request's goal and its pass-or-fail done check are fixed. A cause or a method in the requester's words is a hypothesis to record and test."
---

**Status:** Accepted, 2026-11-29.

## Context

Every package of the line passes work from one party to another. The Council asks a
Captain, the Operator briefs a pod, a skill hands a task to a subagent, and the SDD
conductor hands a spec to a producer. Each request mixes what the requester needs with
the requester's guesses about why something is wrong and how to fix it.

A worker that treats a guessed cause as fact tests the wrong thing. A worker that treats a
prescribed method as binding can't take a better route, even when the evidence points to
one. pstack's task-prompt guide names five parts a request needs: the goal, a done check
that "must be able to pass or fail", the proof, what is already known, and the
constraints. It also says to leave out the how and, at first, your theory of the cause
([pstack research](https://github.com/cyberuni/cyber-sdd/blob/main/.research/pstack/conclusion.md),
E9).

## Decision

- **Only a request's goal and its done check are settled.** The done check passes or
  fails. It is never a matter of degree.
- **A request states five things:** the goal, the done check, the proof the worker must
  bring back, what is already known, and the constraints.
- **A cause or a method in the requester's words is a hypothesis.** The worker records
  it, tests it, and reports what the evidence showed. The worker doesn't follow it as an
  order or drop it without saying so.
- **The rule holds in every package and for every kind of request:** a Council turn, a
  pod brief, a subagent prompt, and a spec statement.

Rejected:

| Option | Why not |
| --- | --- |
| Treating everything in the request as settled | A wrong guess about the cause then steers the whole task, and nobody is told it was wrong. |
| Dropping causes and methods from requests | The requester's guess is often right and saves work. The rule keeps it as something to test. |
| Applying the rule only to sdd2's spec statements | The same failure happens in every handoff, and the Council ruled the rule fundamental. |

## Consequences

- Briefs in cyberfleet and cyberlegion take the five-part shape, and a result comes back
  as a summary plus a pointer.
- sdd2 records a cause or a method in the Council's words as `(assumed from the Council)`.
  Its handoff reports the evidence that confirmed or overturned it.
- buddy-agent-harness offers a vetted section on writing a task prompt, so end users get
  the rule in their own global file.
- research-workbench keeps the working hypothesis out of each research angle's brief.
