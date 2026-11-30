---
name: zoom-resume
description: Restore project context in a fresh coding session from Zoom Canvas and Git.
disable-model-invocation: true
---

Read docs/architecture.md and validate .zoom/project.json. Inspect the Git branch, HEAD and working tree. Read the Overview first, then retrieve applicable ADRs, up to memory.maxRecentCheckpoints recent session entries, and outstanding tracker tasks. Use targeted queries when supported. Use lessons only when relevant to a blocker or next action.

Report current state, confirmed recent work, applicable decisions, open tasks, blockers, and one recommended next action. Compare evidence with Git and flag missing references, branch or commit differences and conflicting claims. Cite the document and entry IDs or links. This workflow is read-only. Wait for user direction before beginning implementation.
