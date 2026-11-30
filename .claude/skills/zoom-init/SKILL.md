---
name: zoom-init
description: Initialize or reconnect this Git repository's Zoom Canvas project memory.
disable-model-invocation: true
argument-hint: "[project name or existing Canvas references]"
---

User input: $ARGUMENTS

1. Read docs/architecture.md and docs/zoom-setup.md. Locate the Git root and inspect its sanitized remote, branch, stack, and relevant documentation. Verify that the connected Canvas tools support the proposed operations. Report unavailable authentication or tools and stop before any write.
2. Load and validate .zoom/project.json if present. Preserve its project ID and verified references. Check provided existing references by reading their project identity and role. Recover a previously created empty resource by its saved ID and exact title, then seed it only after verifying that it is empty and that the user confirms it is the intended resource. For a new project, agree on a stable unique project ID and ask whether another contributor already initialized it. Search by exact proposed titles and verify candidates by identity. Resolve ambiguity or inaccessible references without replacing or clearing them. Reconcile pending records using docs/troubleshooting.md. A complete verified mapping needs no creation.
3. Read the templates. Show proposed titles, destination, tracker representation, initial content, any relinks, and overview cross-reference plan. Wait for explicit approval. Only include observed project facts.
4. After approval and before creating anything, save the active config atomically. Run one initializer for the project at a time. Re-read config before each operation. For each missing role, search again and verify exact candidates before creating. Persist a pending create record keyed by role with the exact expected title and resource type before calling a create tool. Once creation returns an ID, atomically record the reference and clear that pending record before the next remote write. If creation or persistence is ambiguous, stop and reconcile the pending record against Canvas. Never blindly retry it. Keep any successfully created references.
5. Initialize empty documents from their templates. Prefer a single import when its live schema supports the needed content. For multi-step creation, record the ID first, inspect the existing content, and only seed a verified empty resource. If using a data table, verify its required columns and persist its ID before provisioning any missing columns. On rerun, list columns and add only verified missing ones under approval. Stop on schema conflicts. Use the tracker document fallback when capability or permissions for tables are unavailable before creation.
6. Once resources are verified, populate the Overview references section using a targeted update. Compare with current content first and skip an already correct section. Confirm readiness by reading back the resources and references. Report confirmed work, pending work, and returned Canvas links.
