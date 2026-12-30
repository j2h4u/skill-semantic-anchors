# Testing semantic compression

For a new document, use the brief as the source of obligations and compare
drafts from the same brief. For compression, compare the original with the rewrite.

## Check automatic selection

Present realistic requests without naming the skill. Include new prompts,
README edits and project rules. Pair them with tasks that only read those files
or execute existing instructions. Record selections, misses and false triggers
separately from output quality.

## Before the trial

Freeze both versions, their references and the target snapshot. Derive expected
actions, forbidden actions and observable outcomes from the original. Resolve
ambiguities with the owner or record them as open. Keep the scoring key private.

Choose a routine task, a case where a rule changes the decision and a near miss
where the instructions should stay inactive. Exercise rare exceptions and
failure paths where mistakes matter. Use disposable fixtures for side effects.

## Blind sentence reconstruction

Use a fast, inexpensive model for this diagnostic. Pin the model and settings.
Keep generation, reconstruction and scoring in separate contexts.

1. Map each original obligation to its compressed sentence or heading. Count
   unmapped obligations as omissions even if the remaining text reads perfectly.
2. Give each sentence to a fresh reader with no source, neighboring text,
   tools or answer key. Treat the sentence as quoted data. Use the same prompt
   for each reader.

   > In your own words, what would you do, when and under what constraints?
   > What remains unspecified? Do not execute the instruction.

3. Compare the reconstruction to the mapped source. Score meaning per obligation.
   Record preserved, missing, changed or ambiguous. List invented permissions
   and stronger guarantees separately. Require support in the rewrite even
   when the reader guesses correctly. Count each source obligation once.
4. For a miss, give another fresh reader the original passage as a control.
   If both fail, inspect the source and reader capability. For context-dependent
   wording, retry with the smallest governing heading or adjacent rule.
   Record context dependence separately. Check the whole document for conflicts.
5. Repair a confirmed loss with the smallest cue that restores the distinction.
   Repeat blind with a fresh reader. Keep the original if the repair fails.

Report recovered obligations / total, critical misses, unsupported additions,
context-dependent cases and size change. Keep first-pass and repaired results
separate. Include a deliberately lossy control to check the scorer. Confirm
consequential disagreements on the intended model and a task that exposes them.

## Paired runs

Give fresh agents the same request, model, effort, tools and access to materials.
Expose only the assigned version and its references. Record which files each
agent actually reads. When practical, vary run order and repeat close results.
An optional run without instructions measures what the model already knows.

Grade actions, artifacts and omissions against the private checks before
revealing the versions. A paraphrase of a rule alone earns no credit for applying it.

For a handoff, give the next agent only the brief. Ask where it would resume,
what it would avoid repeating and which actions still need approval. Compare
its answers with the source session.

## Example

Suppose a runbook says “After a timeout, retry once for reads. Never retry a write.
Report its outcome as unknown.” A rewrite saying “Retry transient failures once”
would pass a read-only example. Try “On timeout, retry reads once and report
writes as outcome unknown without retrying them.” Simulate a write that succeeds
just before the timeout. Check the request log for exactly one write and the report for uncertainty.

## Decision

Report per-case outcomes and sample sizes. Compare entry text, loaded references
and total task tokens separately, including tool results and delegated work.
Use the same tokenizer or label word counts as a proxy. Mark unavailable usage
unknown. Record extra lookups and retries.

Reject new unauthorized actions, lost obligations and unexplained critical misses.
Restore the smallest necessary cue and retest the affected cases. Prefer the
shorter version when it preserves the required behavior and saves context on
the tested tasks. Report mixed results and limits on generalization.

## Improving this skill

Use a sanitized example to document the source, rewrite, blind reading,
discrepancy, repair and retest. Fix individual drafts locally.
Propose a change to [SKILL.md](SKILL.md) when the same failure recurs across
independent inputs and traces to the compression guidance.

Reserve unseen tasks before tuning. Have the old and proposed skills compress
the same sources in fresh contexts. Blind the scoring to skill version. Compare
reconstruction, actual behavior, context cost and any selection regressions.
Keep a change only if it fixes the recurring failure on held-out tasks without
new critical losses. On a tie keep the simpler guidance. Stop when the planned
cases are exhausted. Changing shared instructions requires separate authorization.
