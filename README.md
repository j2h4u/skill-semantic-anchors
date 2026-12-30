# Semantic Anchors

An agent skill for writing and refining prompts, skills, tickets and session handoffs.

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

## Install

Clone once into a supported skills directory.

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/j2h4u/skill-semantic-anchors.git ~/.agents/skills/semantic-anchors
```

To use the same installation in Claude Code, link it from a free skill path.

```sh
mkdir -p ~/.claude/skills
ln -s "$HOME/.agents/skills/semantic-anchors" "$HOME/.claude/skills/"
```

## Update

Both skill paths use the same checkout.

```sh
git -C ~/.agents/skills/semantic-anchors pull --ff-only
```

## Use

The skill supports drafting from scratch and revising existing documents.
Hosts with automatic skill selection can pick it up from a writing request.
You can also invoke it by name.

> Write an AGENTS.md for this project using its build scripts and contribution guide.

> Refine this issue for the next agent. Keep the scope, evidence and acceptance criteria.

> Prepare a handoff so another agent can resume this session in a fresh context.

> Use $semantic-anchors to compress AGENTS.md. Show the proposed rewrite without editing files.

> /semantic-anchors Shorten this runbook in place. Keep the deployment and rollback rules intact.

[SKILL.md](SKILL.md) contains the instructions. [EVALUATION.md](EVALUATION.md)
describes how to test a rewrite on representative tasks.

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md). For commercial use, request written permission
from the [copyright holder](https://github.com/j2h4u).
