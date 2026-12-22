---
name: sol-loop
description: Use when the user says "sol loop".
---

# sol-loop

Have a second model review your code in a loop before (or after) opening a PR.

Make the smallest possible changes to satisfy the reviewer. Push back on scope
creep. If the PR size starts to grow meaningfully from review changes, stop
immediately.

## Reviewer

Use OpenAI's latest GPT Sol model (via `delegate_task` with `role: "review"` in
T3 Code, or a native Sol subagent outside T3), unless the user or their
instructions name another model, effort, or fallback. Use high effort at most
unless they ask for more. One reviewer at a time; it must not start subagents.
If the reviewer is unavailable (provider down, usage limit reached) and no
fallback is named, report the blocker; never substitute another model. Do not
edit scoped files while a review runs. Wait for the completion notice; never
poll. A timeout, error, or empty reply is not approval: cancel the reviewer,
confirm it stopped, and restart the round once (with the ledger, if any). If
it fails again, treat the reviewer as unavailable.

## Budget

- Up to 3 rounds (up to 5 for security, auth, permissions, data loss, or
  concurrency, or if the user asks).
- Stop early if a round returns `APPROVE` with only nits, or if your edits
  since the last `APPROVE` are only docs, comments, formatting, or deleting
  redundant tests added in this change.

## 1. Scope

Check `git status --short` and keep unrelated changes out of scope (stop and
ask if they overlap). Find the base commit (`git merge-base HEAD
origin/<base-branch>` after `git fetch origin`, or `HEAD` for uncommitted work
only). Run the relevant checks before sending for review.

## 2. Review brief

Send this brief in round 1:

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Repo: <abs path>
Base: <sha> (diff with `git diff <base> [-- <paths>]`, plus untracked files in `git status --short`)
Intent: <1-2 sentences>
Out of scope: <scope>
Checks: <results; note missing or pre-failing>

Read surrounding code. Find real bugs, broken callers, or mismatches with intent.
Skip style unless it hides a bug. Favor the smallest change.
Flag unneeded code, guards, or low-value tests added in this diff (say whether to delete, trim, or fold). Never ask to delete pre-existing tests unless the behavior they cover is removed.
Do not ask for tests on rare edge cases, UI polish, or nits. Only ask for a test if you name the realistic regression and why existing checks miss it.

Severity: blocker (intent is broken), should (real bug callers will hit), nit (everything else).
Return APPROVE when only nits remain.
Reply format:
VERDICT: APPROVE or CHANGES
S1 [blocker|should|nit] <file>:<line> <issue>. Fix: <suggestion>
```

## 3. Handle findings

Verify each finding and its severity yourself. Rare edge cases, other paths,
or bare "add a test" asks are nits no matter how they are labeled.

- **Agree:** Make the smallest fix (prefer deleting or narrowing code over
  adding helpers, caches, or options) and prove it works. Keep a permanent test
  only if it clears the repo's testing bar.
- **Disagree:** Reply with concrete evidence (`file:line`, test, or output).
  Do not agree just to end the loop.
- **Nit or out of scope:** Decline in one line and note it as a follow-up.

Re-run checks and `git diff --shortstat <base>`. If the PR grew meaningfully
from review changes, stop immediately and check with the user before doing more.

## 4. Follow-up rounds

Run another round only if a blocker or `should` is still open, behavior code
changed after the last review, or there is no `APPROVE` on the current
behavior diff.

Send a fresh review task with the original brief, a short ledger (each ID with
its severity, a one-line summary, `fixed`, `disagree`, or `declined`, and the
evidence), and the diff since the last round. Do not fork or continue the
reviewer with its full history; the brief and ledger are its context. Ask the
reviewer to check only open findings and changed code, and mark each old ID as
`resolved` or `still open: <reason>`.

## 5. Finish

- **Approved:** The reviewer returned `VERDICT: APPROVE` on the current
  behavior diff, no blocker or `should` is open, and you have no concern of
  your own.
- **Stuck or out of rounds:** An item stays disputed after two replies, or the
  rounds run out. Summarize both sides in 2-3 lines each and let the user
  decide. Hitting the round limit is not approval.

Do not push during the loop. Push after approval only if asked. When pushing to
a PR, add above the model blurb:

`Reviewed with sol-loop: <N> rounds with <model display name>. Verdict: approved.`

Summarize: rounds, model and effort used (effort only if exposed), diff size
before/after, what changed, declined findings, token usage if the harness
exposes it (else say so), and whether you pushed.
