# 8 Novel Patterns From My Claude Code Setup

These are 8 things from my `~/.claude/` configuration that I haven't seen in other people's setups. Each has what it does, why it matters, where the file lives in my install, and minimal steps to replicate. You're already a Claude Code user, so I'm skipping the primer on what skills / agents / hooks / MCP are.

Recommended install order is the order below — early items are safety nets, later items are quality multipliers.

---

## 1. Mandatory worktree safety for parallel sessions

**What it is.** A `SessionStart` hook that detects when more than one `claude` process is running in the same checkout, auto-creates a git worktree at `/tmp/<repo>-auto-<ts>-<pid>`, and prints a directive into the session telling Claude to `cd` into it before any `git add` / `git commit` / `git cherry-pick`.

**Why it matters.** Parallel Claude sessions in the same checkout share one `.git/index`. If session A stages files and session B runs `git commit`, B sweeps up A's unrelated work into B's commit. I've lost work this way. The hook makes it impossible to repeat the mistake.

**Where it lives.** Project-scoped: `<repo>/.claude/settings.json` (the hook entry) + `<repo>/scripts/claude-hooks/auto-worktree.sh` (the script). A short paragraph in the project's `CLAUDE.md` documents the manual fallback.

**How to replicate.**

1. Drop this script at `<repo>/scripts/claude-hooks/auto-worktree.sh` and `chmod +x` it:

```bash
#!/usr/bin/env bash
set -uo pipefail
CANONICAL="<absolute path to your repo>"

TOP="$(git rev-parse --show-toplevel 2>/dev/null || true)"
if [[ -z "$TOP" || "$TOP" != "$CANONICAL" ]]; then exit 0; fi

COUNT="$(pgrep -f 'claude --output-format stream-json' 2>/dev/null | wc -l | tr -d ' ')"
if [[ "${COUNT:-0}" -lt 2 ]]; then exit 0; fi

git -C "$CANONICAL" worktree prune 2>/dev/null || true
SLUG="auto-$(date +%s)-$$"
WT="/tmp/myrepo-$SLUG"
BR="wt/$SLUG"

if ! git -C "$CANONICAL" worktree add "$WT" -b "$BR" main >/tmp/wt-$$.log 2>&1; then
  echo "PARALLEL_SESSION_WARNING — $COUNT claude processes detected; auto-worktree failed:"
  cat /tmp/wt-$$.log
  rm -f /tmp/wt-$$.log; exit 0
fi
rm -f /tmp/wt-$$.log

cat <<EOF
PARALLEL_SESSION_DETECTED — $COUNT claude processes are active in this checkout.
Auto-worktree created: $WT (branch \`$BR\`).
You MUST \`cd $WT\` before any \`git add\`, \`git commit\`, or \`git cherry-pick\`.
EOF
```

2. Add the hook to `<repo>/.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      { "hooks": [ { "type": "command", "command": "bash <repo>/scripts/claude-hooks/auto-worktree.sh", "timeout": 10 } ] }
    ]
  }
}
```

3. Add a short rule to `CLAUDE.md` so Claude follows the directive even if the hook is bypassed.

**Gotchas.** The `pgrep` pattern matches the `--output-format stream-json` flag the CLI uses internally — works for the desktop app and `claude` invocations. If you wrap Claude in a different launcher, adjust the pattern.

---

## 2. Codex adversarial review (3 hard gates)

**What it is.** A rule + agent pair that puts OpenAI's Codex CLI in the loop as Claude's planning partner and pre-commit reviewer. Two AIs plan independently from your verbatim prompt, then converge or diverge. Codex re-reads the work twice more — once after implementation, once on the final diff.

**Why it matters.** Single-model planning has a known blind-spot problem: a model reviewing its own work shares its own assumptions. Two-model consensus surfaces disagreements before code is written, when changing direction is cheap. In practice this catches architecture mistakes, edge cases, migration hazards, and test gaps that one reviewer alone misses.

**Where it lives.** `~/.claude/rules/codex-adversarial-review.md` (the rule) + `~/.claude/agents/codex-reviewer.md` (the agent that wraps `codex exec review --base | --uncommitted | --commit`).

**How to replicate.**

1. Install Codex CLI: `brew install codex`, then `codex login`.
2. Ask me for both files — `codex-adversarial-review.md` and `codex-reviewer.md`. They're a few hundred lines combined and the wording matters; better to copy than retype.
3. The rule defines three hard gates:
   - **Planning**: dispatch `codex exec --full-auto "<user prompt verbatim>"` in parallel with Claude's own plan. Diff the two on approach, files touched, sequencing. Aligned → unified plan. Divergent → one round of mutual critique. Still split → `AskUserQuestion` with both options.
   - **Post-implementation**: invoke the `codex-reviewer` agent on `--uncommitted` immediately after coding, before the test suite runs. Focus: implementation bugs, missed edge cases, migration hazards, test gaps.
   - **Pre-commit**: same agent on `--uncommitted` after tests pass and before `git commit`.
