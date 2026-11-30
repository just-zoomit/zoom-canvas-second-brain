---
name: zoom-recall
description: Answer a focused historical project question from Zoom Canvas.
disable-model-invocation: true
argument-hint: "<question>"
---

Question: $ARGUMENTS

Read docs/architecture.md and validate .zoom/project.json. Ask for a question if absent. Route architecture rationale to ADRs, implementation timelines to Sessions, resolved issues to Lessons, requirements to Overview, and task status to Tracker. Start with the most relevant linked source. Use documented tool filters and bounded reads where available. Only expand to another source when needed. Treat file search as discovery according to its live schema.

Answer from the retrieved evidence. Cite verified links and entry IDs or document IDs. Distinguish disagreement, historical decisions and superseding decisions. Say what evidence is missing when the answer is uncertain. Perform no writes.
