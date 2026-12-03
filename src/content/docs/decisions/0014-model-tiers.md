---
title: "0014: A model tier is top, mid, or low"
description: "Every package names a piece of work's model tier with one of three words, top, mid, or low, under the key model-tier. Each package maps the tiers to models in its own one table."
---

**Status:** Accepted, 2026-11-29.

## Context

[Decision 0013](/decisions/0013-model-choice-and-escalation/) gives each package one role
table that picks the model for a piece of work. Work passes between packages with a tier
attached rather than a model: SDD hands a mission to the fleet, and the fleet spawns a pod
for it. Both sides have to read the tier the same way.

The packages already use part of a shared vocabulary. cyberfleet calls its Coordinator a
low-tier automaton and its remote pane a mid-tier session. sdd2's delegation table runs a
spec's middle on a mid-tier model. Without a record, the first table built on the tier
field coined its own words (`light`, `standard`, `deep`), so a second vocabulary was on
its way in.

## Decision

- **A model tier is one of three words: `top`, `mid`, or `low`.** `top` is the strongest
  model a harness offers, `low` the cheapest that can do routine work, and `mid` sits
  between them.
- **The key is `model-tier`, in kebab-case,** wherever it appears: a flag, a frontmatter
  field, or a field in a package's output.
- **Work with no tier runs as `mid`.**
- **An unknown tier is never guessed.** The work is held, and the holder raises it to the
  Council.
- **Each package maps tiers to models in its own one table,** keyed by harness where it
  spawns on more than one. Tier words never name a model or a vendor, and a table never
  claims a model name works on a harness it has not been checked on.
- **One step up** is `low` to `mid` and `mid` to `top`. `top` has no step up. The
  escalation rules are 0013's.

Rejected:

| Option | Why not |
| --- | --- |
| `light`, `standard`, `deep` | A second vocabulary beside the low-tier and mid-tier words the packages already use. |
| Model names as tiers | They tie the work to one vendor, and 0013 keeps model names in one table. |
| `modelTier` in camelCase | The packages name keys in kebab-case. |
| Each package choosing its own words | Work crosses packages with its tier attached, so both sides must read it the same way. |

## Consequences

- cyberfleet's tier table uses `top`, `mid`, and `low`, keyed by harness.
- sdd2 names tiers with these words. SDD v1's mission-graph keeps the `modelTier` field it
  already emits. This record does not change SDD v1.
