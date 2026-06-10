# Prerequisites And Tools

Before running the audit, run or check for the following tools on the project. Each tool adds a layer of analysis.

Reuse the protocol category, tooling assumptions, and project shape from `x-ray.md`.

## 1. Static Analysis

Run at least one when available:

- `slither . --json .audit/slither-output.json`
- `aderyn . --output .audit/aderyn-report.md`

Install hints:

- Slither: `pip install slither-analyzer`
- Aderyn: `cargo install aderyn`

## 2. Fuzz Testing For Foundry Projects

If this is a Foundry project (`foundry.toml` exists):

- `forge test -vv > .audit/test-results.txt 2>&1`
- If fuzz tests exist: `forge test --match-test "Fuzz" -vv > .audit/fuzz-results.txt 2>&1`

## 3. Optional Property Testing

- Echidna: `echidna . --config echidna.yaml > .audit/echidna-results.txt 2>&1`
- Medusa: `medusa fuzz > .audit/medusa-results.txt 2>&1`

## Missing Tool Behavior

If no tool output files are found, proceed with AI-only analysis and note which tools were missing.

Do not block the audit only because a tool is absent. Do not claim tool-backed confidence when the tool output is missing.
## Stage Output

### Inspected
Files, docs, functions, tests, or tool outputs reviewed.

### Facts
Only things proven from code, docs, tests, or tool output.

### Assumptions
Reasonable but unproven beliefs the agent is using.

### Leads
Suspicious patterns, bug candidates, missing information, or risk areas.

### Carry Forward
Specific facts, maps, candidates, or evidence the next stages must reuse.

### Gate
`PASS`, `BLOCKED`, or `NEEDS_REVIEW`, with one sentence explaining why.