4. The rule defines what counts as "non-trivial" so trivial fixes skip the gates: typo, single-line, rename, comment, formatting, config-only, test-only.

**Gotchas.** Hard gate semantics — when Codex returns findings, surface verbatim and stop. Don't autonomously override even findings that look like false positives. Cost is 1–3 min per gate; the cost buys catching blind spots Claude shares with itself.

---

## 3. Hookify plugin — turn preferences into actual hooks

**What it is.** A plugin that translates "from now on when X happens, do Y" preferences into real `PreToolUse` / `PostToolUse` / `UserPromptSubmit` / `Stop` hooks in `settings.json`. It also exposes `/hookify`, `/hookify-list`, and `/hookify-configure` slash commands.

**Why it matters.** This is the multiplier — once installed, every "remember to do X" or "stop doing Y" request becomes a real hook the harness enforces, instead of a memory entry Claude has to recall. Memory-based preferences are unreliable; hooks are deterministic.

**Where it lives.** `~/.claude/plugins/hookify/` (Python hooks at `pretooluse.py`, `posttooluse.py`, `userpromptsubmit.py`, `stop.py`) + `~/.claude/commands/hookify*.md` for the commands. Wired into the global hook chain via `~/.claude/settings.json`.

**How to replicate.** Ask me for the plugin bundle — it's not on a public registry I know of. Once installed, the workflow is: type `/hookify`, describe the behavior to prevent or enforce, and the command writes the rule file + updates `settings.json`.

**Gotchas.** Hook timeouts default short (10s in mine). If you write a hook that does network I/O, raise the timeout in the settings entry or it'll silently fail.

---

## 4. Continuous-learning instinct system

**What it is.** A skill (`continuous-learning-v2`) that observes sessions via hooks, distills patterns into atomic confidence-scored "instincts," and provides a path to evolve high-confidence instincts into proper skills, commands, or agents.

**Why it matters.** Most "remember this" systems just append to a flat memory file that grows forever and contaminates across projects. This one separates **project-scoped** instincts (only fire in the project where they were learned) from **global** instincts (apply everywhere) — preventing the failure mode where a rule learned in Project A starts misfiring in Project B.

**Where it lives.** `~/.claude/skills/continuous-learning-v2/` with `SKILL.md`, `agents/`, `hooks/`, `scripts/`, `config.json`. Slash commands: `/instinct-status`, `/instinct-export`, `/instinct-import`, `/promote` (project → global), `/projects` (list per-project stats), `/evolve` (analyze instincts and suggest skills/commands/agents to crystallize them into).

**How to replicate.** Ask me for the skill bundle. The interesting part is the lifecycle: instincts start at low confidence, gain confidence with reinforcement, and become candidates for evolution into a skill once they cross a threshold.

**Gotchas.** The hook overhead is small but non-zero. If your sessions are extremely high-frequency (autonomous loops), tune `config.json` to throttle observation.

---

## 5. Memory health audit + launchd quarantine

**What it is.** A `launchd` agent that runs a Python audit script twice a day. Stale memory files (untouched for 180 days) get moved into a `memory-repository/` quarantine directory rather than deleted, so they're recoverable but stop polluting the always-loaded index.

**Why it matters.** Memory entries silently rot — facts that were true a year ago aren't anymore, but Claude keeps citing them. Manual pruning never happens. Auto-quarantine keeps the index lean without losing history.

**Where it lives.** `~/Library/LaunchAgents/<reverse-dns>.memory-health.plist` + `~/.claude/hooks/<your-prefix>_memory_health_audit.py`. Logs at `/tmp/<label>.out.log` and `/tmp/<label>.err.log`.

**How to replicate.**

1. Drop a Python script at `~/.claude/hooks/memory_health_audit.py` that walks your memory dir, checks `mtime`, and `mv`s anything older than 180 days into `memory-repository/`. Add `--dry-run` and `--apply` flags.
2. Drop this plist at `~/Library/LaunchAgents/com.<you>.memory-health.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>com.you.memory-health</string>
  <key>ProgramArguments</key><array>
    <string>/usr/bin/python3</string>
    <string>/Users/you/.claude/hooks/memory_health_audit.py</string>
    <string>--apply</string>
  </array>
  <key>StartCalendarInterval</key><array>
    <dict><key>Hour</key><integer>7</integer><key>Minute</key><integer>7</integer></dict>
    <dict><key>Hour</key><integer>19</integer><key>Minute</key><integer>7</integer></dict>
  </array>
  <key>RunAtLoad</key><false/>
  <key>StandardOutPath</key><string>/tmp/memory-health.out.log</string>
  <key>StandardErrorPath</key><string>/tmp/memory-health.err.log</string>
</dict></plist>
```

3. `launchctl load ~/Library/LaunchAgents/com.you.memory-health.plist`.

**Gotchas.** Missing memory? Always `grep -r "<term>" ~/.claude/.../memory-repository/` first before assuming it was never written.

---

