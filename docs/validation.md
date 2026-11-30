# Validation

| Check | Status |
| --- | --- |
| Direct Zoom OAuth | Verified with Claude Code 2.1.229, the Zoom Public Client ID, PKCE and the numeric loopback callback. |
| Canvas discovery and reads | Verified tool discovery, file search and document reads through the authenticated CLI. The tool inventory can vary by authorization. |
| Project memory behavior | A prior live run verified Canvas writes, fresh-session recovery and recall of a human edit by document ID. |
| Focus Board tutorial | The direct-open, single-document walkthrough still needs a credentialed end-to-end run. |
| Compatibility | A new public-client login on newer Claude Code versions and token refresh remain unverified. |

## Focus Board acceptance check

Follow the [walkthrough](demo-walkthrough.md) and verify each visible result.

1. Open the starter directly from disk. Check and uncheck one of its three tasks.
2. Add the progress bar. Reload and check that the count moves from zero to two and back to one as you toggle tasks.
3. Approve the proposed Canvas write and verify the returned document contains the browser check and open Reset task.
4. Add the Reset requirement in Canvas. In a new Claude Code session, read the document by ID and confirm the response quotes the requirement and cites that document.
5. Implement Reset. Reload, check two tasks and confirm Reset clears them and returns progress to zero. If you opt into the final Canvas update, verify the actual result is recorded.

## Optional skills

The multi-document skills are an additional workflow. Validate initialization recovery, duplicate prevention, table provisioning and approval behavior separately before relying on those features. See the [memory contract](architecture.md).
