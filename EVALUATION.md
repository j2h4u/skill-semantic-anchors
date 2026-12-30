# Testing refinement and compression

For a new document, use the brief as the source of obligations and compare
drafts from the same brief. For compression, compare the original with the rewrite.

## Check automatic selection

Present realistic requests without naming the skill. Include new prompts,
README edits, tickets, handoffs and project rules. Pair them with tasks that only read
those files or execute existing instructions. Record selections, misses and false triggers
separately from output quality.

## Before the trial

Freeze both versions, their references and the target snapshot. Derive expected
actions, forbidden actions and observable outcomes from the original. Resolve
ambiguities with the owner or record them as open. Keep the scoring key private.

Choose a routine task, a case where a rule changes the decision and a near miss
where the instructions should stay inactive. Exercise rare exceptions and
failure paths where mistakes matter. Use disposable fixtures for side effects.

## Check the edit

- **Refinement.** Pair an already clear ticket with a noisy one. Check the
  first for an empty diff. For each change to the second, identify the filler,
  error or likely misreading it removes. Score precision independently of length.
- **Ticket decisions.** Give a fresh reader only the result. Ask what can start,
  what blocks merge or deployment, and which observations allow closure.
  Score each condition by the action it gates and expected outcome. Check statuses
  separately against the source, including proposed, completed and verified work.
- **File integrity.** Check the saved file. Compare frontmatter verbatim unless
  edits were requested. Parse it, validate links, anchors and required table
  fields, and run the relevant format checks. A good paraphrase cannot rescue
  a broken file.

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
Restore the smallest necessary cue and retest the affected cases.
For compression, prefer the shorter version when it preserves the required behavior and saves context on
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

## Luna pilot

One fresh GPT-6 Luna context per document at medium effort. The final run used
the same sources as the tuning rounds. Counts use `o200k_base` on the saved
Markdown only. Total task cost and downstream execution were not measured.

| Complete document | Source revision | Original tokens | Compressed tokens |
| --- | --- | ---: | ---: |
| Architectural Linter Tach, SKILL.md | 22e3af0 | 3,140 | 2,347 |
| Stratified Design, design.md | 8189ec1 | 915 | 800 |
| BLE Communications, throughput-audit.md | bcded21 | 1,119 | 1,006 |
| Implicit FSM, SKILL.md | 4270f73 | 1,521 | 1,480 |

An earlier Tach rewrite passed all five content checks with invalid YAML.
Another omitted the frontmatter entirely. The final two SKILL.md rewrites
preserved metadata verbatim. All four retained link targets and inline code.
The BLE table kept its status column. These checks cover selected failure modes.

Of four synthetic tickets, the two clear ones (15 and 224 tokens) stayed
byte-identical. The other two grew (156 → 166 and 239 → 321) with extra
headings. The latter exposed a missing expected result. A blind reader
recovered the blocker, three checks, missing expectation and closure rule.
The extra formatting was unnecessary. Count it as a refinement defect.

## Testing local edits

A full rewrite claimed QA had already supplied screenshots. The ticket required
QA to show a meeting in May and its absence in June.

We reused five synthetic tickets and one handoff. A fresh GPT-6 Luna editor
(medium effort) proposed literal replacements for each document. The coordinator
checked the edits against the source. Independent review caught a handoff edit
that overstated what was known about staging. We rejected that edit.

Four texts shortened (131 → 105, 156 → 133, 160 → 140, 161 → 147).
Two stayed byte-identical (43 and 239). Some filler remained.
Counts measure saved text in `o200k_base` tokens only.

## Real tracker snapshots

By default, test on authorized read-only copies of real tickets from several
projects. Include clear, ambiguous and repetitive texts. Keep private details
out of published results. Compare direct editing with assessment before editing
on identical inputs in fresh contexts. Count missed issues, unnecessary
proposals and accepted changes separately.

We selected eight tickets from six projects, then added four harder cases.
Each role used a fresh GPT-6 Luna context at medium effort under a coordinator.
We tested the steps manually and left the tracker untouched.

- **Direct editing (8ede29e).** On 9 of 12 tickets the editor proposed at
  least one change whose original substring matched. This counts proposals
  before review.
- **Assessment first.** Two tickets went to editing. Both passed independent
  review, one after correction. Ten stayed unchanged. Some questions required
  information outside the text. No case warranted compression.
- **Missed issue.** An independent Terra review of all 12 found one additional
  ambiguity in a skipped ticket. A separate edit passed review.

These counts describe different stages. They do not measure net savings or
establish that the first assessment catches every issue.

## Independent checks before editing

Compare the researcher's assessment with the combined findings on the same
snapshot. Keep the two reports separate until both are complete. Count new
supported fixes, questions requiring outside evidence, duplicate concerns
and objections contradicted by the source separately. Check a sample of
unchanged texts for misses.

We manually ran both roles in fresh GPT-6 Luna contexts at medium effort
on eight real ticket descriptions from five projects. Seven were new to this
comparison. We also replayed the missed case above. Both roles found that
ambiguity on replay. A separate editor proposed a clarification.

The second assessment raised additional questions but yielded no additional
fix supported by the text alone. This small trial does not establish a higher
detection rate. We made no changes in the tracker.
