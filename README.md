# Use Zoom Canvas as Project Memory with Claude Code

Build **Focus Board**, a small HTML task list, across two Claude Code sessions. Add a progress bar, save the project context in a Zoom Canvas document, then start a fresh session and use that document to implement Reset.

## Start the tutorial

- [Focus Board walkthrough](docs/demo-walkthrough.md) contains the setup, copyable prompts, browser checks, and the fresh-session test.
- [Focus Board starter](apps/focus-board/index.html) opens directly in a browser. It needs no build tools or application server.
- [Zoom MCP setup](docs/zoom-setup.md) covers the server name, Marketplace configuration, and the verified authentication route.

Open the starter in your browser and launch Claude Code from this repository’s root. To adapt the workflow to your own code, launch Claude Code in the project you want it to work on, choose a small change, and create a Canvas memory document for that project.

## Additional project memory patterns

For a project that needs separate documents for decisions, sessions, lessons, and tasks, this repo also contains optional Claude Code skills and templates. See the [memory contract](docs/architecture.md), [troubleshooting](docs/troubleshooting.md), and [validation record](docs/validation.md) for that setup.
