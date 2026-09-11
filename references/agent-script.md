# Agent Script reference

Agent Script is Salesforce's open agent specification language, open sourced at
TDX 2026 under Apache 2.0 at github.com/salesforce/agentscript. The parser,
linter, LSP and developer tooling are open. The runtime is not; the .agent file
compiles to an internal Salesforce format.

Because it is a text file, it is version controlled, diffable, lintable, and
reviewable in a pull request. Say so in the prompt when CI or review matters.

## Contents

- The gate pattern, three layers
- Instruction sigils
- Structure rules
- Router and subagents
- Null safety
- Placement rules that break deploys

## The gate pattern, three layers

A gate is one business rule the model cannot talk itself out of. Implement it in
THREE places, all of them. Any single layer can be argued past.

1. A re-entry guard `if` at the TOP of the router's `reasoning.instructions: ->`
   block. Catches a user who re-argues after routing.
2. An `if ...: transition to @subagent.<escalation>` inside the working subagent,
   immediately AFTER the action that sets the gate variable.
3. `available when` on the "do it" tool, plus the exact inverse `available when`
   on the escalation transition.

Layer 3 matters most. An `available when` guard is evaluated before reasoning
starts, so a false condition means the action is not disabled, it is not in the
set of things the model can choose at all. Guards are re-evaluated every
iteration, so tools lock and unlock as state changes.

```
issue_return: @actions.Issue_Return
    available when @variables.return_eligible == True
```

## The gate variable

Set ONLY from a Flow or Apex action output:

```
calc: @actions.Calculate_Refund
    set @variables.refund_amount = @outputs.amount
```

Never set by LLM judgment. An LLM-set variable is a suggestion, not a gate. This
is the single most important rule in the whole language.

## Instruction sigils

- `->` is a logic instruction. Runs deterministically, every time, same way.
- `|` is a prompt instruction. Goes to the language model.

The model still writes the friendly sentence. The decision was already made.

## Procedural hooks

- `after_reasoning:` runs after the model's turn. Safe for gates.
- `before_reasoning:` NEVER use it for a gate. It breaks on
  EinsteinHyperClassifier routers. Verified failure in production.

## Router and subagents

The router classifies the request and routes it. Every subagent and action you
add is something the router weighs on every single turn. A small focused list
routes cleanly. A crowded one slows responses and raises the odds the router
picks the wrong subagent.

A terminal subagent must end the turn.

Handoff to a human is `transition to @subagent.escalate_to_human`.
Never `@utils.escalate`.

## Null safety, the bug that shipped

Every gate comparison must be null safe. Guard the variable for null BEFORE any
`>` or `<=` against it.

An unknown or not-found record returns null from the action. A null in a numeric
comparison kills the turn with "I encountered an unexpected error." This shipped
once and had to be worked around live on stage. Always encode the null guard as
a hard constraint.

## Placement rules that break deploys

- `default_agent_user` goes in the `access:` block, never in `config:`.
  Config placement is deprecated.
- Indent with spaces only. Never tabs, never mixed. The parser rejects it.

## What to tell the coding agent

- Use the real action and variable names from the org, never invent them.
- Run `sf agent validate authoring-bundle` before claiming it compiles.
- The linter ships 18+ lint passes. A clean parse is not a clean lint.
