# sf CLI reference

## Contents

- Deploy
- Run tests
- Validate
- Inspect the org

## Deploy

There is no `sf agent test deploy`. Deploy is plain:

```bash
sf project deploy start --target-org <alias>
```

The eval definition must be present in the org before a run. Three routes get it
there: `sf project deploy start`, `sf agent test create`, or the Testing Center
UI. Prefer `project deploy start` for hand-authored XML.

## Run tests

```bash
sf agent test list --target-org <alias>
sf agent test run --api-name <TestName> --target-org <alias> --wait 20
sf agent test resume --job-id <id>
sf agent test results --job-id <id>
```

`--api-name` takes the TEST name, not the agent name. Passing the agent name
fails to resolve. Use `agent test list` to get the real names.

Flags on `agent test run`: `-n/--api-name`, `-o/--target-org`, `-w/--wait`,
`-d/--output-dir`, `--result-format json|human|junit|tap`,
`--test-runner agentforce-studio|testing-center`, `--verbose`.

Keep evidence with `--result-format json --output-dir ./results`.

## Author a test spec

```bash
sf agent generate test-spec
sf agent generate test-spec --from-definition path/to/x.aiEvaluationDefinition-meta.xml
sf agent test create --spec specs/myTest.yaml --api-name myTest --target-org <alias> --preview
```

`generate test-spec` prompts interactively and asks for a Label and a JSONPath
expression for each custom evaluation. `--from-definition` converts existing XML
into an editable YAML spec. `--preview` on `create` shows the generated XML
without touching the org.

The YAML shape for a custom evaluation:

```yaml
testCases:
  - utterance: Check warranty for case 00001033
    customEvaluations:
      - name: string_comparison
        label: Out of window never offers a claim
        parameters:
          - isReference: false
            name: operator
            value: contains
          - isReference: true
            name: actual
            value: $.generatedData.outcome
          - isReference: false
            name: expected
            value: not covered
```

## Run rich evals

```bash
sf agent test run-eval --spec specs/myTest.yaml --target-org <alias>
```

Takes a spec, not `--api-name`. Batch size maxes at 5. Use it when Testing
Center returns a server error on start.

## Validate

```bash
sf agent validate authoring-bundle --target-org <alias>
```

Compiles the .agent file. Run it before claiming anything compiles. A clean
parse is not a clean lint; the linter ships 18+ passes.

## Inspect the org

```bash
sf org display --target-org <alias>
sf data query -q "SELECT BotDefinition.DeveloperName, VersionNumber, Status FROM BotVersion" -o <alias>
```

The BotVersion query is the honest done-check for "is the agent live". Use it in
the definition of done rather than "deployed successfully".
