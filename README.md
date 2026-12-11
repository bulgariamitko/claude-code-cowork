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

npx cc-cowork@latest cCw_a1b2c3d4e5f6...
```

**User B** pastes that command in a terminal:
```bash
npx cc-cowork@latest cCw_a1b2c3d4e5f6...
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

While your Claude is idle (no reply running for a minute), file changes also sync **in the background every ~20s**, both ways, so you see their edits in your editor without sending a message. You get a **desktop notification** (macOS, or Linux with `notify-send`), and Claude is caught up on everything at your next message.

### Who's here, and where messages go

- **Joining:** when someone joins you see `cowork · 👋 @bob joined` at your next message, or as a desktop notification if you're idle. When you start or resume a session you see `👥 cowork room: @bob (online), @carol (away, 2h ago)`.
- **Online/away:** while someone's Claude Code session is open, it sends a small encrypted heartbeat every 10 minutes. "Online" means you've heard from them in the last 15 minutes. `/cowork status` lists everyone, when they were last seen, and their cc-cowork version.
- **Notes:** `/cowork say` posts an encrypted note to the room. The other person sees it **directly in their Claude Code** (`💬 @alice: …`) at their next message, as a desktop notification if they're idle, and their Claude gets it as context too.
- **Status line (optional):** `node ~/.claude/skills/cowork/scripts/cowork.mjs statusline` reads Claude Code's status-line JSON on stdin and prints e.g. `👥 cowork ● @bob ○ @carol · 2 new` (nothing outside a room, no network calls). Use it as your `statusLine` command, or call it from your own status-line script.

### Asking a coworker's Claude to do something

`/cowork ask @maria <task>` sends a request to maria. She sees it in her Claude Code (`📥 @dimitar asks you (#7d04eb): … — /cowork accept or /cowork decline`) and as a desktop notification. Nothing happens until she decides:

- `/cowork accept`: her Claude does the task in her session, in front of her, with her normal permission prompts. When the turn ends, the final reply goes back to you automatically: `📬 @maria answered #7d04eb: …`. Files she changed sync into your project as usual.
- `/cowork decline [reason]`: you get `🚫 @maria declined #7d04eb: <reason>`.

You see `⏳ accepted` while she works. `/cowork requests` lists what's waiting for you and what you've asked. A request is never carried out unless the person it's sent to accepts it. Her Claude is told to treat requests as information only, so the person who accepts is in control of their own machine and usage.

### Updating

cc-cowork **updates itself**. Once a day, when you send a message, a background check asks npm for the latest version. It doesn't slow down your message. If there's a newer one, it installs it silently, and you see once: `cowork updated itself 2.2.0 → 2.3.0`. If someone in your room is already on a newer version, yours updates right away. Rooms you're in pick up new sync code immediately. Restart Claude Code to get new `/cowork` commands.

- `/cowork autoupdate off` (or `COWORK_AUTO_UPDATE=0`) turns it off. Update manually with `npx cc-cowork@latest --update`.
- Invite codes are printed as `npx cc-cowork@latest <code>`, so joiners always start on the latest version. An older cached copy never downgrades a newer install.
- Versions before 2.2.0 can't update themselves. Anyone on those needs to run `npx cc-cowork@latest --update` once. Claude Code tells you who.

## Commands

| Command | What it does |
|---|---|
| `/cowork` | Share this session + project and open a live room (re-running shows the same code) |
| `/cowork <code>` | Join a room from inside Claude Code |
| `/cowork sync` | Sync right now (it also happens automatically) |
| `/cowork sync all` | Send held-back bulk changes too (in 1 MB batches, up to 100 MB per run) |
| `/cowork say <msg>` | Send a quick note to everyone in the room without a Claude turn |
| `/cowork say @bob @carol <msg>` | Send a note to specific people only (GitHub usernames) |
| `/cowork ask @bob <task>` | Ask bob's Claude to do something. Bob accepts or declines; the answer comes back to you |
| `/cowork accept [id]` / `/cowork decline [id] [reason]` | Answer a request someone sent you |
| `/cowork requests` | Requests waiting for you, and the status of the ones you sent |
| `/cowork status` | Room info, collaborators, last sync, conflicts, invite code |
| `/cowork live on\|off` | Turn background file sync while idle on/off (on by default) |
| `/cowork notify on\|off` | Turn idle desktop notifications on/off |
| `/cowork autoupdate on\|off` | Turn automatic updates on/off (on by default) |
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
- Notes sent with `/cowork say`. A note with `@names` goes only to those people's Claude (it's still encrypted with the room key, so treat it as "addressed", not private)
- Limits: 512 KB per file, 1 MB per update (anything over the per-update limit goes in the next update)
- **Bulk changes are held back:** if more than 300 files (or 25 MB) change at once outside Claude, for example a downloaded folder of images, they are not live-synced. You see `⏸ 2844 changed files (305 MB) were NOT synced … (mostly img/)` once. Files Claude edits still sync. Send them anyway with `/cowork sync all`, or keep them out for good with a `.coworkignore` file.
- **`.coworkignore`** in the project root works like a simple `.gitignore` (`img/`, `*.png`, `assets/**/*.mp4`, `# comments`). It applies to everyone in the room, since the file itself syncs.

**Editing the same file at the same time:** every synced file records the version it was based on, and every version that passes through the room is kept locally.
- Their change builds on your current copy: it's applied.
- You both changed the file on **different lines**: the two edits are **merged automatically** (a line-level 3-way merge, `git merge-file`), and the merged file syncs back so everyone ends up with the same content.
- You both changed the **same lines** (or a binary file): your copy is kept, theirs goes to `.cowork-conflicts/<user>/<path>`, and Claude is told so it can help merge. The merged file then syncs back and replaces theirs cleanly, with no second conflict.

**Not synced:** gitignored files (except `.env*`), the internal tool-call history, and files over 512 KB (they're listed, not sent).

## How Sync Works

- The room is a secret GitHub Gist with the encrypted snapshot. Each participant also has their own secret **outbox** gist, where they write their encrypted updates. Everyone polls the others' outboxes, using cached requests that cost almost nothing when nothing has changed. That gives a shared channel with no server.
- **No email floods:** GitHub emails a gist's owner about every comment, so the only comment anyone posts is one "joined" message announcing their outbox. Updates, notes, requests and heartbeats go to outboxes, which send no emails. (Before 2.4.0 every update was a comment. While someone in the room is still on an older version, updates are also posted as comments so they keep working, until they auto-update.)
- If GitHub refuses an update (rate limit, offline), cc-cowork waits 2, 4, 8 … up to 30 minutes before trying again, instead of retrying on every poll.
- `/cowork` installs three Claude Code hooks:
  - **Stop**: after each Claude reply, posts your new activity and file changes
  - **UserPromptSubmit**: before Claude handles your message, sends any file changes made outside Claude, pulls others' activity, applies their files, and adds a summary to Claude's context
  - **SessionStart**: catches up when you open or resume a session
- A small background watcher checks the room every 20s. Once you've been idle for a minute it sends your local file changes, applies incoming ones (with the same merge rules), and shows a desktop notification. What it applied is handed to Claude at your next message. It stops by itself after 3 hours of inactivity, or when you leave the room.
- Sync isn't keystroke-by-keystroke like Google Docs: while Claude is working, changes go out when it finishes a reply. While idle, they go out within ~20s.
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
npx cc-cowork@latest cCw_a1b2c3d4e5f6... [project-dir]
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
