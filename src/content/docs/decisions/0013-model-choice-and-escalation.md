---
title: "0013: Model choice has one source, and escalation is only for producing work"
description: "One role table picks each model, and agent files pin none. Producing work moves up one model step after two failures of the same brief. Judging and measuring work never does."
---

**Status:** Accepted, 2026-11-29.

## Context

Several packages pick a model for the work they hand out. The fleet spawns pods, SDD runs
producers and judges, ACED and cyber-agentkit run evals, and skills hand tasks to
subagents. pstack's users report two failures at the edges of model routing
([pstack research](https://github.com/cyberuni/cyber-sdd/blob/main/.research/pstack/conclusion.md)):

- **A model pinned in an agent's frontmatter overrides the role table** (E27). A user who
  paid for other models still got the pinned one.
- **A refused model degrades the run silently** (E28). The session kept reporting that it
  ran as requested.

pstack also moves a brief to a stronger model only after two failures of that brief
(E19). That works for producing work. For judging or measuring work, retrying on a
stronger model after a fail verdict amounts to shopping for a pass, and it hides work that
passes only on a stronger model.

## Decision

- **Model choice has one source.** Each package picks models from one role table. Agent
  files pin no model.
- **Failures are loud.** A report names the model that actually ran. When the requested
  model was refused, the report says so.
- **Producing work moves up one model step only after two failures of the same brief.** A
  rejected model is never retried.
- **Judging and measuring work never escalates.** A judge or an eval run stays on its
  model after a fail verdict.
  - A judge that errors and gives no verdict may be retried fresh, on the same model.
  - A fail on the default model may be rerun on a stronger one only as a diagnosis the
    author asked for. That rerun is reported as its own result, such as "passes only on
    X", and never replaces the fail.

Rejected:

| Option | Why not |
| --- | --- |
| Letting each agent file pin its model | It bypasses the role table, which is the failure users report most (E27). |
| Escalating every kind of work after two failures | For a judge or an eval it turns a fail into a pass by changing the measure. |
| Escalating after one failure | One failure is often noise in the brief or the run, and escalating then spends the stronger model on it. |
| A single router for all packages | sdd2 chose no router, and pstack's router is the part its users criticize most (E20). |

## Consequences

- cyberfleet maps each mission's model tier to the spawn's model and effort from one
  table, and applies the two-failure and never-retry rules.
- ACED and cyber-agentkit record the model that ran each case and the model that judged
  it, and warn when both come from the same family.
- In cyber-agentkit, a skill-writing subagent whose draft fails `check` twice moves up one
  tier. `test` runs and their judges don't move up.
- buddy-agent-harness offers a vetted section on retries and escalation, with no model
  names, so end users get the rule in their own global file.
