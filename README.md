# Demo AI Auditor

A demo smart contract bug-hunting agent built as a Claude skill.

The goal is to make `/security-scan` behave like a staged security auditor instead of one long prompt. The agent first understands the protocol, then maps the code, then hunts for bugs with multiple mindsets, verifies confidence, and writes audit outputs.

## What This Demo Shows

- A single public command: `/security-scan`
- A modular internal skill system under `.claude/skills/security-scan/`
- A first-stage `x-ray` pass that understands the protocol before hunting bugs
- Tool-aware auditing with Slither, Aderyn, Foundry, Echidna, and Medusa when available
- Multi-mindset bug detection using attacker, accountant, spec, and edge-case perspectives
- Confidence scoring and structured reports

## Project Layout

```text
.
|-- .claude/
|   `-- skills/
|       |-- security-scan.md
|       `-- security-scan/
|           |-- soul.md
|           |-- x-ray.md
|           |-- prerequisites-and-tools.md
|           |-- tool-integration.md
|           |-- reconnaissance.md
|           |-- exploit-context.md
|           |-- multi-mindset-detection.md
|           |-- verification-confidence.md
|           `-- reporting.md
`-- src/
    `-- Test.sol
```

## Skill Flow

`security-scan.md` is the router. It keeps `/security-scan` as the only public command and loads the internal stages in order:

1. `soul.md` defines the auditor behavior and accuracy discipline.
2. `x-ray.md` builds the protocol model: purpose, actors, user journeys, lifecycle, value flow, and possible flaw surfaces.
3. `prerequisites-and-tools.md` checks which external analysis tools should be used.
4. `tool-integration.md` reads tool outputs and converts them into evidence.
5. `reconnaissance.md` inventories Solidity files, entrypoints, trust boundaries, and risk scores.
6. `exploit-context.md` brings in real-world exploit patterns for calibration.
7. `multi-mindset-detection.md` runs four independent detection passes over each public/external function.
8. `verification-confidence.md` scores each candidate finding from 0 to 100.
9. `reporting.md` writes the JSON and Markdown audit reports.

Every stage ends with the same `Stage Output` format:

- `Inspected`
- `Facts`
- `Assumptions`
- `Leads`
- `Carry Forward`
- `Gate`

This makes the agent carry useful state from one stage into the next instead of rediscovering context every time.

## The X-Ray Stage

`x-ray.md` is the understanding phase.

It does not report final bugs. It builds the model that later stages use:

- protocol summary
- actor map
- user journey map
- state/lifecycle map
- value-flow map
- logic-flaw surfaces
- money-flaw surfaces
- unclear assumptions to verify later

This stage is meant to stop the agent from jumping straight to generic vulnerability names before it understands how the protocol is supposed to work.

## Detection Mindsets

The main bug-hunting stage analyzes every external/public function from four angles:

- `[ATTACKER]`: steal funds, break assumptions, reenter, front-run, or amplify with flash loans
- `[ACCOUNTANT]`: financial correctness, shares, rounding, balances, fees, precision
- `[SPEC]`: mismatch between docs, names, invariants, access control, and implementation
- `[EDGE]`: zero values, max values, first use, last use, repeated calls, revert paths

After all four passes, the agent merges duplicates by root cause and uses consensus to improve confidence.

## Tool Outputs

The skill can use these optional outputs:

```text
.audit/slither-output.json
.audit/aderyn-report.md
.audit/test-results.txt
.audit/fuzz-results.txt
.audit/echidna-results.txt
.audit/medusa-results.txt
```

Missing tools do not block AI-only analysis, but the agent must say which tools were missing and avoid claiming tool-backed confidence without evidence.

## Expected Reports

The final reporting stage writes:

```text
.audit/findings.json
.audit/report.md
```

The JSON report is intended for automation. The Markdown report is intended for humans reviewing the audit.

## How To Try It

clone this repo to your codebase, then invoke:

```text
/security-scan
```

The agent should run the internal stages in order, starting with `x-ray`, and produce stage outputs before the final report.

## How To Improve The Agent

Good next improvements:

1. Add a Foundry demo harness so the proof stage can generate or verify real PoCs.
2. Add expected-output examples under `.audit/` for demo comparison.
3. Expand `x-ray.md` with protocol-specific branches for vaults, lending, staking, governance, and bridges.
4. Add stricter false-positive filtering after the confidence stage.
5. Add a small vulnerable protocol with more than one bug class to test coverage.
