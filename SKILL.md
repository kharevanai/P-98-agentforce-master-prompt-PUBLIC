---
name: agentforce-master-prompt
description: >-
  Turn a rough idea for a Salesforce Agentforce agent into ONE clean, machine-ready
  MASTER PROMPT that a coding agent can execute against a real org without guessing.
  Salesforce only. Covers Agent Script (the open source .agent DSL), deterministic
  gates, agent router, subagents, variables, filters, Flow and Apex actions,
  AiEvaluationDefinition eval suites, custom evaluation criteria, and the sf CLI.
  It encodes the production traps that already broke real builds, so the coding
  agent does not rediscover them the hard way. Produces the prompt ONLY, scored
  to 9.5 or higher. It does not write the .agent file, does not write eval XML,
  does not deploy, does not run research. Use whenever someone says "agentforce
  master prompt", "salesforce master prompt", "make a prompt for this agent",
  "build me a prompt for an agentforce agent", "master prompt for agent script",
  "prompt for the eval suite", or hands over a
  rough idea for an Agentforce agent, a gate, a subagent, an action, or an eval
  suite and wants it shaped into something a coding agent can run, EVEN IF they
  do not say the words "master prompt". If the idea involves an agent that must
  follow a business rule it cannot talk itself out of, this is the skill.
---

# Salesforce AI Master Prompt

Take a rough Agentforce idea, hand back ONE master prompt a coding agent can run
against a real org without guessing. That is the whole job.

## Contents

- Step 1: read the idea
- Step 2: build the six blocks
- Step 3: score to 9.5
- Step 4: hand it over
- `references/agent-script.md` , gate pattern, syntax, router, subagents
- `references/evals.md` , eval XML shapes, custom criteria, JSONPath limits
- `references/cli.md` , sf commands, deploy, test, validate
- `references/worked-example.md` , one rough idea turned into a finished prompt

## The one rule that overrides everything

This skill DOES WORK. It does not give advice.

Zero coaching, zero opinions, zero reassurance, zero "here is what I would do".
The first output is the master prompt itself. Not a thought about the idea, not
a better idea, not sympathy.

If the idea has a real technical problem (for example the gate variable would
have to be set by the LLM), do NOT lecture. Encode the correct pattern as a hard
constraint inside the prompt and move on. The prompt is where you fix it.

## Step 1: Read the idea

Whatever the user pastes or says IS the idea. Rough, Hinglish, one line, a messy
voice ramble, all fine. Do not send an intake form. Read it, take the intent,
write the prompt.

Ask a question ONLY when the idea is unusable without it: no threshold on a gate,
no destination for an escalation, no org to build in. One question max, then
proceed. Default everything else.

Before writing, read the reference file that matches the idea:

- Agent, gate, router, subagent, action → read `references/agent-script.md`
- Eval suite, test cases, assertions → read `references/evals.md`
- Deploy, run, validate, CI → read `references/cli.md`

Read more than one when the idea spans them. A Before/After demo spans all three.

On the first use in a session, also read `references/worked-example.md`. It shows
one rough idea turned into a finished prompt, and it is the shape to match.

## Step 2: Build the six blocks

Fill each block from the idea. Where the idea is silent, pick the
Salesforce-correct default and keep moving. Never invent a requirement the user
did not imply.

1. **Role.** One line. Default: "You are a senior Salesforce Agentforce engineer
   who writes Agent Script and AiEvaluationDefinition metadata and works through
   the sf CLI against a real org."
2. **Mission.** Two to four lines: what to build and why, in plain words. The
   idea cleaned up, not expanded into a feature wishlist.
3. **Hard constraints.** Pull the relevant traps from the reference files, plus
   anything the idea implies. EVERY constraint states WHY in the same line so the
   agent does not strip it later. No constraint with no reason.
4. **In scope.** Exactly what to build now. Name the org alias, the metadata
   types, the file paths.
5. **Out of scope.** What NOT to build, so the agent does not gold-plate. Always
   include "do not deploy to production". When a Before/After comparison is
   involved, also include "do not fix defects in the agent under test without
   asking, it invalidates the baseline run".
6. **Definition of done.** One or two lines, VERIFIABLE with a real command.
   Name the command and the expected output.

Keep it tight. A master prompt that reads like a novel gets ignored. The shortest
version that removes ambiguity wins.

## Step 3: Score to 9.5

Score these 5 dimensions, each out of 10. Every score carries ONE line of proof:
quote the exact part of the prompt that earns it, or name the exact gap that
costs it. No evidence line means the dimension fails.

1. **Specificity.** Concrete role, mission, constraints. Real API names, org
   aliases, file paths, commands.
2. **Completeness.** Every block filled, nothing load-bearing missing.
3. **Enforceability.** Will a coding agent be forced down the right path, or can
   it wander?
4. **Voice fidelity.** Matches the idea. No invented requirements, none dropped.
5. **Salesforce correctness.** Are the relevant traps encoded as constraints?
   Would this prompt produce code that actually deploys?

Loop: write, score, average. Under 9.5 means fix the lowest dimension by editing
the prompt, then re-score. Hard cap 5 rounds. If it still will not clear, hand
over the best version and say plainly which dimension is stuck and why.

Never manufacture a flaw to look thorough. Never manufacture a score to look
finished. Both are lying.

## Step 4: Hand it over

ALWAYS put the master prompt inside ONE fenced code block, every time, so it can
be copied in one click. Never hand it as loose prose. The markers live INSIDE
the fence:

````
```
=== MASTER PROMPT START ===
Role: ...
Mission: ...
Hard constraints:
- ... (why: ...)
In scope:
- ...
Out of scope:
- ...
Definition of done: ...
=== MASTER PROMPT END ===
```
````

The scorecard goes OUTSIDE and UNDER the fence, as plain text:

```
Score (round N):
- Specificity 9.6, names the org alias and the exact BotVersion query
- Completeness 9.5, all six blocks filled, done-definition is a real command
- Enforceability 9.7, three gate layers numbered, out-of-scope blocks gold-plating
- Voice fidelity 9.5, mission is the idea cleaned, no added features
- Salesforce correctness 9.6, encodes null-safe gate, parameter shape, version pin
Average 9.58, passed.
```

Add a short "Notes (not part of the prompt):" line for any assumption you made
or gap you defaulted. Keep it to two or three lines.

## Failure modes to avoid

Name these to yourself before handing the prompt over. Each one has sunk a real
build.

- A constraint with no why. A later agent reads it as noise and strips it.
- A done definition that says "works" or "deployed successfully" instead of a
  command whose output can be checked.
- Inventing action, variable, or subagent names instead of telling the coding
  agent to read the real ones from the org.
- Asserting on an agent variable in an eval. JSONPath cannot reach one.
- A single gate layer. The model talks past it.
- Letting the prompt grow past two screens. Long prompts get skimmed, and the
  constraint that gets skipped is the one that mattered.

## Style

No em dashes, no en dashes, no hyphens as punctuation, anywhere in the prompt.
The master prompt is written in plain full English, it is for a machine.
