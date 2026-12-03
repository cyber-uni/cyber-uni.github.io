---
title: "0015: civitas also names an agent plugin, the Guild of personas"
description: "The civitas repository will ship a plugin named civitas. civitas stays the name of the design; the plugin is one package in it."
---

**Status:** Accepted, 2026-12-03. Amends the statement, in the site's pages, that civitas
is a design and not a package. No earlier decision record says it, so none is superseded.

## Context

Until now civitas has been "a design, not a package": the layers, vocabulary, and rules the
packages follow, with nothing to install.

The [civitas repository](https://github.com/cyber-uni/civitas) now holds a plugin design:
the Guild, a catalog of personas for agent-driven software development. A user browses the
Guild, commissions a persona into a repository or user folder, and customizes the standards
it follows through [cyber-agentkit](https://github.com/cyber-uni/cyber-agentkit) references.
A persona is data. Only the generated form, an automaton, is a name-only skill that an agent
loads.

The plugin is designed, not built or published.

## Decision

- **The repository `cyber-uni/civitas` will ship a plugin named `civitas`.** It is the Guild of
  personas.
- **The npm package is `civitas`, unscoped.** Package, plugin, and repository share one
  name, and the package is unscoped as 0009 asks.
- **civitas remains the name of the design.** The plugin is one package in the design, not
  the design packaged. Installing it does not install the layers, vocabulary, or rules.
- **The fleet keeps its nautical vocabulary.** cyberfleet's crew, Tavern, and Crimp stay as
  they are. The Crimp can commission automatons from the Guild to recruit crew.

Rejected:

| Option | Why not |
| --- | --- |
| Keep civitas design-only and name the plugin something else, such as `cyber-crew` | The personas already carry civitas's city theme (guild, commission, automaton), and they are useful on their own. A second name would split one idea across two. |
| Publish the package as `cyber-civitas` | It revives the brand 0006 retired. |
| Publish the package as `@cyber-uni/civitas` | 0009 makes npm package names unscoped. |

## Consequences

- Pages that said nothing installs civitas now say the design is not installed and that a
  civitas plugin is also planned. The plugin is listed in [components](/components/) as
  design, not published.
- Readers must tell the two apart: "civitas" on the [civitas pages](/civitas/) is the
  design; "the civitas plugin" is the Guild.
- Until the plugin is published, no page says it ships.
- Decision [0006](/decisions/0006-uni-prefix-and-cyberuni-agent-home/) retired
  "cyber-civitas" as a brand. That stands: the plugin is named `civitas`, not
  `cyber-civitas`, and carries no cyber- prefix. This sits beside
  [0009](/decisions/0009-cyber-uni-home/), which keeps the cyber-* names for the existing
  line. Neither record is rewritten.
