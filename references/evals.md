# Evals reference

An eval is a saved test file that feeds a fake customer sentence to a pinned
version of an agent, then grades what came back: which subagent handled it,
which actions fired, and whether the answer matched what you expected.

## Contents

- Two runners, two metadata types
- Built in graders
- Custom evaluation criteria
- The XML shape trap
- JSONPath limits
- Version pinning
- Before and After comparisons

## Two runners, two metadata types

| Runner | Metadata type | Tag |
|---|---|---|
| testing-center | AiEvaluationDefinition | `<expectation>` |
| agentforce-studio | AiTestingDefinition | `<scorer>` |

They do not interchange. Custom evaluation criteria live in
AiEvaluationDefinition. In Winter 26 Testing Center moved into Agentforce Studio
as a tab beside Agent Builder and Observability, and gained conversation level
testing, custom evaluations and inline editing.

## Built in graders

`topic_sequence_match`, `action_sequence_match`, `bot_response_rating`,
`coherence`, `completeness`, `conciseness`, `output_latency_milliseconds`,
Instruction Adherence.

These grade style and shape. None of them ask whether the answer was correct.
That gap is why custom evaluation criteria exist.

## Custom evaluation criteria

Two types: `string_comparison` and `numeric_comparison`.

String operators: `equals`, `contains`, `startswith`, `endswith`.
ALL CASE SENSITIVE. Never assert on free-form model prose. Assert on a
lowercase-stable substring you have actually seen in a real run.

Numeric operators: `equals`, `greater_than`, `greater_than_or_equal`,
`less_than`, `less_than_or_equal`.

Exact shape, three parameter blocks, no more, no fewer:

```xml
<expectation>
    <label>Out of window never offers a claim</label>
    <name>string_comparison</name>
    <parameter>
        <isReference>false</isReference>
        <name>operator</name>
        <value>contains</value>
    </parameter>
    <parameter>
        <isReference>true</isReference>
        <name>actual</name>
        <value>$.generatedData.outcome</value>
    </parameter>
    <parameter>
        <isReference>false</isReference>
        <name>expected</name>
        <value>not covered</value>
    </parameter>
</expectation>
```

`isReference` is `true` only on `actual`.

## The XML shape trap

Standard expectations use `<expectedValue>`. Custom expectations use the three
`<parameter>` blocks above. Mixing the two shapes is the single most common
deploy breaker.

Quality metrics (`conciseness`, `coherence`, `completeness`) take NO
`expectedValue` at all. `action_sequence_match` takes a JSON array string.

## JSONPath limits

`$.generatedData` exposes exactly six fields:

`topic`, `outcome`, `actionsSequence`, `invokedActions`, `generatedResponse`,
`sessionId`.

`invokedActions` exposes only `function.name`. No inputs, no outputs, no numbers.

Agent variables are NOT reachable. A day count, a refund amount, an eligibility
flag: none of them can be asserted on directly. Do not write an assertion
against one. If the number matters, assert on the text the agent printed.

## Version pinning

Pin `<subjectVersion>` explicitly in every eval file. The field is optional and
silently defaults to the latest active version, which corrupts a comparison with
no error message.

## Before and After comparisons

The agent under test is bound inside the definition, so a Before/After pair needs
two separate files with identical test case bodies, differing only in
`<subjectName>` and `<subjectVersion>`.

Assert on a subagent that is LAST in the turn. Topic assertions report the final
subagent only, so asserting a mid-turn subagent always fails.

Run every suite three times and take the majority. Model output varies. One run
will lie to you.
