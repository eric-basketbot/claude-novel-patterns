# Working with coding assistants

Version 2.1

I start with a change I can check myself.  For a keyboard fix, I put the mouse down and try it.  When I ask for another review, I want to know which change the reviewer saw and what they tried.

The first nine practices work with one assistant.  The next nine are useful when you have more than one checkout, reviewer or job running.  Each of the [two examples](#two-fictional-examples) is fictional.

The [companion setup](https://github.com/eric-basketbot/claude-code-setup) includes a local installer for Claude Code and an optional patch reviewer for Claude Code and Codex.  You can use the practices below with other tools.  From the setup checkout in macOS Terminal or a Linux shell, preview one profile before installing it.

```sh
./install.sh --starter --dry-run
./install.sh --advanced --dry-run
```

## What changed in 2.1

[Try three short exercises](practice.md) before you use the guide on a real project.  You’ll choose between conflicting notes, turn a bug into a reusable check and spot a review that could describe two different patches.  Each exercise includes an answer you can reveal after making your decision.

| If you are trying to… | Start with |
|---|---|
| Bring a new session up to speed | Practices 3, 14 and 15, then [find the right note](practice.md#1-did-the-right-note-turn-up) |
| Stop a mistake from recurring | Practices 7, 16 and 17, then [decide what to reuse](practice.md#2-should-this-become-a-reusable-rule) |
| Check an outside review | Practices 11, 12 and 13, then [inspect the evidence](practice.md#3-did-the-review-cover-the-change) |

The [optional tools list](https://github.com/eric-basketbot/claude-code-setup/blob/v2.1.0/upstream-skills.md) covers search, testing and review.  The exercises work without any of them.

## Starter patterns

### 1.  Describe what done looks like

A request like “fix the menu” leaves room for several different fixes.  Write down what the user should be able to do and how to try it.  Before work starts, check that each requested outcome has an observable result.

### 2.  Set the scope before work starts

A small fix can pick up unrelated changes.  Name the files or feature the assistant can change and give it only the access the task needs.  Before review, run `git status --short` and `git diff HEAD`.  Look at any untracked files and read the diff for anything outside that scope.

### 3.  Keep project memory with the project

A fresh session may miss decisions made in earlier chats.  Keep a short project note with the current decisions, the usual checks, and links to detail.  Open a fresh session and ask it to find the relevant decision and its source.

### 4.  Write shared rules once

When each assistant has its own copy of a project rule, the copies can drift.  Put shared rules in one project file and point each assistant to it through its own configuration.  Keep tool-specific steps in that tool's instructions.  Open a fresh session in each tool and ask it to point to the same rule.

### 5.  Give each role a clear job

A single request to plan, edit, and review can leave the review rushed.  Assign each job a clear result.  Choose tools based on the access, judgment, and cost the job calls for.  Use a local test for a predictable check.  Choose a more capable reviewer when a mistake would be expensive to undo.  Check what a second call would cost before making it.

### 6.  Decide what happens at a usage limit

An assistant may hit its quota partway through an edit.  Record what finished and inspect the current changes before handing the task off.  Keep paid fallbacks off unless you approve a specific run.  Before resuming, confirm the next session knows which changes already exist.

### 7.  Verify the change you asked for

A passing test can cover a different behavior or an earlier version.  Identify the branch or commit under review, run the relevant check there, and try the changed behavior through its usual entry point.  Record what you ran and what happened.  Treat a skipped check as pending.

### 8.  Keep credentials out of prompts and files you share

A token pasted into a prompt or config can wind up in logs or a commit.  Use a credential store or the tool's documented secret input and grant access only to what the task needs.  Check the files and diff before sharing, then confirm the tool works without displaying the secret.

### 9.  Approve publication separately

A tested change can still need a decision about where and when it goes live.  Review the exact change or draft and confirm the destination before authorizing a push or publication.  If you approve it, check the result at the destination.

## Advanced patterns

### 10.  Give parallel sessions separate worktrees

Two sessions in one Git checkout can pick up each other's edits or stage the wrong files.  Start each change in its own worktree and branch from the intended base.  Before editing or staging, run `git status --short --branch` and confirm the worktree path, branch, and changed files.

### 11.  Compare plans before a costly change

The first plan can miss a dependency or a simpler path.  Ask for independent approaches from the same task description, then compare their trade-offs.  Before editing, check that the chosen plan accounts for the dependencies and covers every acceptance check.

### 12.  Ask for a fresh review

The author can carry the same assumptions into a review.  Give another person or a fresh assistant session the task and the exact diff.  Keep earlier answers out of the request.  Ask what could break and how to check it.  Verify each finding against the change and record which reviews actually finished.

### 13.  Make sure your checks actually ran

A green result can come from a job that found nothing to check.  A service may even mark a request successful when it has reached a usage limit.  Look for the files processed or tests run.  For a new audit, try a known failure in a disposable copy and confirm the audit flags it.  Remove the trial change and rerun the audit.

### 14.  Review and prune project memory

Outdated notes can send a new session down the wrong path.  Keep a short index of current notes, link to supporting material, and archive decisions that no longer apply.  Spot-check a few entries against the project and follow their links.

### 15.  Leave a handoff someone can resume

A new session can waste time reconstructing half-finished work.  Write down the goal, current changes, the latest check result, and the next step.  Ask the incoming session to confirm the branch and working state before it edits anything.

> The menu closes on Escape.  Focus still lands on the hidden link.  Start with the keyboard test.  Leave the rest of the page alone.

### 16.  Write down repeatable jobs

If you keep explaining how to do the same review or check, put the steps in a short procedure or a reusable command.  State what it needs and what output to expect.  Try it on a routine case and on a case where a required input is missing.

### 17.  Test automatic checks before relying on them

A reminder is easy to miss, and a hook can misfire.  Use an automatic check for a narrow rule the tool can reliably detect.  In a disposable checkout, try one case it should allow and one it should stop.  Check what happens if the check itself fails.

### 18.  Give background jobs a stopping point

An unattended job can repeat a failed action or keep running after it has what it needs.  Set an allowed scope, a retry limit, and a clear stopping condition.  Try a successful run and a forced failure.  For example, allow a background job to build a preview and run tests.  Stop on a failed check.  Give the job no credentials to publish the preview to production.

## Two fictional examples

### Keyboard navigation on a static library website

Try handing this request to a fresh session.

> Open the Hours menu with Enter.  Move to a link in the menu and press Escape.  Close the menu and put focus back on Hours.  Add a test that checks which control has focus.

Suppose the first test only checks that the menu disappeared.  That test passes even if the next Tab starts at the top of the page.  Try the steps without a mouse.  Ask the reviewer where the next Tab lands and which assertion would catch a regression.

### A color theme switcher in a drawing app

Ask for a theme choice that persists after reload.  Use a separate worktree for the change.  Run the theme test and the drawing regression suite as concurrent jobs against the same commit, with separate test data and output folders.  Check each job's result.  In the app, switch themes, reload, and open a drawing to confirm the theme persists and the drawing's colors are intact.

If both jobs use the same browser profile, one can reset the other’s theme.  Give each its own profile.  When they need the same device, let one finish before the other starts.

For the individual checks, see the [worked examples](https://github.com/eric-basketbot/claude-code-setup/blob/main/docs/examples.md) in the companion pack.
