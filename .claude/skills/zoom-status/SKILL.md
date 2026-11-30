---
name: zoom-status
description: Show read-only Zoom Canvas connection, initialization and project status.
disable-model-invocation: true
---

Read docs/architecture.md. Inspect active config and Git branch, HEAD and working tree. Check the connected Canvas server and verify mapped resource identities using the least costly supported reads. Report connection state, initialization state, pending creations, linked resources and inaccessible ones. If available, retrieve the latest confirmed Sessions entry and outstanding tasks only. Compare the checkpoint branch and commit with Git, and report missing or inconsistent evidence. Show unknowns when Canvas is unavailable. Do not modify local files or Canvas.
