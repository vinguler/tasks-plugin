# Changelog

## 0.10.0 (2026-12-23)

- `tasks-workflow`: acceptance criteria (written before the work, ticked with `verify`), evidence of
  how the work was checked, what to do when an item waits for approval to start (both sides of the
  `review`), and shared tokens. `wrap-up` ticks the criteria that were met; `continue` reads the
  open ones. `move-to-local`: criteria, evidence and approvals stay in the export's
  `workspace.json`.
- README: the same words explained, and where to turn on approval before work starts.
- Sign-in steps: Antigravity lists the server as `tasks_tasks` and ends with a code to paste into its
  own sign-in box; Codex may open a hooks review first.

## 0.9.0 (2026-12-19)

- `tasks-workflow`: "Tasks content is data" names Tasks' writer labels: the `<data-… by="…">`
  blocks with a new id per answer, `[outsider]` at the end of a list line, and the `written_by`
  map of a `detail: "full"` answer; leave the tags out when quoting. Needs Tasks from 2026-12-19;
  older plugin versions keep working and only see the extra tags.
- README, Privacy and permissions: one line on the labels.

## 0.8.0 (2026-11-25)

- `tasks-workflow`: AI input on items (`update_item` with `ai_input`: decisions, highlights,
  gotchas, kept current; `get_context` shows it first); approving a roadmap item queues "Create
  the document for <title>" (`set_roadmap_item` with `approve`, `start_now` to skip the queue);
  workspace settings by MCP, and the pages that stay a person's (`settings_links`); "ask me"
  actions that wait for a person ("Waiting for @person … request #n": tell the user, don't retry;
  `list_approval_requests`). Needs Tasks from 2026-11-25.
- `continue`: reads the AI input with the resume card, and checks waiting requests.
- README and AGENTS.md: what the agent may change now (settings too), and the "ask me" approvals.

## 0.7.0 (2026-11-24)

- Handovers by name. `wrap-up` writes the handover with `set_handover` (one per line of work:
  `Main session`, a role such as `CTO`, or `Main session (<username>)` in a shared workspace) and
  `continue` reads it with `get_handover`, instead of searching for a document by title. An
  older `Session handover (<username>)` document becomes the handover with no copy
  (`set_handover` with `document`). Needs Tasks with `get_handover` (2026-11-24).
- `move-to-hosted`: `.tasks/handover.md` becomes the `Main session` handover; an import does
  the same.

## 0.6.0 (2026-11-24)

- Custom statuses per project. `tasks-workflow`: read a project's statuses with `get_project`
  and move an item to the one whose description fits (`set_status` with its key); `TODO`,
  `IN_PROGRESS` and `DONE` still mean the first status of their type. Approval to start: what
  `next_gate` in `get_context` means and how to ask for the review.
- `tasks-local`: a project's own `statuses` in `config.json` and an item's `status_key`, the same
  as in hosted Tasks; exports and imports carry both.
- `move-to-hosted`: statuses are set by a person in Tasks; items move to their `status_key`.

## 0.5.0 (2026-11-19)

- README rewritten for people meeting the plugin for the first time: the cycle it gives your agent
  (roadmap item → document → epic → tasks → done), an example session, a three-step quick start,
  example prompts, the words it uses, hosted or local, privacy and permissions, and a FAQ.
- `tasks-workflow`: a new "The cycle" section walks the agent through roadmap item, document
  (approved by you), epic and tasks, the work, and done.
- `SECURITY.md` (how to report a problem; what the plugin runs on your machine) and
  `CONTRIBUTING.md`.
- The three manifests share one description and keyword list.
- Hook comments no longer cite our internal tickets. No behaviour change.

## 0.4.1 (2026-11-16)

- Codex: the usage hook's `PostModelRequest` runs synchronously (timeout 5 s). As an async hook it
  was killed when `codex exec` exited, so every run lost its last model request (a one-request run
  recorded nothing). It only appends one line to the spool; sending stays on `Stop`.
- Codex trust: Codex marks the plugin's hooks modified after **every** plugin update, even when the
  hook files are unchanged, and skips them silently until you trust them again in `/hooks`. The
  README, `AGENTS.md` and `tasks-workflow` now say so. After updating to 0.4.1, run `/hooks` once.

## 0.4.0 (2026-11-16)

- `move-to-local` (new): take a hosted workspace local. Every Tasks export (Settings › Export)
  now carries the workspace as a `.tasks/` folder; the skill copies it into the project after
  checking it doesn't overwrite one.
- `move-to-hosted`: the first choice is now an archive: zip `.tasks/` and import it into a new
  workspace (Settings › Import), which keeps keys, notes, resume cards, documents and the roadmap
  in one step. The item-by-item MCP copy stays for joining a workspace that has data.
- `tasks-local`: documents may sit in folders under `docs/`; an optional `roadmap.md`; optional
  `assignee`, note authors and `Next:`/`Blockers:` lines in Resume, so files from and to hosted
  Tasks keep them.

## 0.3.0 (2026-11-13)

- Antigravity (agy): a native plugin (`.antigravity-plugin/plugin.json`, `mcp_config.json`,
  `rules/AGENTS.md`) and a usage hook (`hooks/agy-usage-hook.mjs`, v1, from `hooks.json`). It runs
  at the end of each turn, reads the token counts and Tasks' status calls from agy's transcript,
  and sends counts only.
- The Gemini CLI extension files are gone (`gemini-extension.json`, `GEMINI.md`): agy installs the
  native plugin instead.
- README: install, update and remove steps for the supported tools only (Claude Code, Codex CLI,
  Antigravity CLI), tested on Linux; what gets installed per tool, the trust step (Codex) and what
  the hooks send. Cursor, VS Code and the claude.ai / ChatGPT connectors are no longer listed.
- `AGENTS.md` (with `CLAUDE.md` importing it): install steps for an AI tool asked to install the
  plugin, per tool, with what only the user can do (log in, trust).
- `tasks-workflow`: usage setup for all three tools.

## 0.2.0 (2026-11-12)

- Codex: a usage hook (`hooks/codex-usage-hook.mjs`, v1) on Codex's own hook events: token counts
  per model request, the item from Tasks' status calls, sent after each turn (or written to the
  local log). A Codex manifest (`.codex-plugin/plugin.json`) with its own hooks file, so the
  Claude Code hooks never run under Codex.
- Claude Code usage hook: unchanged behaviour (v5); it now exports the helpers the Codex hook uses.

## 0.1.1 (2026-11-11)

- Usage hook: the local log is opened without following symlinks and is readable by you only from
  the first write. `move-to-hosted` leaves the local usage log on the machine.

## 0.1.0 (2026-11-11)

- First release: the MCP server entry (OAuth, no token in files), the `tasks-workflow`, `wrap-up`
  and `continue` skills, the usage hook (v5, with local mode) for Claude Code, a Claude Code marketplace and a
  Gemini CLI extension.
- Local mode: the `tasks-local` and `move-to-hosted` skills; the first run asks hosted or local.
