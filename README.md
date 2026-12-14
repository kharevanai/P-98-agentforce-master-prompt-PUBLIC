# P-98 · Agentforce Master Prompt

<img src="media/images/hero-summit.png" alt="Agentforce Master Prompt card: turns a rough Agentforce idea into one clean prompt" width="800">

**Status:** Working

## Summary

This is a Claude Code skill for Salesforce Agentforce. You give it a rough agent idea. It gives back one clean master prompt. A coding agent runs that prompt on a real org.

It makes the prompt only. No `.agent` file, no eval XML, no deploy.

## Why we built it

Coding agents get Agentforce rules wrong. They make up action names. They put a gate in one place, not three. They let the AI set its value. Their evals cannot deploy. So each known trap goes in the prompt as a hard rule.

## Important points

- It writes a prompt. It never builds or deploys.
- You get one prompt in one code block.
- A scorecard comes with it.
- Detail sits in `references/`. It loads only when needed.
- Every trap came from a build that broke.

## The story (STAR)

| | |
|---|---|
| **Situation** | Coding agents kept breaking Agentforce builds the same ways. |
| **Task** | Turn rough ideas into prompts with no guessing. |
| **Action** | We wrote one skill and 4 reference files. |
| **Result** | `SKILL.md` is 174 lines. The traps live in references. |

## How to use it

1. Install it:

   ```bash
   git clone https://github.com/kharevanai/P-98-agentforce-master-prompt-PUBLIC.git \
     ~/.claude/skills/agentforce-master-prompt
   ```

2. Restart Claude Code. Run `/agentforce-master-prompt`. Or just describe an agent with a firm rule. It starts by itself.
3. Write your idea in any shape. Paste the prompt into a fresh coding agent.

`references/worked-example.md` shows one idea turned into a finished prompt.

## What it knows

| Area | Covered |
|---|---|
| Agent Script | The three layer gate, `available when`, sigils, router hygiene, null safety, placement rules that break deploys |
| Evals | `AiEvaluationDefinition` vs `AiTestingDefinition`, custom evaluation criteria, the `<parameter>` shape trap, JSONPath limits, version pinning |
| CLI | `sf project deploy start`, `agent test run`, `agent generate test-spec`, `agent test run-eval`, `agent validate authoring-bundle` |

## Two traps, as examples

- A null gate variable kills the turn. You see "I encountered an unexpected error." An unknown record gives null. Comparing that as a number is fatal. Guard before you compare.
- The `before_reasoning` hook breaks the gate on EinsteinHyperClassifier routers. Use `after_reasoning` and `available when` instead.

## What is inside

- Skill steps live in `SKILL.md`.
- Gate, syntax and router notes are in `references/agent-script.md`.
- Eval XML shapes and JSONPath limits are in `references/evals.md`.
- Every `sf` command is listed in `references/cli.md`.
- One idea, start to finish, sits in `references/worked-example.md`.
- Our card picture is in `media/images/`.

## Built with

Claude Code skills, Markdown, Salesforce Agent Script, the `sf` CLI.

## Sources

- [Agent Script](https://github.com/salesforce/agentscript), open source, Apache 2.0
- [Agentforce Developer Guide](https://developer.salesforce.com/docs/ai/agentforce/guide/agent-script.html)
- [Custom evaluation criteria](https://developer.salesforce.com/docs/einstein/genai/guide/testing-api-custom-evaluation-criteria.html)
- [Agent Script recipes](https://developer.salesforce.com/sample-apps/agent-script-recipes)

## What is next

- Add more worked examples to `references/`.

## License

MIT, see [LICENSE](LICENSE).

## Rules for changes

How branches are named and how work goes into `master`: see [CONTRIBUTING.md](CONTRIBUTING.md).
