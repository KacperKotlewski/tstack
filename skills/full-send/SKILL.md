---
name: full-send
description: Trigger this if the user says 'full send'.
---

# Full Send

Complete the task end-to-end unattended, from current state to a merged PR.
Only assume this autonomy when the user explicitly says "full send".

## Permissions granted

- Merge the PR once the merge gate passes.
- Force-push this task's branch with `--force-with-lease` after a rebase.
- Run whatever direct proof or tests the change needs without asking first
  (including browser, simulator/device, app, or dev-server checks). This
  overrides ask-first test rules, not repo rules on *how* to test or what
  permanent CI tests to keep, and it never skips a harness or system approval
  prompt.

## Steps

1. **Finish the change:** Create a branch if on the default branch. Make the
   smallest change that solves the goal: fix the case that happened, not every
   case that could.
2. **Prove it:** Verify every change directly with evidence you observed in
   this session (repro before/after, repo checks, or running the app for
   UI/runtime work; green mocked tests do not prove the user experience).
   Delete temporary repro tests unless they clear the repo's testing bar.
3. **Review:** Get one independent review of the diff (`sol-loop`, or the
   reviewer the user's instructions name) and handle its findings.
4. **Open the PR:** Rebase onto the latest default branch and file it with
   `file-pr` as a real PR (not a draft). Attach screenshots when they help and
   you have a way to upload them.
5. **Babysit to green:** Once the PR is filed, use `babysit-pr`
   (`watch_pull_request` in T3 Code) to stay active through CI and review bots.
   Prove any fixes before pushing.
6. **Merge:** When the merge gate passes, merge via the repo's normal method
   and through branch protection as configured (never `--admin` or another
   bypass). If a merge queue or auto-merge is used, wait until GitHub
   shows the PR as merged.
7. **Report:** Share the PR link, merge commit, proof, decisions made, and
   valid asks you declined as follow-ups.

## Merge gate

All true on the latest commit:

- Proof covers every change in the diff.
- The independent review approved, and it covers the final behavior diff
  (re-review behavior changes made while babysitting or resolving conflicts).
- Required checks are green and gating review bots finished (advisory bots per
  `babysit-pr`); each finding is fixed or dismissed with a written reason.
  Ignore bot "needs human review" stamps if confident.
- Every human request is addressed and answered, no human review still
  requests changes, and no human thread is left open (if only answered ones
  remain, that is a blocker: the reviewer decides).
- Branch is up to date with the default branch and mergeable (`BEHIND` or
  `DIRTY` means rebase and re-verify).

## Asking the user

If blocked (cannot prove the change, review unavailable or not approved, merge
gate cannot pass, ambiguous goal, or obsolete PR), or the next step is outside
this task's branch and PR (deleting data or files that are not part of this
change, changing settings or anything outside the repo, closing any PR,
force-pushing another branch, touching production), stop watching the PR and
use the harness question tool with the PR link, blocker, and options
(recommendation first). If no question tool exists or it returns no answer,
leave any existing PR open and unmerged (do not file a new one) and start your
final message with the question.
Decide everything else yourself and list those calls in the final report.
