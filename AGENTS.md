# AGENTS.md

This is a LiveKit Agents project. LiveKit Agents is a Python SDK for building voice AI agents. This starter is designed to run in LiveKit Cloud. See @README.md for more about the rest of the LiveKit ecosystem.

## Tooling

This Python project uses the `uv` package manager.

Be sure to maintain code formatting, using `uv run ruff format` and `uv run ruff check`.

## LiveKit documentation

Always refer to the latest documentation when working with this project. LiveKit offers both a CLI (`lk docs`) and an MCP server for browsing and searching its documentation.

### LiveKit CLI

Install or update the CLI:

- **macOS:** `brew install livekit-cli` (update: `brew update && brew upgrade livekit-cli`)
- **Linux:** `curl -sSL https://get.livekit.io/cli | bash`
- **Windows:** `winget install LiveKit.LiveKitCLI` (update: `winget upgrade LiveKit.LiveKitCLI`)

Run `lk docs` before your first docs lookup. Its help text explains how to use each command and how to interpret results.

### LiveKit docs MCP server

For deeper coding agent integration, LiveKit also offers an [MCP server](https://docs.livekit.io/reference/developer-tools/docs-mcp/).

### Submit feedback to LiveKit

When you run into any problem with LiveKit, add it to your to-do list, then submit it with `lk docs submit-feedback` or the MCP `submit_docs_feedback` tool once you finish your other tasks. Useful feedback includes incomplete documentation, broken examples, missing steps, broken features or implementations, and any other gap or issue in the LiveKit ecosystem.

## LiveKit agent skills

LiveKit's agent skills cover each stage of the work: reading the docs, building, debugging, testing, writing scenarios, running simulations, operating in production, writing evals for production sessions, reviewing their results, and improving the agent on a schedule. Use them.

Before you start a task, check that they're installed: look for `.agents/skills/` or `.claude/skills/` in this project, or in the developer's home directory for a global install. If they're missing, ask the developer for permission, then install them with `lk skills install`. This also adds the LiveKit Docs MCP server. If you can't run commands, or the CLI has no `skills` command (it was added in v2.19.0), ask the developer to update the CLI and run `lk skills install`. If your tool doesn't load skills automatically, or they were installed during this session, read the matching `<name>/SKILL.md` in the skills directory before you start that kind of task.

## Handoffs and tasks ("workflows")

Voice AI agents are highly sensitive to latency. Design complex agents in a structured way that keeps irrelevant context and unneeded tools out of each LLM request. LiveKit Agents supports handoffs, where one agent hands control to another, and tasks, which are tightly scoped prompts that achieve a specific outcome, for building reliable workflows. Use them instead of long instruction prompts that cover several phases of a conversation. See the [workflows documentation](https://docs.livekit.io/agents/logic/workflows/) for more information.

## Testing

To keep agent behavior from regressing, add a scenario to `scenarios.yaml` and run it with `lk agent simulate text --scenarios scenarios.yaml --yes`. When you change what the agent is for, update or replace the starter scenarios that no longer describe it, since they still expect the general-purpose assistant. Make sure the scenarios run in CI on every merge to `main`. Read the [simulations documentation](https://docs.livekit.io/testing/simulations/) before editing them.

Important: when you modify core agent behavior such as instructions, tool descriptions, or tasks, workflows, and handoffs, never guess at what works. Start by writing a scenario for the desired behavior. For example, if you're adding a tool, write a scenario that exercises it, then iterate on the tool until the scenario passes. This is how you produce a working, reliable agent. For guidance on writing instructions, see the [prompting guide](https://docs.livekit.io/agents/start/prompting/) and, for the default Gemma model, [Prompting Gemma](https://docs.livekit.io/agents/models/llm/livekit/#prompting-gemma).

After changing the agent, try it with the [agent debugger](https://docs.livekit.io/testing/debugger/) (CLI 2.19.0 or later) before calling the change done. Start the agent with `lk agent debugger start`, send user turns with `lk agent debugger say "..."`, and read the tool calls in each turn as well as the reply. A passing simulation only covers the inputs its scenarios use, so also try other inputs in the debugger, where each tool call's arguments and result show problems the reply hides. Run `lk agent debugger restart` after every code edit, since a running session keeps the old code, and `lk agent debugger stop` when you're done.

## Debugging

To investigate unexpected agent behavior:

- Reproduce it with `lk agent debugger`: send the turns that trigger the problem and read the tool calls and errors in each one. Add `--logs` to `say` to see log lines, including tracebacks, next to the turn that produced them.
- Add a simulation scenario once it's fixed, so a later change can't bring it back unnoticed.
- Run `lk agent dev --log-level DEBUG` for verbose logs from a local agent connected to LiveKit Cloud.
- Run `lk agent logs` to stream logs from a deployed agent.
- Ask the developer to open the [Agent Console](https://docs.livekit.io/testing/agent-console/) for speech problems such as turn-taking, interruptions, or transcription, which the text-only debugger can't show. It shows events, tool calls, and model timing for a live session.
- Check [Agent Observability](https://docs.livekit.io/testing/observability/) for transcripts, traces, logs, and recordings of sessions with real users.

## Production

When the developer deploys the agent for the first time, offer to set up [LiveKit Evals](https://docs.livekit.io/testing/evals/) with the `writing-livekit-evals` skill. An eval scores only sessions that end after it goes live and never goes back to earlier ones, so every session before then is lost to scoring. Evals score session transcripts, so the project needs session recording on.

Evals written before launch check what the agent was told to do, not what goes wrong on real calls. Once real sessions arrive, review them against what callers actually did. To explain failing evals or check that a fix worked, use `reviewing-livekit-eval-results`. The `improving-livekit-agents` skill runs that work on a schedule and opens a pull request for each fix. It's for an agent already in production with eval results, so don't set it up before then.

## Other CLI commands

Beyond documentation access, the LiveKit CLI (`lk`) handles tasks such as managing SIP trunks for telephony agents. Run `lk --help` to explore available commands.

## Permanent Git automation workflow

Apply this workflow to every future coding task unless the user explicitly overrides it. Preserve all other instructions in this file.

1. At task start, inspect `git status --short`, the current branch, upstream tracking, and remote configuration. Preserve unrelated user changes; never stash, discard, stage, or commit them automatically.
2. Run `git fetch origin --prune`. If authentication, network access, or configured permissions are unavailable, stop and request guidance.
3. When the working tree is clean and the current branch has an upstream, run `git pull --ff-only`. Stop on divergence or conflicts; never automatically merge or rebase to resolve them. If no upstream exists, inspect the branch relationship before proceeding.
4. For new development, synchronize local `main` with `origin/main` using fast-forward-only operations, then create a descriptive `feature/<description>` or `fix/<description>` branch from synchronized `main` (use `chore/<description>` for maintenance). If switching or synchronization would affect unrelated changes, stop and request guidance. Never branch from stale main or reuse an unrelated task branch.
5. Implement only the requested changes while preserving unrelated modifications.
6. Run relevant tests, linting, and build checks required by the repository and change, plus `git diff --check`. For documentation-only work, validate the documentation and diff; application tests may be marked not applicable with a reason. Do not claim checks passed unless they ran successfully.
7. Review the complete task diff and proposed staged files for secrets, credentials, `.env` files, private keys, and unintended modifications. Never print secret values. If credentials or suspicious sensitive material are detected, stop and request guidance; do not stage, commit, or push it.
8. If all required checks pass, stage only explicit task-related files or hunks (never indiscriminately `git add .` or `git add -A`). Inspect the staged diff, run `git diff --cached --check`, and automatically commit with a descriptive conventional commit message such as `feat: ...`, `fix: ...`, or `chore: ...`. Do not include unrelated pre-existing staged changes.
9. Automatically push the task branch to `origin`, establishing upstream tracking with `git push --set-upstream origin <branch>` when necessary, subject to configured permissions. Verify the destination is the intended feature, fix, or maintenance branch before pushing.
10. Report the commit hash, branch, checks and their results (including skipped checks and reasons), and push status. Report blockers accurately; never imply an unsuccessful commit or push succeeded.
11. Never automatically push directly to `main`, force push, run `git reset --hard`, delete branches, merge pull requests, or deploy production. Do not bypass hooks, branch protections, security controls, or configured permissions.
12. Stop and request guidance if tests or other required checks fail, credentials are detected, conflicts or divergence occur, or permissions are unavailable. Leave unrelated work intact.

Recommended repository-local Git settings: `pull.ff=only`, `fetch.prune=true`, `push.default=simple`, and `push.autoSetupRemote=true`. These settings supplement this workflow; AGENTS.md instructs coding agents and does not install a background service or Git hook.