## 6. NanoClaw REPL + `/claw` skill

**What it is.** A zero-dependency persistent REPL built on top of `claude -p`, with model routing (Haiku for cheap turns, Sonnet for default, Opus for hard reasoning), branching, manual compaction, transcript export, and per-session metrics.

**Why it matters.** The standard interactive Claude session is one linear thread. NanoClaw lets you fork off a side conversation, route a turn to a cheaper model when the question is simple, compact at logical breakpoints instead of arbitrary auto-compaction, and export the whole thing for review later.

**Where it lives.** `~/.claude/skills/nanoclaw-repl/SKILL.md` (the spec) + `~/.claude/commands/claw.md` (the launcher).

**How to replicate.** Ask me for the bundle. Worth it if you find yourself wanting to A/B prompts or run quick offline reasoning side-channels without spinning up a full session.

**Gotchas.** Stateful — the REPL holds session state in memory, so closing the terminal nukes it unless you `/export` first.

---

## 7. Domain-shaped operational commands (the meta-pattern)

**What it is.** Not a single artifact — a *practice*. Every painful operation in your project that has a non-obvious rule (which DB pool to use, which proxy tier, when to rebuild a Docker image, how to wait on a long job) becomes a `/command` so the rule is encoded once and Claude re-applies it automatically.

**Why it matters.** Memory rules ("remember PgBouncer kills session state") get cited inconsistently. Slash commands enforce the rule at invocation time — the user types `/run-query "..."` and the command's body is the rule. The rule can't be forgotten because it's not memory, it's the command body.

**Where it lives.** `~/.claude/commands/` for global commands, or `<repo>/.claude/commands/` for project-specific ones.

**How to replicate.** Audit your own project for painful ops:

1. Each time you find yourself reminding Claude of the same constraint twice ("use the direct connection for DDL," "run the X step before deploying," "wait at least N minutes between retries"), that's a candidate.
2. Write a slash command at `<repo>/.claude/commands/<name>.md` with frontmatter (`description`, optional `argument-hint`, optional `allowed-tools`) and a body that walks the procedure.
3. Use `$ARGUMENTS` in the body for parameterization.

The pattern works because the friction of typing `/cmd` is lower than the friction of remembering the rule.

**Gotchas.** Don't wrap operations that are already trivial — the abstraction tax exceeds the rule-encoding benefit. Reserve commands for ops where the rule is non-obvious and the cost of getting it wrong is high.

---

## 8. Grafana MCP with separate per-tool tokens for Claude vs Codex

**What it is.** The official `mcp-grafana` stdio server wired into both Claude and Codex CLI, but with **two separate service-account tokens** sharing one underlying Grafana service account.

**Why it matters.** When two AIs both have Grafana write access, you want to know which one made which annotation, dashboard edit, or alert change. Separate tokens make the audit log unambiguous and let you revoke either tool independently without breaking the other.

**Where it lives.** Claude side: `~/.claude.json` under `mcpServers.grafana` (or per-project under `projects."<repo>".mcpServers.grafana`). Codex side: `~/.codex/config.toml` under `[mcp_servers.grafana]`.

**How to replicate.**

1. `brew install mcp-grafana`.
2. In Grafana Cloud, create one service account (e.g. `sa-ai-tools`) with the roles you want. Issue **two** tokens against it — one labeled `claude`, one labeled `codex`. Store them somewhere safe.
3. Claude config (`~/.claude.json`):

```json
{
  "mcpServers": {
    "grafana": {
      "type": "stdio",
      "command": "/opt/homebrew/bin/mcp-grafana",
      "args": ["-t", "stdio"],
      "env": {
        "GRAFANA_URL": "https://<your-tenant>.grafana.net",
        "GRAFANA_SERVICE_ACCOUNT_TOKEN": "<claude token>"
      }
    }
  }
}
```

4. Codex config (`~/.codex/config.toml`):

```toml
[mcp_servers.grafana]
command = "/opt/homebrew/bin/mcp-grafana"
args = ["-t", "stdio"]

[mcp_servers.grafana.env]
GRAFANA_URL = "https://<your-tenant>.grafana.net"
GRAFANA_SERVICE_ACCOUNT_TOKEN = "<codex token>"
```

**Gotchas.** Use `GRAFANA_SERVICE_ACCOUNT_TOKEN`, not `GRAFANA_API_KEY` — the latter is deprecated in `mcp-grafana 0.13+` and emits a warning every startup that pollutes your logs.

---

## Install order, recap

1. **Worktree safety** first — it costs almost nothing and blocks the most expensive class of mistake.
2. **Codex review** second — the planning gate alone changes how you approach non-trivial work.
3. **Hookify** third — once installed, you'll start using it for everything else.
4. **Continuous-learning** fourth — needs a few weeks of use before instincts mature.
5–8 are independent and can be added in any order.

If you want any of the bundled artifacts (Hookify plugin, continuous-learning skill, NanoClaw, the codex rule + agent), just ping me — they're easier to send than to recreate.
