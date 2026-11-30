---
name: writing-for-agents
description: Write or revise agent instructions, skills, and repository guidance with precise triggers, task boundaries, completion criteria, and conditional references.
license: MIT
---

# Writing for agents

Identify the agent's task, supported branches, and observable completion condition before drafting. Preserve the user's scope and the target runtime's instruction format.

Make descriptions and reference pointers say what the material covers and when to read it. Distinct branches deserve distinct triggers; synonymous keywords add noise. Put mandatory shared guidance in the entrypoint and substantial conditional detail behind a pointer that names its condition. Keep each concept's constraints beside its definition.

Separate ordered actions from reference facts. Give important steps a checkable finish condition. Strengthen an ambiguous condition before adding more steps or splitting files. Use one authoritative home for each rule; look up commands and configuration in their actual environment rather than caching easily discovered values.

Prefer positive, concrete actions. Retain prohibitions for real boundaries and pair them with an allowed path. Use familiar terms; define any shorthand before relying on it. Remove instructions that change no decision and prose that obscures the execution path.

Validate references, frontmatter, and runtime compatibility. Review representative requests for wrong routing, premature completion, and scope expansion. Distinguish this desk review from an actual agent evaluation. Preserve existing invocation policy unless the user changes it.

Adapted from Matt Pocock's [writing-for-agents](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL.md) and [skill mechanics](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-for-agents/SKILL-MECHANICS.md).
