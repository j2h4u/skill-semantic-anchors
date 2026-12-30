# Semantic Anchors

An agent skill for writing concise prompts, skills, tickets and session handoffs
while keeping permissions, constraints and acceptance criteria explicit.

## What it does

A semantic anchor is a short name that calls up a familiar technique.
The skill keeps project rules explicit, including who acts, when to stop
and how to check the result.

For example, a paragraph explaining how to generate inputs and shrink failing
cases can become “Use property-based testing with shrinking.” The requirement
“Save the smallest failing case you found as a regression test” stays explicit.

For a short ticket, refinement means removing filler or clearing up a decision.
A precise ticket can stay exactly as written. Compression helps when a longer
document spends many words explaining methods its readers already know.

When revising text, [independent reviewers](references/independent-workflow.md)
look for likely misunderstandings. A fresh reviewer checks the edits for changes
in meaning, such as turning a proposed action into an approved one. If the host
cannot delegate, the agent reports a self-review and leaves independent approval pending.

## Install

Clone into your agent's skills directory. If you already have this checkout,
skip to [Update](#update).

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/j2h4u/skill-semantic-anchors.git ~/.agents/skills/semantic-anchors
```

To share the checkout with Claude Code, create a link if
`~/.claude/skills/semantic-anchors` is free.

```sh
mkdir -p ~/.claude/skills
ln -s "$HOME/.agents/skills/semantic-anchors" "$HOME/.claude/skills/"
```

## Update

Both skill paths use the same checkout.

```sh
git -C ~/.agents/skills/semantic-anchors pull --ff-only
```

Your agent host may need a new session to discover the skill or its updates.

## Use

The skill supports drafting from scratch and revising existing documents.
Hosts with automatic skill selection can pick it up from a writing request.
You can also invoke it by name.

> Write an AGENTS.md for this project using its build scripts and contribution guide.

> Refine this issue for the next agent. Keep the scope, evidence and acceptance criteria.

> Use $semantic-anchors to compress AGENTS.md. Show the proposed rewrite without editing files.

> /semantic-anchors Prepare a session handoff. Keep decisions, blockers and the next authorized action explicit.

[SKILL.md](SKILL.md) contains the instructions. [EVALUATION.md](EVALUATION.md)
describes how to test a rewrite on representative tasks.

## License

The [PolyForm Noncommercial License 1.0.0](LICENSE.md) permits use under its stated terms.
To request written permission for commercial use, [open an issue](https://github.com/j2h4u/skill-semantic-anchors/issues/new)
or contact the [copyright holder](https://github.com/j2h4u).
