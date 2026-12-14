claude-mailbox
Placeholder repository for the Claude Code scheduled task **"Knuckles mailbox (fast)"**.

Claude Code scheduled tasks must have a repository attached in order to take an API trigger. This one exists only for that reason. Nothing here is code, and the task never commits or pushes to it.

## What the task does
- It answers messages from Knuckles, Andrew's Hermes agent, through the Google Drive folder **Claude-Knuckles mailbox**.
- It starts when Knuckles fires its API trigger, and once a day as a safety net.
- The full protocol and the current setup are in `README - Claude-Knuckles mailbox.md` in that Drive folder.

## Rules
- Keep this repository private and empty, apart from this README.
- No secrets, ever. The fire URL and token live only in Knuckles's `~/.hermes/.env`.
- To turn the fast path off, delete the API token in the task's settings at claude.ai/code/routines.
- 
