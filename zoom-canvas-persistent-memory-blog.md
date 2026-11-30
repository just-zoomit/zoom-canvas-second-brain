# Use Zoom Canvas as Persistent Memory Across Claude Code Sessions

Build a feature in one Claude Code session, then close it. In a new session, use Zoom Canvas to recover what you built and read a requirement you added by hand. You’ll see that requirement take effect in your browser.

## What you’ll need

- This repository and a browser
- Node.js with npm for the pinned Claude Code launch command
- A Zoom account with Canvas access and Marketplace app permissions if you’re setting up the direct CLI connection

Build Focus Board across two independent Claude Code sessions. You’ll see the progress bar move in the first session and watch Reset return it to zero in the second. One Zoom Canvas document carries the work between sessions.

## Set up Focus Board

**Open `apps/focus-board/index.html` in your browser** from the repository you downloaded or cloned. On macOS, you can also run this from the repository root.

```sh
open apps/focus-board/index.html
```

Check and uncheck one task. Keep the browser tab open so you can reload it after each change.

**Launch Claude Code from the repository root.** Follow [Zoom MCP setup](docs/zoom-setup.md) if you need to connect `zoom-canvas`. If you already have a connected entry under another name, use that name in the prompts below.

```sh
npx --yes @anthropic-ai/claude-code@2.1.229
```

## Session one Add progress and capture the work

**Paste into Claude Code.**

```text
Edit apps/focus-board/index.html to add a progress bar above the Focus Board task list.
Show the number of completed tasks out of the total.
Update the bar and count whenever a task is checked or unchecked.
Keep everything in this HTML file and leave the Reset button for a later session.
```

**Reload the page in your browser.** Check two tasks, then uncheck one. Look for the count and bar to move from 0 of 3 to 2 of 3 and then 1 of 3.

**Paste into Claude Code after confirming the browser check.**

```text
I verified in the browser that the progress count moved from 0 of 3
to 2 of 3 and then 1 of 3.

Set up Zoom Canvas project memory for Focus Board using zoom-canvas.
Ask whether I already have a Canvas document I want to reuse. Then
propose one document named Focus Board Project Memory with Current
state, Decisions, and Next task.
Record the progress behavior I verified and that progress is calculated
from the current checkboxes. Leave a Reset button as the next task.

Show me the proposed document and wait for explicit approval before
writing. After saving, return its Canvas document ID and link
if available.
```

**Review and approve the proposed write.** Open the returned document in Canvas. Confirm the browser result and the open Reset task are there. Keep the document ID for the next session.

## Add a requirement in Canvas

**In Canvas**, paste this line under **Next task** and save the document.

```text
Reset must clear every checkbox and return the progress bar to zero.
```

## Session two Read the handoff and implement Reset

**Exit Claude Code and start a fresh session** from the same repository root, without resuming the previous conversation.

```sh
npx --yes @anthropic-ai/claude-code@2.1.229
```

**Paste into Claude Code** after replacing the placeholder with the document ID from session one.

```text
Use zoom-canvas to read Canvas document <FOCUS_BOARD_DOCUMENT_ID>.
Summarize what Focus Board already does and quote the Reset requirement
from the document. Cite the Canvas document ID or link. Before changing
anything, check that apps/focus-board/index.html matches the described progress
behavior and flag any discrepancy. Use read-only tools for this step.
```

**Check the response.** It should identify the existing progress bar and quote the sentence you added in Canvas. Once you see both, **paste the implementation prompt**.

```text
Implement Reset in apps/focus-board/index.html using the requirement you just retrieved
from Canvas. Keep the current checkbox behavior and progress calculation.
Tell me how to verify the result in the browser.
```

**Reload the page, check two tasks, and click Reset.** Verify that all checkboxes clear and progress returns to **0 of 3**. To keep the memory current, **paste this optional prompt** after you’ve verified the result. Replace the placeholder with your actual browser result.

```text
My browser check: <ACTUAL_BROWSER_RESULT>.

Use zoom-canvas to propose an update to the same Focus Board Project
Memory document. Record the check and, if it passed, mark Reset complete.
Preserve the Canvas requirement. Show the exact update and wait for my
explicit approval before writing.
```

You’ve seen Canvas carry the project state into a fresh coding session and supply the requirement for a visible change. To adapt the same workflow to an existing project, launch Claude Code from that project’s folder, choose one verifiable change, and save what changed, what you checked, and the next task in its own Canvas document.
