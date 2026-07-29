# Novel patterns from my Claude Code setup

*Updated 2026-07-28. Previous version (May 2026) described 8 patterns; several have changed substantially and four are new.*

These are the things in my `~/.claude/` that I haven't seen in other people's setups. Each has what it does, why it matters, where it lives, and how to replicate. You're already a Claude Code user, so no primer on skills/agents/hooks/MCP.

> **The runnable version of all of this is [`claude-code-setup`](https://github.com/eric-basketbot/claude-code-setup)** — rules, agents, hooks, wrappers, and an installer. This doc is the *why*; that repo is the *what*. If you just want it working, start there and come back here for the reasoning.

Install order below is deliberate: early items are safety nets, later ones are quality multipliers.

---

## 1. Mandatory worktree isolation for parallel sessions

**What.** A `SessionStart` hook that detects multiple `claude` processes in one checkout, auto-creates a git worktree, and instructs the session to `cd` there before any git mutation. A `PreToolUse` hook then *blocks* `git add`/`commit`/`stash`/`reset --hard` in canonical while ≥2 sessions are alive.

**Why.** Parallel sessions share one `.git/index`. Session A stages files, session B commits, and B sweeps up A's unrelated work. I've lost work this way. Discipline doesn't fix it; enforcement does.

**Two things I got wrong the first time**, both worth stealing:

- 🔴 **The worktree base was `/tmp/`.** macOS wipes `/tmp/` on reboot. That wipe destroyed uncommitted work. It's now `~/.agent-worktrees/`. If you build this, put it somewhere reboot-survivable.
- 🔴 **Auto-worktrees branch from your *stale local* main** — the hook doesn't fetch. I spent real time debugging a bug that had been fixed upstream a week earlier. Run `git rev-list --count main..origin/main` before you trust anything.

**Also.** macOS TCC blocks launchd-spawned bash from reading scripts under `~/Downloads`/`~/Documents`, which silently kills the cleanup reapers. The SessionEnd hook still works, so only crash-recovery is dead — the failure you don't notice until you need it.

**Replicate.** [`project-overlay/multi-session-worktrees/`](https://github.com/eric-basketbot/claude-code-setup/tree/main/project-overlay/multi-session-worktrees) — one installer, per project.

---

## 2. Five-vendor adversarial review at three hard gates

**What.** Every non-trivial change is reviewed by Claude + Codex (OpenAI) + Kimi (Moonshot) + GLM (Zhipu) + CodeRabbit, at planning, post-implementation, and pre-commit. Findings are surfaced verbatim, grouped by reviewer, and **work stops** until I decide.

**Changed since last version:** this was 3 vendors. Gemini was on the panel, then removed permanently in July after two rounds of fabricated findings — *not* for cost, which is why "it's free on Antigravity now" didn't bring it back.

**Why.** A model reviewing its own work shares its own assumptions. Two models with overlapping training data still share most of them. The signal comes from stacking harness diversity (agentic file reads vs. AST+lint vs. isolated-worktree pass) on vendor diversity (four different training corpora). Measured cross-model agreement in practice: ~30%. One reviewer was not enough.

**The parts people skip and shouldn't:**

- **A "non-trivial" definition** so the gate doesn't fire on typos. Without it you'll disable the whole thing within a week.
- **A hallucination counter.** Grep-verify every cited symbol before acting on a finding. Two verified fabrications = that reviewer is benched for the session. This is the mechanism that actually removed Gemini — not vibes.
- **The human as tiebreaker.** Claude never autonomously overrules a reviewer, including on findings that look obviously wrong.

**Replicate.** [`docs/review-panel.md`](https://github.com/eric-basketbot/claude-code-setup/blob/main/docs/review-panel.md). Start with two vendors; the 1→2 jump is most of the value.

---

## 3. Planning by editorial harvest, not consensus *(new)*

**What.** Four models write *independent* plans from my verbatim prompt. Claude then steelmans each one — explicitly naming what each got right that the others missed — and grafts the best pieces into a single coherent plan.

**Why this replaced voting.** Voting optimizes for the median plan. The best idea in a planning round is frequently in the plan the other three disagree with: a cheaper migration path, an ordering constraint nobody else caught. A vote deletes exactly that.

The second-order effect is what makes it worth the change: under harvesting, disagreement is *raw material* rather than a stalemate, so more voices is strictly better. I removed all cost/task gating on who gets invited.

**The trap.** Editor bias. Without a forced steelman step, the host quietly prefers its own plan and takes one token idea from each of the others. The steelman isn't ceremony; it's the whole mechanism.

**Replicate.** [`docs/planning-by-harvest.md`](https://github.com/eric-basketbot/claude-code-setup/blob/main/docs/planning-by-harvest.md).

---

## 4. A shared contract that overrides both hosts' docs *(new)*

**What.** One file — `rules/multi-ai-harness.md` — loaded by both Claude and Codex, holding all panel *facts*: rosters, model IDs, waterfalls, permission matrix, quorum tables. It explicitly **overrides host-specific docs on conflict**.

**Why.** I had panel facts duplicated across five documents. They rotted at five different rates, and I couldn't tell which was current. Centralizing facts means the procedure docs can go stale without becoming *dangerous* — the contract still wins.

Split: **facts** in the contract, **procedure** in host docs. A rule like "dispatch the codex-reviewer agent" is meaningless to Codex and shouldn't be shared with it.

---

## 5. Implementation fallback when the host model degrades *(new)*

**What.** When my session drops to a fallback model after a usage limit, it **keeps** orchestration, git, and review dispatch, and **delegates implementation** down a ladder: Codex → Kimi managed → Kimi paid API → weaker Codex → do-it-myself-and-report.

**Why.** The harness silently swaps in a weaker model and the conversation reads exactly the same. You now have a less capable model writing production code at the moment you're least likely to notice. Orchestration degrades gracefully under a weaker model; implementation doesn't. So split them.

**The invariant that matters most:** *every rung change requires an untouched workspace.* If an engine died halfway and left edits, the ladder **stops** rather than retrying. Re-running the original task over a partial diff is how you get two half-implementations layered on each other with no way to separate them afterwards.

**And:** whichever engine wrote the diff reviews it **advisory-only** — excluded from convergence counting. Quorum recomputes from the remaining panel.

**Replicate.** [`docs/implementation-fallback.md`](https://github.com/eric-basketbot/claude-code-setup/blob/main/docs/implementation-fallback.md).

---

## 6. Config audit + one-way Codex sync *(new)*

**What.** 22 checks across both assistants' rules, skills, hooks, plugins, credentials, and memory. Plus a generator that produces Codex's `AGENTS.md` from Claude-owned sources, with a content digest so hand-edits are detectable.

**Why.** Two assistants against one repo drift apart invisibly. You write a rule for Claude, paste it into Codex's config, edit the Claude copy six weeks later, and now two assistants follow two versions of one rule with nothing to tell you.

**🔴 The lesson that generalizes beyond this tool:** `0 findings; 0 failed checks` is *also* the exact output of an audit that silently didn't run. That fail-open signature bit me. Now I prove liveness with a planted canary before believing any green result.

Any check whose "all clear" is indistinguishable from "I didn't check" needs a liveness proof, not a glance.

---

## 7. Keychain credential broker for MCP *(new)*

**What.** A small wrapper that fetches a secret from the macOS Keychain and injects it into a child process's environment, so `.mcp.json` contains a *service name* instead of a token.

**Why.** The audit's `security.config_files` check flagged a plaintext `export ZAI_API_KEY=` in my `~/.zshrc`. It had been sitting there for weeks doing nothing wrong — until the day I'd share my screen.

**Two guardrails**, because a generic "fetch any key, run any command" tool is itself an exfiltration primitive: the credential mapping is allowlisted, and the command is **pinned per credential** — the Grafana token can only ever launch `mcp-grafana` with exactly those args.

**⚠️ The `security` gotcha that cost me an hour:** `-w` must be the **final argument with nothing after it**, so it prompts. A flag placed after `-w` is silently stored *as the password*. My `-w -U` ordering stored the literal string `-U`. Exit 0, no prompt, no error.

**Per-tool tokens:** two tokens against one service account, one per assistant. The audit log stays unambiguous and you can revoke either independently.

---

## 8. Memory as a three-tier router

**What.** `MEMORY.md` is the only auto-loaded file. It contains *only* red-flag rules (≤1 line each) and one routing line per topic folder. Detail lives in `<topic>/index.md` → `<topic>/<note>.md`.

**Changed since last version:** this was a flat index, one line per note. That stopped scaling around a few hundred notes — the index itself became the thing too big to load. I'm now at **763 notes behind a ~200-line router**, and adding the 764th costs nothing at session start.

**The one rule that keeps it alive: never append detail to `MEMORY.md`.** Every memory system dies the same way — someone decides their one fact is important enough for the top-level file, then everyone does.

**Plus a lifecycle:** a launchd job quarantines stale notes into `memory-repository/` (recoverable for 180 days) rather than deleting them, rotates session logs, and snapshots conversations so recall survives context compaction.

**Gotcha.** Memory "missing"? `grep memory-repository/` **first**. It was quarantined as designed, not lost.

---

## 9. Hookify — turning preferences into actual hooks

**What.** A plugin that translates "from now on when X, do Y" into real `PreToolUse`/`PostToolUse`/`UserPromptSubmit`/`Stop` hooks.

**Why.** It's the multiplier. Memory-based preferences are recalled inconsistently; hooks are deterministic. Once installed, every "remember to…" becomes enforcement instead of a note.

**Gotcha.** Hook timeouts are short by default (10s here). Network I/O in a hook needs a raised timeout or it fails silently.

**Replicate.** It's an Anthropic-authored plugin in the official marketplace — just install it:

```
/plugin install hookify@claude-plugins-official
```

Source: [anthropics/claude-plugins-public](https://github.com/anthropics/claude-plugins-public/tree/main/plugins/hookify). Then `/hookify <describe the behavior>` writes the rule file and wires the hook. Rules are markdown with YAML frontmatter, so they diff and review like anything else.

*(An earlier version of this doc said "ask me for the bundle — not on a public registry I know of." That was wrong: it's on the official one, by Anthropic.)*

---

## 10. Domain-shaped operational commands (the meta-pattern)

**What.** Not an artifact — a practice. Every painful operation with a non-obvious rule (which DB pool for DDL, which proxy tier, how to wait on a long job) becomes a `/command` so the rule is encoded once.

**Why.** Memory rules get cited inconsistently. A slash command enforces the rule at invocation time, because the command body *is* the rule. It can't be forgotten — it isn't being recalled.

**How to find yours.** Each time you remind Claude of the same constraint twice, that's a candidate. Write `<repo>/.claude/commands/<name>.md` with frontmatter and a procedure body; use `$ARGUMENTS` to parameterize.

**Gotcha.** Don't wrap operations that are already trivial — the abstraction tax exceeds the benefit. Reserve it for where the rule is non-obvious *and* getting it wrong is expensive.

---

## What changed since the May 2026 version

| | Then | Now |
|---|---|---|
| Review panel | 3 vendors (Claude/Codex/CodeRabbit) | 5 (+ Kimi, GLM); Gemini permanently out |
| Planning | Two-model consensus, vote on divergence | Four independent plans, editorial harvest |
| Config | Per-host, hand-synced | Shared contract + generated Codex files + 22-check audit |
| Secrets | `export` in `~/.zshrc` | macOS Keychain + allowlisted broker |
| Memory | Flat index | Three-tier router (763 notes) |
| Model degradation | Unhandled | Implementation-fallback ladder |
| Worktree base | `/tmp/` | `~/.agent-worktrees/` (after a reboot ate my work) |

**Dropped from the list:** NanoClaw REPL and the continuous-learning instinct system — both still installed, but I no longer use them enough to recommend. The Grafana per-tool-token pattern was generalized into the Keychain broker (#7).

---

## Install order

1. **Worktree isolation** — costs nothing, blocks the most expensive mistake.
2. **Review panel**, starting with two vendors.
3. **Hookify** — after this you'll use it for everything else.
4. **Memory router** — pays off in week three, not day one.
5. **5–7** (fallback ladder, config audit, Keychain broker) once you're running two assistants.
6. **Domain commands** — continuously, as friction appears.

Everything here is publicly installable. Patterns 1–8 and 10 live in [`claude-code-setup`](https://github.com/eric-basketbot/claude-code-setup) with an installer; Hookify (#9) comes from Anthropic's official marketplace.

Questions or corrections: open an issue on either repo.
