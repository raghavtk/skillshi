---
name: documentation-and-adrs
description: Write or supersede an architecture decision record (ADR), or check whether a doc has gone stale against the code it describes. Use for "write an ADR", "record this decision", or "is this doc still accurate". For general documentation prose, use prose-writing.
license: MIT
---

# Documentation and ADRs

## Record a decision

Write an ADR when a choice would be expensive to reverse, such as a data model, storage engine, protocol, or major dependency.

Look for existing ADRs, project instructions, and tool config such as `.adr-dir`. Match their location, format, numbering, and headings. If they conflict, ask which to follow. With no convention, use `docs/decisions/NNN-title.md` and this shape:

```markdown
# ADR-NNN: <decision>

Status: Proposed | Accepted | Deprecated | Superseded by ADR-NNN
Date: YYYY-MM-DD

## Context
## Decision
## Alternatives considered
## Consequences
```

Take the reasons from the user, code, issues, and history. When a reason is not recorded, ask or mark it unknown; a plausible invented rationale misleads later readers. Give each real alternative the reason it lost, and include the costs accepted under consequences. Leave the status as proposed until the user has made the decision.

When a decision changes, write a new ADR and update only the old one's status to point to it. Keep the old reasoning intact.

## Check a doc for drift

Use history to find what to review, then compare the content. Commit order alone cannot show that a doc is accurate: a typo fix makes an outdated doc look recent.

```bash
git log -1 --format=%H -- <doc>
git log --oneline <doc-commit>..HEAD -- <code paths>
git status --short -- <doc> <code paths>
git rev-parse --is-shallow-repository
```

The second command lists code commits the doc may have missed; the third shows uncommitted edits. If the first prints nothing, or a path is wrong or renamed, history cannot answer. In a shallow clone, missing commits can hide changes, so fetch more history or state the limit.

Check the doc's names, commands, defaults, and described behavior against the current code, even when no later commits appear. Report each doc as:

- **Accurate:** the claims you checked match the code. Say which.
- **Stale:** quote the claim and cite the code that contradicts it.
- **Can't tell:** name the missing evidence.

Correct stale claims only when the user asked for edits. If the doc keeps a change log, append an entry and leave earlier ones alone.

Adapted from Addy Osmani's [documentation-and-adrs](https://github.com/addyosmani/agent-skills/blob/main/skills/documentation-and-adrs/SKILL.md).
