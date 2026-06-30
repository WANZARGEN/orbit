# Design: Surface & resume local Claude sessions in Orbit

Date: 2026-06-30
Status: Approved (pending spec review)
Branch: `feat/claude-session-sync`

## Problem

Orbit spawns each agent backend (`claude`, `codex`, ...) as a fresh PTY child from
the backend's configured command + args (`orbitd/src/session/registry.rs`). The
session-create API (`CreateSessionRequest` in `orbitd/orb-common/src/lib.rs`) only
accepts `tool / name / cwd / env` — there is no way to pass per-session arguments.

As a result there is no way, from the Orbit web UI, to **resume an existing local
Claude Code conversation**. Claude stores those conversations on disk; Orbit cannot
currently see them or continue one.

## Goal

From the web UI's New Session flow, let the user browse their **local Claude
sessions** (discovered live from disk) and resume one. The resumed session becomes a
normal Orbit session (attach/detach/list/stop all work as usual).

Scope is **read-only discovery + resume** (agreed option "A"). Orbit does not copy,
mirror, or two-way-sync Claude's conversation history into its own DB.

## Source of truth

Two distinct identities, deliberately kept separate:

| Identity | Owns | Stored where |
|---|---|---|
| **Claude session id** | conversation history (messages) | `~/.claude/projects/<encoded-cwd>/<uuid>.jsonl`, owned by the `claude` CLI |
| **Orbit session id** | the running process / PTY (12-char) | Orbit's in-memory SQLite DB |

The **list of past Claude sessions is never persisted by Orbit** — it is read live
from disk on each request, like a "recent files" dialog. Only when the user resumes
one does a normal Orbit session row get created. The conversation itself keeps living
in Claude's `.jsonl`; Orbit only wraps the `claude --resume` process.

## Claude on-disk layout (verified)

- Sessions live at `~/.claude/projects/<encoded-cwd>/<sessionId>.jsonl`.
- Folder name is the cwd with `/` replaced by `-`. **This encoding is lossy** (a real
  directory containing `-` is ambiguous), so we do **not** decode it. We read the
  real `cwd` from inside the file instead.
- Each `.jsonl` is one session; the filename (minus extension) is the Claude session id.
- Line entries carry `type` (`user`, `assistant`, `ai-title`, `last-prompt`, ...),
  and most carry `cwd`, `gitBranch`, `timestamp`.
- An `ai-title` entry carries `aiTitle` — a human-readable title (preferred for display).
- Scale observed: ~17 files, ~5 MB total. Scanning is cheap.

## Architecture

```
Browser (New Session modal)
   |  GET  /api/v1/claude/sessions          -> list local Claude sessions
   |  POST /api/v1/sessions { tool:"claude", cwd, resume_session_id }
   v
orbitd (Rust)
   |- claude_sessions module (NEW, read-only): scan ~/.claude/projects/* -> metadata
   |- registry.create_session: if resume_session_id, append `--resume <id>` to args
   v
PTY: claude <backend.args> --resume <id>     (cwd = the session's original directory)
```

The only new moving part in orbitd is a **read-only discovery module + one endpoint**.
The resume path is a one-field extension to the existing create flow.

## Components

### (1) orbitd — `claude_sessions` discovery module (new, read-only)

Scans `~/.claude/projects/*/*.jsonl` and returns a list of session metadata.

Per-file extraction:

| Field | Source | Notes |
|---|---|---|
| `claude_session_id` | filename (`<uuid>.jsonl`) | used for `--resume` |
| `cwd` | `cwd` field **inside** the file | not the folder name (lossy) |
| `title` | last `aiTitle`, else first `user` message (truncated ~80 chars) | display |
| `last_activity` | file **mtime** | sort key, obtained without parsing |
| `git_branch` | last `gitBranch` | optional, display only |

- Sort: `last_activity` descending. Grouping by cwd is done in the frontend.
- Reading strategy: use mtime for cheap sort/filter; parse only what's needed for
  title/cwd (first `user` line + tail for `aiTitle`/`cwd`/`gitBranch`). Whole-file
  parse is acceptable at current scale but the bounded read is the standard.
