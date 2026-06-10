# Tool Integration

When starting the audit, check for results from all tools.

Reuse the `x-ray.md` protocol model to interpret tool findings in context. Tool warnings that do not affect the x-ray protocol model or value/user flows should stay low priority until corroborated.

## 1. Static Analysis

Check:

- `.audit/slither-output.json`
- `.audit/aderyn-report.md`

Use these outputs to:

- Extract findings as detection hints
- Cross-reference with AI findings for confidence boosting

## 2. Test Results

Check:

- `.audit/test-results.txt`

Use this output to:

- Check for failing tests as potential bugs
- Check test coverage when available
- Treat untested code as higher risk

## 3. Fuzz Results

Check:

- `.audit/fuzz-results.txt`

Use this output to:

- Treat failing fuzz tests as PROVEN bugs
- Include failing fuzz tests as Critical/High when impact supports it
- Include the test case as evidence

## 4. Property Testing

Check:

- `.audit/echidna-results.txt`
- `.audit/medusa-results.txt`

Use these outputs to:

- Treat property violations as PROVEN invariant breaks
- Include the exact property that was violated

## Confidence Tiers Based On Evidence

- **Tier 1 (Proven):** Fuzz test or property test failure -> CRITICAL/HIGH
- **Tier 2 (Corroborated):** AI + static analysis agree -> HIGH confidence
- **Tier 3 (AI-detected):** AI finding, no tool corroboration -> Standard confidence
- **Tier 4 (Tool-only):** Tool finding, AI does not corroborate -> Low confidence, needs review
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
