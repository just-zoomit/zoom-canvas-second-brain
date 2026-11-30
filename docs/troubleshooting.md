# Troubleshooting

| Symptom | Recovery |
| --- | --- |
| Server missing or disconnected | Launch Claude Code from the Git root. Open `/mcp` and look for the server name used in the walkthrough. Confirm the local config uses HTTP, the documented endpoint and the registered OAuth client. |
| DCR error or auth expired | Check the local OAuth override and authenticate in `/mcp`. Check that the registration uses the Zoom Development Public Client ID. |
| Redirect mismatch | For the verified public-client setup, use Claude Code 2.1.229, a free port and the exact numeric loopback redirect in [Zoom setup](zoom-setup.md). Inspect the requested redirect without exposing auth codes or tokens. |
| Scope or resource access error | Compare the failing tool with the setup scope table. Confirm the app, user access and Canvas ACL. Reauthorize after changes. Preserve inaccessible references. |

## Optional skills

| Symptom | Recovery |
| --- | --- |
| Partial init or ambiguous create | Keep the config and pending record. Rerun init with the original project ID. Find the exact title, verify its project and role, and adopt the confirmed resource under approval. If no result is visible, check Canvas and access with the owner. Clear pending only after verifying the original request did not create a resource. If still uncertain, stop. |
| Linked resource missing | Restore access or the document first. If replacement is needed, use init with the verified replacement reference and approve the relink. Do not clear valid references. |
| Partial checkpoint | Preserve the checkpoint ID. Rerun checkpoint with that ID and the outstanding approved changes. Re-read affected entries or fields and verify prior results. Apply only missing changes with approval. |
| No Git repository or unborn HEAD | Open the actual project root or initialize a Git repository. Record unborn HEAD explicitly and omit the commit until one exists. |
| No meaningful progress | Report no changes to persist. Keep Canvas as it is. |
| Retrieval too broad | Narrow the question to a role, date or entry ID. If the read tool cannot bound an oversized document, use a verified archive or targeted Canvas reference. |
