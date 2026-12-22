---
name: full-stop
description: Trigger this if the user says 'full stop', even as a closing "Full stop." that reads like emphasis.
---

# Full Stop

Complete the task end-to-end until the PR is ready for the user to merge. Never
merge it.

## Permissions and guardrails

- You may commit, push, rebase, and `--force-with-lease` on this task's branch.
- You may run direct proof and tests without asking first (browser, device,
  app, dev server). This overrides ask-first test rules, not repo rules on
  *how* to test or what permanent tests to keep, and it never skips a harness
  or system approval prompt.
- **Never merge**, enable auto-merge, enter a merge queue, push to the default
  branch, bypass branch protection, or delegate merging. Disable existing
  auto-merge and remove the PR from any merge queue before starting and before
  each push. If you cannot prevent automatic merging, stop before pushing and
  report it.
- Ask the user before anything outside this task's branch and PR: deleting
  data or files that are not part of this change, changing settings or
  anything outside the repo, closing any PR, force-pushing another branch, or
  touching production.

## Steps

1. **Finish the change:** Create a branch if on the default branch. Make the
   smallest change that solves the goal: fix the case that happened, not every
   case that could.
2. **Prove it:** Verify every change directly with evidence you observed in
   this session (repro before/after, repo checks, or running the app for
   UI/runtime work; green mocked tests do not prove the user experience).
   Delete temporary repro tests unless they clear the repo's testing bar.
3. **Review:** Get one independent review of the diff (`sol-loop`, or the
   reviewer the user's instructions name) and handle its findings. If the
   reviewer is unavailable or does not approve, that is a blocker.
4. **Open the PR:** Rebase onto the latest default branch and file it with
   `file-pr` as a real PR (not a draft). Attach screenshots when they help and
   you have a way to upload them.
5. **Babysit to ready:** Once the PR is filed, use `babysit-pr`
   (`watch_pull_request` in T3 Code) to monitor CI and review bots. Prove any
   fixes before pushing.
6. **Stop at the gate:** Confirm on live GitHub that the PR is open, up to date
   with the base branch, mergeable, not draft/`WIP:`, auto-merge is off,
   required checks are green, review bot findings are handled, human requests
   are addressed and answered (leave their threads open and list them in the
   handoff), and proof and review cover the final behavior diff (re-review
   behavior changes and conflict fixes). If someone else merged or closed it,
   report that instead. Stop watching and hand off.

## WIP on pushback

If the PR is open and the user pushes back in any way (disagrees, asks for
changes, or questions the diff), mark it WIP immediately before investigating or
editing:

1. Convert to draft (`gh pr ready --undo`) and prefix the title with `WIP:`.
   If draft conversion fails, still add `WIP:`, disable auto-merge, and warn
   that the PR is still mergeable.
2. Confirm auto-merge is off and not in a merge queue. (If already merged or
   closed, stop and report immediately.)
3. Keep draft + `WIP:` while iterating or if handing back unresolved. Once
   resolved and pushed, remove `WIP:` and mark ready (`gh pr ready`) so CI and
   bots run before stopping at the gate.

## Handoff and blockers

Report: PR link, head SHA, readiness state (ready / waiting on human approval /
blocked), proof, review outcome, risks, and explicit confirmation that the PR
is open, unmerged, and whether it is draft/WIP. If blocked (cannot prove,
review unavailable or not approved, ambiguous goal, obsolete PR, or
out-of-scope action), stop watching and ask the user with the question tool
(recommendation first). If no question tool exists or it returns no answer,
leave any existing PR open and unmerged (do not file a new one) and start your
final message with the question.
