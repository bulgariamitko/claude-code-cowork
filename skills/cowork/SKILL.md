---
name: cowork
description: Share this Claude Code session + project with collaborators and keep it live-synced (prompts, replies, file edits) via encrypted codes
argument-hint: "[code | once | sync | status | say <msg> | notify on|off | stop]"
disable-model-invocation: true
allowed-tools: Bash(node *)
---

## Cowork

Script: `~/.claude/skills/cowork/scripts/cowork.mjs`

Pick ONE command based on `$ARGUMENTS` and run it with Bash:

| `$ARGUMENTS` | Command |
|---|---|
| empty | `node ~/.claude/skills/cowork/scripts/cowork.mjs export ${CLAUDE_SESSION_ID} "${CLAUDE_PROJECT_DIR}"` |
| `once` | `node ~/.claude/skills/cowork/scripts/cowork.mjs export ${CLAUDE_SESSION_ID} "${CLAUDE_PROJECT_DIR}" once` |
| starts with `cCw_` (or `npx cc-cowork cCw_…`) | `node ~/.claude/skills/cowork/scripts/cowork.mjs import <the cCw_ code> "${CLAUDE_PROJECT_DIR}"` |
| `sync` | `node ~/.claude/skills/cowork/scripts/cowork.mjs sync ${CLAUDE_SESSION_ID}` |
| `status` | `node ~/.claude/skills/cowork/scripts/cowork.mjs status ${CLAUDE_SESSION_ID}` |
| `say <message>` | `node ~/.claude/skills/cowork/scripts/cowork.mjs say ${CLAUDE_SESSION_ID} '<message, single-quoted, with ' escaped as '\''>'` |
| `notify on` / `notify off` | `node ~/.claude/skills/cowork/scripts/cowork.mjs notify ${CLAUDE_SESSION_ID} on` (or `off`) |
| `stop` or `leave` | `node ~/.claude/skills/cowork/scripts/cowork.mjs stop ${CLAUDE_SESSION_ID}` |

### Rules

- Print the script output exactly as-is. No extra commentary.
- Exception — `sync`: after printing, if updates were received, briefly tell the user what the collaborator did and point out any conflicts.
- Exception — import: tell the user to exit and run the printed `claude --resume …` command to continue in the joined session.
