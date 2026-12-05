# Claude implement-and-review workflow for High Fantasy (argo repo)

Justin Adkins's Godot 4.7 game, repo `William-Adkins/argo` (private). Box clone: `/home/box/zelda-game`.

## 0. Standing rule: the full workflow, every time
Every change Justin asks for in the game follows all three steps, with none skipped:
1. **Implement:** Claude Code, in a fresh session on Justin's Pro login, via `/home/box/engineer-bot/lead_bot.py`.
2. **Review:** a separate Cursor cloud agent running Composer 2.5, with no shared context.
3. **Fix:** Claude Code fixes the review's findings in a fresh session before the work counts as done.

The Cursor review is never skipped, even if Justin asks to merge quickly. Grok Bot flags that the review hasn't run yet and runs it before merging.
Enforcement: the lead bot's prompt makes Claude implement only (it has no reviewer worker), and Grok Bot's saved rules make it launch the Cursor review and the Claude fix pass for every game change.

## 1. Claude first
Every code change to the game is implemented by Claude first, so it uses Justin's Claude Pro quota. Every change is then reviewed by a separate, independent reviewer: a Cursor cloud agent running Composer 2.5 (model id `composer-2.5`, `fast: false`).
1. Claude Code via the lead bot (below), on Justin's Pro login (`ANTHROPIC_API_KEY` must be unset).
2. If Claude's quota is exhausted, fall back to a Cursor cloud agent.
3. Grok Bot writing game code itself comes last.

Overview of each task: Claude Code implements it in a fresh session, Cursor (Composer 2.5) reviews it independently, Claude fixes what the review finds, and Grok Bot verifies the result.

## 2. The lead bot and sessions
- Script: `/home/box/engineer-bot/lead_bot.py`, using `claude_agent_sdk.query()` with the CLI at `/home/box/.local/bin/claude`.
- The lead bot does implementation only. Its Claude `reviewer` worker was removed on Dec 5, 2026, and its prompt says an independent Cursor Composer 2.5 agent reviews every change. Review belongs to Cursor (section 3).
- Per-task copies (`lead_bot_cave.py`, `lead_bot_tree.py`) also let the coder run headless Godot (`/home/box/godot-bin/`), render screenshots with `xvfb-run`, and `git add`/`git commit`. `git push` is always disallowed.
- **Each task starts a brand-new Claude Code session.** The bot never passes `resume` or `continue_conversation`, so no earlier session is reused and Claude keeps no memory between runs. A follow-up pass only knows what the new task prompt says and what is already committed in the code.
- Set `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0` so the lead waits for its subagents. `max_turns` is set by an environment variable.

## 3. Implement, then review (separate tools, separate models)
Per-task flow:
1. **Implement (Claude Code).** A fresh Claude Code session splits the task, sends the coding work to its coder subagent, runs the tests, and commits on the task branch. Claude does not review its own work.
2. **Review (Cursor, Composer 2.5).** A separate Cursor cloud agent running `composer-2.5` reviews the branch's diff against `main`. It shares no session, context or prompt history with the implementer; it gets only the task description and the code, so it brings no shared bias. It reports findings and does not rewrite the feature.
3. **Fix (Claude Code).** Real findings go back to a new fresh Claude Code session to fix and commit. Repeat review if the fixes are substantial.
4. **Verify (Grok Bot).** Grok Bot runs `slice_check`, `week1_check` and `quest_check` headless (`character_creation_check` already fails on main), renders screenshots, and looks at them.

Why Composer 2.5: GPT-5 is not offered in Cursor's cloud-agent model list. Composer 2.5 is Cursor's own coding model, built for code work and among the lightest on usage in the list, so it keeps reviews cheap while still being capable. It is also not Claude, so the reviewer stays independent from the implementer. (Exact per-model pricing was not checked; this is a judgment call. Switch to Grok 4.7 or Gemini 4 Neon at low effort if Composer reviews prove too shallow.)

Rules:
- The implementer and the reviewer are always different tools and different models: Claude Code implements, Cursor with Composer 2.5 reviews. Never let one session both write and approve the same change.
- Large features can take more than one implementation pass. Each pass is a fresh Claude session given a prompt describing what the previous pass did and what to fix.
- If a pass dies before committing, Grok Bot reviews its leftover edits, reruns the tests, and commits only the relevant files (never `_tmp/`, `_shots/` or stray `.uid` files). Example: on the elven tree, the second pass crashed on a JSON buffer overflow, and its edits were committed manually as `9dcf8e0`. Those edits still go through the Cursor review.

## 4. Branches
- Work happens on a new local branch off the latest `main`, for example `bot/elven-tree-20261204-235857` or `bot/cave-20261204-180758`.
- Nothing is pushed or merged until Justin says so. When he does, Grok Bot merges, reruns the tests, and pushes.
