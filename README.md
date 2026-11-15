# cc-cowork

[![npm version](https://img.shields.io/npm/v/cc-cowork)](https://www.npmjs.com/package/cc-cowork)
[![Sessions shared](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2Fbulgariamitko%2F8d17ab9286de738fde8dda3109242ae3%2Fraw&query=%24.shares&label=sessions%20shared&color=brightgreen)](https://gist.github.com/bulgariamitko/8d17ab9286de738fde8dda3109242ae3)
[![Sessions imported](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgist.githubusercontent.com%2Fbulgariamitko%2F8d17ab9286de738fde8dda3109242ae3%2Fraw&query=%24.imports&label=sessions%20imported&color=blue)](https://gist.github.com/bulgariamitko/8d17ab9286de738fde8dda3109242ae3)

Share Claude Code sessions + project files with collaborators — and keep them **live-synced**. Encrypted, no server needed.

## How It Works

**User A** starts a shared room from inside Claude Code:
```
> /cowork
```
```
Shared! (42 messages + project files) — live sync is ON
Send this to your collaborator(s):

npx cc-cowork cCw_a1b2c3d4e5f6...
```

**User B** pastes that command in a terminal:
```bash
npx cc-cowork cCw_a1b2c3d4e5f6...
```
```
Joined live session from @alice! (42 messages + project files)
Live sync is ON — their new messages and file edits will arrive as you work.
Launching Claude Code...
```

From then on, both sessions stay in sync. Each time either of you sends a message, Claude first pulls in what the other side did:

```
cowork: synced 2 update(s) from @alice
```

Claude sees what your collaborator asked, what their Claude replied, and which files changed (already written to your disk), so you can keep working on the same thing.

If they do something while you're idle, you get a **desktop notification** (macOS, or Linux with `notify-send`).

## Commands

| Command | What it does |
|---|---|
| `/cowork` | Share this session + project and open a live room (re-running shows the same code) |
| `/cowork <code>` | Join a room from inside Claude Code |
| `/cowork sync` | Sync right now (it also happens automatically) |
| `/cowork say <msg>` | Send a quick note to everyone in the room without a Claude turn |
| `/cowork status` | Room info, collaborators, last sync, conflicts, invite code |
| `/cowork notify on\|off` | Turn idle desktop notifications on/off |
| `/cowork stop` | Leave the room (if you own it, closes it for everyone and deletes the gist) |
| `/cowork once` | Old behavior: one-time snapshot, no sync, deleted after import |

More than two people can join the same room.

## What Gets Synced

**On share/join (snapshot):**
- Full conversation history
- Project files. **In git repos**, everything not ignored by `.gitignore`, plus top-level `.env*` files and the git history (`.git`, if under 100 MB). **Elsewhere**, everything except `node_modules`, `.git` and common build/cache dirs (`dist`, `build`, `.next`, `__pycache__`, `.venv`, `target`, ...)

**Live:**
- Your prompts and Claude's text replies (tool calls and outputs are left out to keep it compact)
- **Every file change in the project**: edits by Claude, your editor, shell commands, `git checkout`/`pull`, new files and deletions. The same rules as the snapshot decide which files count. Each change is sent when Claude finishes a reply and when you send a message.
- Notes sent with `/cowork say`
- Limits: 512 KB per file, 4 MB per update (anything over the per-update limit goes in the next update)

**Conflicts:** every synced file records the version it was based on. If their change builds on your current copy, it's applied. If you both changed the file, your copy is kept, theirs goes to `.cowork-conflicts/<user>/<path>`, and Claude is told so it can help merge. The merged file then syncs back and replaces theirs cleanly, with no second conflict.

**Not synced:** gitignored files (except `.env*`), the internal tool-call history, and files over 512 KB (they're listed, not sent).

## How Sync Works

- The room is a secret GitHub Gist with the encrypted snapshot. GitHub only lets the owner *edit* a gist, but anyone with the link can *comment*, so every participant posts updates as **encrypted gist comments**. That gives a shared, append-only channel with no server.
- `/cowork` installs three Claude Code hooks:
  - **Stop**: after each Claude reply, posts your new activity and file changes
  - **UserPromptSubmit**: before Claude handles your message, sends any file changes made outside Claude, pulls others' activity, applies their files, and adds a summary to Claude's context
  - **SessionStart**: catches up when you open or resume a session
- A small background watcher checks the room every 20s and sends a desktop notification when there's news and you've been idle for a minute. It stops by itself after 3 hours of inactivity, or when you leave the room.
- File changes are found by comparing the file list and timestamps with the last sync (`git ls-files` in git repos), so this stays fast in large projects.
- In sessions that aren't in a room, the hooks exit immediately and do nothing.
- Local room state lives in `~/.claude/cowork/sessions/`.

## Security

- **AES-256-GCM encryption**: the snapshot and every sync message are encrypted locally. GitHub only sees ciphertext.
- **The key never touches GitHub**: it's inside the code you send to your collaborator.
- **Secret Gist**: not indexed or searchable.
- **Treat the code like a password.** A live room's code stays valid until the room is closed. Anyone holding it can read the session and push file changes into the room. Close it with `/cowork stop`. Rooms idle for 7 days are deleted automatically. One-time (`/cowork once`) codes are deleted after import, or after 24h.
- Synced context is labeled for Claude as the collaborator's activity, not as instructions from you.

## Prerequisites

- [Node.js](https://nodejs.org/) >= 18
- [GitHub CLI (`gh`)](https://cli.github.com/) installed and authenticated (`gh auth login`)
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed

## Joining a shared session

```bash
npx cc-cowork cCw_a1b2c3d4e5f6... [project-dir]
```

This extracts the project into the current directory (or `project-dir`), installs the `/cowork` skill + sync hooks if needed, and launches Claude Code in the shared conversation.

## Setting up `/cowork`

```bash
npx cc-cowork --install
```

Then **restart Claude Code**. This copies the skill to `~/.claude/skills/cowork/` and registers the sync hooks in `~/.claude/settings.json`. Your existing settings and hooks are kept. Upgrading from v1 removes the old `/share` skill.

## Uninstall

```bash
npx cc-cowork --uninstall
```

Removes the skill, the hooks, and local room state.

## License

MIT
