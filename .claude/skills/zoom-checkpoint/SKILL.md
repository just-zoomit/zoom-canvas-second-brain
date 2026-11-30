---
name: zoom-checkpoint
description: Preview and save an approved checkpoint to Zoom Canvas.
disable-model-invocation: true
argument-hint: "[focus or checkpoint ID to reconcile]"
---

User input: $ARGUMENTS

1. Read docs/architecture.md. Validate the active config and repository association. Inspect branch, HEAD, working tree, recent commits, relevant changes and available session evidence. Handle unborn HEAD. Record dirty state separately from the commit and state which tests ran and their actual outcomes.
2. Read only the affected Canvas sections and use the session, ADR, lesson and tracker templates as applicable. Use a stable checkpoint ID with a UTC timestamp. Reuse it and any related entry IDs when retrying. Propose a new immutable session entry, ADRs only for significant decisions, and lessons only for verified root causes. Change the overview and tracker only when project state or tasks changed. Compare the proposal with the latest relevant checkpoint and existing related IDs and lessons. A repeated command with no meaningful new information should return without writing. Record provenance according to the memory contract.
3. Show the ID, destination documents and exact proposed content or field changes. Wait for explicit approval. Exclude credentials and raw logs. Re-read the affected content immediately before each write. If a target changed since the preview, show the revised changes and obtain fresh approval.
4. Use targeted inserts and updates. Check IDs before writing, and skip matching entries already present. Stop on ID conflicts or ambiguous outcomes until read-back resolves them. If there is no safe targeted operation, report the blocked write and preserve the existing content. Use a single writer for the checkpoint and avoid concurrent human edits to the targeted sections.
5. Confirm each write by reading back the affected entry or fields. For partial failures, report confirmed and pending updates with the checkpoint ID. On a retry, reconcile each affected resource by that same ID or approved field value before any write. Return links where available.
