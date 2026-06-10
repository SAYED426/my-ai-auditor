---
name: security-scan
description: Multi-phase security auditor for Solidity smart contracts
invocation: /security-scan
---

# Multi-Phase Security Auditor

## When Invoked

Perform a structured, multi-phase security audit of all Solidity (.sol) files in the current project.

This file is only the public router for `/security-scan`. Do not run from this file alone. Load and execute every internal subskill below in order.

## Execution Rule

Do not summarize away stage instructions; execute each subskill fully.

Each subskill must produce the strict `Stage Output` block before the next subskill starts. The multi-mindset detection subskill must run for every external/public function in scope. Tool outputs boost confidence, but missing tools do not stop AI-only analysis.

## Internal Subskills

1. `security-scan/soul.md`
2. `security-scan/x-ray.md`
3. `security-scan/prerequisites-and-tools.md`
4. `security-scan/tool-integration.md`
5. `security-scan/reconnaissance.md`
6. `security-scan/exploit-context.md`
7. `security-scan/multi-mindset-detection.md`
8. `security-scan/verification-confidence.md`
9. `security-scan/reporting.md`

## Strict Stage Output

Every subskill must end with:

```md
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
```

Begin with the protocol model required by `x-ray.md`, continue through the Recon Summary required by `reconnaissance.md`, then continue through detection, verification, and reporting.
