# agentforce-master-prompt

A Claude Code skill that turns a rough idea for a Salesforce Agentforce agent
into one clean master prompt a coding agent can execute against a real org
without guessing.

It produces the prompt only. It does not write the `.agent` file, does not write
eval XML, and does not deploy.

## Why

Ask a coding agent to "build an Agentforce agent that refuses refunds over 500"
and it will invent action names, put the gate in one place instead of three, set
the gate variable from LLM judgment, and write an eval that cannot deploy.

Every one of those is a known failure. This skill encodes them as hard
constraints in the prompt, so the coding agent does not rediscover them the
hard way.

## What it knows

| Area | Covered |
|---|---|
| Agent Script | The three layer gate, `available when`, sigils, router hygiene, null safety, placement rules that break deploys |
| Evals | `AiEvaluationDefinition` vs `AiTestingDefinition`, custom evaluation criteria, the `<parameter>` shape trap, JSONPath limits, version pinning |
| CLI | `sf project deploy start`, `agent test run`, `agent generate test-spec`, `agent test run-eval`, `agent validate authoring-bundle` |

## Install

```bash
git clone https://github.com/kharevanai/agentforce-master-prompt.git \
  ~/.claude/skills/agentforce-master-prompt
```

Restart Claude Code. The skill is then available as
`/agentforce-master-prompt`, and triggers on its own when you describe an
Agentforce agent that needs a rule it cannot talk itself out of.

## Use

Describe the agent in whatever shape the idea is in:

> make an agent for the bank that refuses wire transfers over 10k unless a human
> approves, and some tests to prove it actually refuses

You get back one master prompt in a single code block, plus a scorecard. Paste
the prompt into a fresh coding agent session.

`references/worked-example.md` shows that exact idea turned into a finished
prompt.

## Structure

```
SKILL.md                        the workflow, under 200 lines
references/
  agent-script.md               gate pattern, syntax, router
  evals.md                      XML shapes, JSONPath limits
  cli.md                        sf commands
  worked-example.md             one idea, start to finish
```

Detail lives in `references/` and loads only when the idea needs it.

## A note on the constraints

Every trap in the reference files came from a build that broke, not from
documentation. Two examples:

- A null gate variable kills the turn with "I encountered an unexpected error."
  An unknown record returns null, and a null in a numeric comparison is fatal.
  Guard before you compare.
- `before_reasoning` breaks the gate on EinsteinHyperClassifier routers. Use
  `after_reasoning` and `available when` instead.

## Sources

- [Agent Script](https://github.com/salesforce/agentscript), open source, Apache 2.0
- [Agentforce Developer Guide](https://developer.salesforce.com/docs/ai/agentforce/guide/agent-script.html)
- [Custom evaluation criteria](https://developer.salesforce.com/docs/einstein/genai/guide/testing-api-custom-evaluation-criteria.html)
- [Agent Script recipes](https://developer.salesforce.com/sample-apps/agent-script-recipes)

## License

MIT
