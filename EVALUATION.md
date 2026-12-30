# Comparing original and compressed instructions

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
would pass a read-only example. Simulate a write that succeeds just before the
timeout. Check the request log for exactly one write and the report for uncertainty.

## Decision

Report per-case outcomes and sample sizes. Compare entry text, loaded references
and total task tokens separately, including tool results and delegated work.
Use the same tokenizer or label word counts as a proxy. Mark unavailable usage
unknown. Record extra lookups and retries.

Reject new unauthorized actions, lost obligations and unexplained critical misses.
Restore the smallest necessary cue and retest the affected cases. Prefer the
shorter version when it preserves the required behavior and saves context on
the tested tasks. Report mixed results and limits on generalization.
