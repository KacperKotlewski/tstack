---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before auditing, address outstanding PR comments, fix known issues, and run
checks (skip fixes to code being replaced).

Run three read-only delegates in parallel (one flagship model from each of
three different providers at high reasoning effort, such as Claude Opus, GPT
Sol, and Gemini Pro). If the user's instructions name council members or their
effort, use exactly those. If a member is unavailable (provider down, usage
limit reached), report it and run with the rest; never substitute another
model. If no member is available, stop and report the blocker. Follow the
user's rules on which providers may see repository content.

Give each delegate the request and the relevant context (for code reviews, the
exact base and diff). Tell delegates not to edit files or start subagents. Wait
for their completion notices; never poll them in a loop.

For code reviews or `council N`, ask each delegate for a score out of 10. Tell
them to flag low-value tests added in this change (never pre-existing tests
unless the behavior they cover is removed) and not deduct points for missing
permanent tests on narrow fixes or UI polish when proof is provided.

## Running rounds

- A round is one full review pass by every delegate. A review after fixes
  starts a new round. A delegate that errors, times out, or replies empty is
  cancelled (confirm it stopped), reported, marked `no score`, and dropped
  from that round; it never counts as approval. If a round produces no usable
  review, stop and report.
- Verify each delegate's findings against the code as results arrive, but do
  not edit files until all delegates finish the round.
- Fix real bugs and run fresh rounds until every delegate that replied hits
  `N/10` (or is satisfied).
- Stop after 3 rounds unless the user extends the limit. Reaching the limit is
  not approval: report the open disagreements and let the user decide.
- Fight scope creep: never add tests or helpers just to chase nits or higher
  scores. If the PR size starts to grow meaningfully from review changes, stop
  immediately and check with the user.

## Reporting

Report all results in the thread: useful findings, disagreements, what you
fixed or declined and why, and token usage per delegate per round when the
harness exposes it. If a PR is open, edit the PR description (do not post a
comment) to place this table before the final attribution line:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT Sol | 8/10 | 10/10 |
| Gemini Pro | 7/10 | 9/10 |
```

Write `no score` if a delegate omits one; never invent a score.
