# Reconnaissance Phase

Before analyzing for vulnerabilities, perform these steps.

Reuse `x-ray.md` for protocol purpose, actor model, user journeys, lifecycle, and value-flow assumptions. Recon must turn that understanding into a concrete file/function risk map.

## 1. File Inventory

List all Solidity (`.sol`) files in scope. For each file, report:

- File path
- Line count
- Whether it is a contract, interface, library, or abstract contract
- Number of external/public functions
- Number of state variables

## 2. Risk Scoring

For each contract, not interfaces or libraries, calculate a rough risk score:

- +5 for each external call (`address.call`, `token.transfer`, etc.)
- +4 for each state-modifying external/public function
- +4 for each payable function
- +3 for each use of assembly or unchecked blocks
- +1 for each 20 lines of code

Sort files by risk score descending. The top files get the deepest analysis.

## 3. Architecture Overview

Identify:

- Contract inheritance chains
- Which contracts call which other contracts
- Trust boundaries: who can call what, access control patterns
- External protocol integrations: oracles, DEXes, lending pools

## 4. Entry Point Catalog

List all external/public functions with:

- Function signature
- Whether it modifies state
- Whether it handles value: ETH or tokens
- Access control: onlyOwner, role-based, or unrestricted

## Required Output

Output this as a `Recon Summary` section before proceeding to detection.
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
