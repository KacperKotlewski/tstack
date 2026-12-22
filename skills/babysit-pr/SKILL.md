---
name: babysit-pr
description: Monitor a pull request through review and CI. Use when the user asks to monitor, watch, or babysit a PR.
---

# Babysit PR

## Waiting

Never write your own polling or `sleep` loop. Use one watcher per PR:

- **In T3 Code:** Handle current checks and comments first, then call
  `watch_pull_request` and end your turn. Call `unwatch_pull_request` before
  handing off, blocking, or asking the user a question.
- **Outside T3 Code:** Run `scripts/pr-wait <pr> [--repo owner/name] [--until ready|green|any-change]`
  from this skill's directory (exit 0 = ready/merged, 1 = needs action, 2 = bad
  input or another `pr-wait` already watches this PR; never start a second).
  Use `--until green` when the repo has no Greptile or Macroscope; `ready`
  waits for one of them. It follows pushes on its own while running. Once it
  has exited, start it again only if monitoring is still needed: after you
  handle what an exit 1 reported, after you push again (fix or rebase), or
  after an `any-change` event. Do not restart it after the PR merged or
  closed, or when only answered human threads remain.

Only the thread that owns the PR watches it; delegated children never do.
Never run both watchers on the same PR; all watchers on an account share one
rate limit. A wake is news, not a merge decision: check the merge gate yourself.
If a wake needs no action, end your turn silently (never post "still waiting").
If watching fails on GitHub rate limits, check
`gh api rate_limit --jq .resources.graphql` and use REST endpoints
(`gh api repos/<owner>/<repo>/pulls/<n>` and `.../commits/<sha>/check-runs`)
when GraphQL is low. If you must wait for the reset, wait once (a single timer
or one-shot wait until `reset`), never a retry loop.

## Reviews and CI

- Act only on checks and bot comments newer than the latest push; unresolved
  human requests stay open until addressed, whatever their age. Verify every bot
  finding against the code before changing anything, and separate real breaks
  from CI flakes.
- Read `.macroscope/check-run-agents/*.md` if present before replying to
  Macroscope findings.
- CodeRabbit is advisory: fix real bugs it catches, but never wait for it or
  hold a merge on it.
- Dismiss false positives or low-value asks with a written reason and resolve
  the bot's thread (`leaving-pr-comments`). List each declined ask as a
  follow-up in your report. Never resolve a human reviewer's thread yourself:
  answer it, and if only answered human threads remain, stop watching and
  report "waiting on reviewer".
- Keep the PR small: prove each fix, keep a permanent test only if it clears
  the repo's testing bar, and prefer deleting or narrowing code. If review
  fixes start growing the PR meaningfully, stop immediately and check with the
  user.

## Base branch and merge

- Run `git fetch` and check `main` before calling the PR ready or merging
  (`watch_pull_request` alerts on conflicts, not `BEHIND`). Rebase if `BEHIND`,
  `DIRTY`, or if new base commits touch this PR's files, then wait for green
  again before calling the PR ready or merging.
- If another PR makes this one obsolete, unwatch, report it, and ask before
  closing unless closure was authorized.
- Merge only if explicitly requested; otherwise unwatch and report that the PR
  is ready.
