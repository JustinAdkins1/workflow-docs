# Claude implement-and-review workflow for High Fantasy (argo repo)

Justin Adkins's Godot 4.7 game, repo `William-Adkins/argo` (private). Box clone: `/home/box/zelda-game`.

## 1. Standing rule: Claude first
Every code change to the game goes through Claude first, so it uses Justin's Claude Pro quota.
1. Claude Code via the lead bot (below), on Justin's Pro login (`ANTHROPIC_API_KEY` must be unset).
2. If Claude's quota is exhausted, fall back to a Cursor cloud agent.
3. Grok Bot writing game code itself comes last.

## 2. The lead bot and sessions
- Script: `/home/box/engineer-bot/lead_bot.py`, using `claude_agent_sdk.query()` with the CLI at `/home/box/.local/bin/claude`.
- Per-task copies (`lead_bot_cave.py`, `lead_bot_tree.py`) also let the coder run headless Godot (`/home/box/godot-bin/`), render screenshots with `xvfb-run`, and `git add`/`git commit`. `git push` is always disallowed.
- **Each task starts a brand-new Claude Code session.** The bot never passes `resume` or `continue_conversation`, so no earlier session is reused and Claude keeps no memory between runs. A follow-up pass only knows what the new task prompt says and what is already committed in the code.
- Set `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0` so the lead waits for its subagents. `max_turns` is set by an environment variable.

## 3. Implement, then review
Inside one session, the lead (the engineering lead system prompt) splits the task, sends the coding work to a **coder** subagent, then sends the result to a separate **reviewer** subagent, fixes real findings, runs the tests, and commits.
Large features can take more than one session ("passes"). Each pass is a fresh session given a prompt describing what the previous pass did and what to fix.
Then Grok Bot verifies independently: it runs `slice_check`, `week1_check` and `quest_check` headless (`character_creation_check` already fails on main), renders screenshots, and looks at them.
If a pass dies before committing, Grok Bot reviews its leftover edits, reruns the tests, and commits only the relevant files (never `_tmp/`, `_shots/` or stray `.uid` files). Example: on the elven tree, the second pass crashed on a JSON buffer overflow, and its edits were committed manually as `9dcf8e0`.

## 4. Branches
- Work happens on a new local branch off the latest `main`, for example `bot/elven-tree-20261204-235857` or `bot/cave-20261204-180758`.
- Nothing is pushed or merged until Justin says so. When he does, Grok Bot merges, reruns the tests, and pushes.
