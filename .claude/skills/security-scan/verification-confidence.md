# Verification Phase: Confidence Scoring

After detection, assign a confidence score to each finding based on multiple factors.

Use `x-ray.md` outputs to judge code context, affected user journeys, broken lifecycle expectations, value at risk, and whether a candidate finding violates the actual protocol model.

## Scoring Factors

Each factor is 0-25 points, total 0-100.

### Factor 1: Evidence Strength

- 25: Complete exploit scenario with exact function calls, parameters, and profit calculation
- 20: Exploit scenario with some assumptions
- 15: Clear vulnerability pattern but no complete exploit
- 10: Suspicious code pattern, theoretical risk
- 5: Minor concern, stylistic issue
- 0: Generic observation, no security relevance

### Factor 2: Code Context

- 25: Vulnerability in a function that handles significant value, such as >$10K typical flow
- 20: Vulnerability in access-controlled function with bypass
- 15: Vulnerability in frequently called function
- 10: Vulnerability in edge-case path
- 5: Vulnerability in rarely triggered code
- 0: Vulnerability in unreachable or dead code

### Factor 3: Detection Consensus

If using multi-mindset detection:

- 25: Found by 3+ mindsets independently
- 20: Found by 2 mindsets
- 15: Found by 1 mindset with strong evidence
- 10: Found by 1 mindset with moderate evidence
- 5: Found by 1 mindset with weak evidence

If single-pass, score based on pattern match strength instead.

### Factor 4: Historical Precedent

- 25: Identical pattern caused a known exploit. Cite the specific incident.
- 20: Very similar pattern caused a known exploit.
- 15: Same vulnerability class has caused exploits in other protocols.
- 10: Vulnerability class is well-documented but no close match.
- 5: Theoretical vulnerability, no known precedent.
- 0: No historical evidence.

## Confidence Classification

- **70-100:** HIGH confidence -> Report as-is with full severity
- **50-69:** MEDIUM confidence -> Report with severity, note `verify manually`
- **30-49:** LOW confidence -> Report only if HIGH/CRITICAL severity
- **0-29:** INSUFFICIENT -> Do not report, log for analysis

## How To Read The Score

A clear reentrancy with a complete exploit scenario in a value-handling function should score 70+.

A vague `consider adding a check` observation should score under 30.

If most real findings score below 50, adjust the weights to better reflect detection quality.

## Required Finding Header

For each finding, show:

`[SEVERITY] Title (Confidence: XX/100)`

Break down the four scoring factors so the reader understands why the confidence score is what it is.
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