- `HOME` is resolved from the environment so the scan root is testable.

### (2) orbitd — REST endpoint (new)

```
GET /api/v1/claude/sessions
-> 200 [{ claude_session_id, cwd, title, last_activity, git_branch }]
```

- Same token-auth flow as the other `/api/v1/*` routes.
- Route added in `orbitd/src/server/mod.rs`; handler in `orbitd/src/server/api.rs`;
  scan logic in the new module.

### (3) orbitd — resume wiring (`CreateSessionRequest` extension)

Add `resume_session_id: Option<String>` to `CreateSessionRequest` in
`orbitd/orb-common/src/lib.rs`. In `registry.create_session`:

```rust
let mut args: Vec<String> = backend.args.clone();
if let Some(sid) = &req.resume_session_id {
    args.push("--resume".into());
    args.push(sid.clone());
}
```

- Meaningful only for the `claude` backend.
- `cwd` must be supplied by the client (the local session's cwd); without a matching
  cwd, `claude` cannot find the session.

### (4) web/frontend — New Session modal extension (`CreateSession` in `main.tsx`)

- When backend == `claude`, show a "Start new / Resume existing" toggle.
- On "Resume existing": call `GET /api/v1/claude/sessions`, render the list
  (title + cwd + relative time + branch), with a filter input.
- Selecting an item auto-fills the cwd field (read-only) from that session's cwd.
- Create posts `{ tool:"claude", cwd, resume_session_id }`.

### (5) web/backend — reverse proxy

No real work: `/api/v1/*` already passes through to orbitd, so the new endpoint is
covered. Verify only.

## Data flow

1. User opens New Session modal, selects backend = claude.
2. Toggles "Resume existing" -> `GET /api/v1/claude/sessions`
   -> orbitd scans `~/.claude/projects/*/*.jsonl`, parses metadata, sorts by
   `last_activity` desc, returns JSON.
3. User picks a session -> frontend fills cwd (read-only) from that session.
4. Create -> `POST /api/v1/sessions { tool:"claude", cwd, resume_session_id }`.
5. `create_session`: look up claude backend, `args = [..backend.args, "--resume", <id>]`,
   spawn PTY in cwd, INSERT Orbit session (status=running).
6. Response: an ordinary Orbit `Session`.
7. Frontend attaches (WebSocket); claude restores the conversation and continues
   appending to the same `.jsonl`. From here it is a normal Orbit session.

## Error handling

| Situation | Handling |
|---|---|
| `~/.claude/projects` missing | return empty list `[]` (not an error) |
| Broken/partial jsonl line | skip the line, build metadata from what parses |
| No `user` message and no `aiTitle` | title falls back to last path segment of cwd |
| `resume_session_id` with tool != claude | **400** "resume is only supported for the claude backend" |
| `resume_session_id` present but cwd missing | **400** "cwd required when resuming" |
| Session file deleted between listing and spawn | spawn still succeeds; claude starts empty or errors in-PTY. Orbit does not pre-validate (YAGNI) |
| Unreadable file (e.g. `0700` worktree dir) | silently exclude that entry |

## Testing

- **Rust unit (discovery)**: build a fake `~/.claude/projects` in a temp dir
  (valid jsonl / no aiTitle / broken line / empty file / unreadable) via injected
  `HOME`; assert correct metadata, sort order, and title fallback.
- **Rust unit (resume wiring)**: factor command-assembly into a pure function;
  assert `--resume <id>` is appended when `resume_session_id` is set, and that a
  non-claude tool yields 400.
- **Manual / integration**: resume a real Claude session from the web UI; confirm the
  conversation is restored and continues appending to the same `.jsonl` (also
  confirms the "same-file append on `--resume`" assumption).

## Out of scope (YAGNI)

- File watching / live list refresh (option B).
- Two-way metadata sync into Orbit's DB (option C).
- Resume for non-claude backends (codex/opencode/pi) — the discovery endpoint and
  the `resume_session_id` semantics are claude-specific for now.
- Pre-validating that a session file still exists before spawn.
