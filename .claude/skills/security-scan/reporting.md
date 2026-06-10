# Phase 4: Report

For each verified finding, use this structure.

Use the `x-ray.md` protocol summary, actor map, user journey map, lifecycle map, and value-flow map in the Executive Summary, Methodology, and finding impact explanations.

## Finding Format

**[SEVERITY] Title**

- **File:** `contract.sol:lineNumber`
- **Description:** What is wrong and why
- **Exploit Scenario:** Step-by-step attack path
- **Impact:** Quantified damage
- **Recommendation:** Specific fix with code if possible

## Severity

- CRITICAL: fund loss
- HIGH: significant loss or protocol break
- MEDIUM: conditional loss or DoS
- LOW: minor issues

Begin with the Recon Summary, then list verified findings by severity.

## Output Format

Generate a comprehensive audit report with the following sections.

## 1. JSON Report

Write to `.audit/findings.json` with this extended format:

```json
{
  "findings": [
    {
      "id": "[Finding-001]",
      "title": "[title]",
      "severity": "critical|high|medium|low",
      "confidence": "high|medium|low",
      "confidenceScore": 0,
      "file": "[path]",
      "line": 0,
      "endLine": 0,
      "description": "[description]",
      "exploitScenario": {
        "attacker": "[who]",
        "steps": ["step 1", "step 2", "..."],
        "profit": "[estimated profit]",
        "cost": "[attack cost]"
      },
      "impact": "[impact]",
      "remediation": "[fix]",
      "codeSnippet": "[relevant code]",
      "category": "[category]",
      "detectedBy": ["mindset1", "mindset2"],
      "historicalReference": "[similar real exploit if known]",
      "discoveryPath": "[how this finding was discovered]"
    }
  ]
}
```

## 2. Markdown Report

Write to `.audit/report.md` with full details:

```md
# Security Audit Report

## Executive Summary
One paragraph overview: what was audited, key risks found, overall assessment.

## Methodology
Describe your architecture, detection strategy, and verification approach.

## Findings
For each finding, sorted by severity:

### [SEVERITY-ID] Title
**Confidence**: XX/100 (or High/Medium/Low)
**File**: path:line-endLine
**Category**: category

**Description**
Full explanation of the vulnerability.

**Exploit Scenario**
1. Attacker does X
2. Contract responds with Y
3. Attacker extracts Z

**Vulnerable Code**
Code snippet.

**Impact**
Quantified damage assessment.

**Recommendation**
Specific fix with before/after code.

**Historical Reference**
Similar exploit: [name, year, amount lost]

---

## Appendix
- Scope: X files, Y LOC
- Duration: Z seconds
- Tools used: [list]
- Detection method: [your choice from Step 5]
- Verification method: [your choice from Step 7]
```

## 3. Console Summary

Print a brief summary to terminal after writing files.

Include:

- total Solidity files reviewed
- confirmed findings by severity
- highest severity
- tool outputs used
- paths written: `.audit/findings.json`, `.audit/report.md`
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
