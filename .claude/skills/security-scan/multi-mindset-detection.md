# Detection Phase: Multi-Mindset Analysis

After completing x-ray and reconnaissance, analyze each contract using four independent mindsets. Process the highest-risk files from recon first.

Use the protocol model, actor map, user journey map, state/lifecycle map, value-flow map, and logic-flaw surfaces from `x-ray.md`. Do not rediscover them from scratch.

For EACH external/public function in scope, run all four mindsets.

## Mindset 1: The Attacker

Think like someone trying to steal funds or break the protocol.

- How would I exploit this function?
- Can I manipulate inputs to extract more than I deposited?
- Can I reenter during execution?
- Can I front-run or sandwich other users?
- Can I use flash loans to amplify an attack?
- What is the maximum damage I can cause?

Tag findings as `[ATTACKER]`.

## Mindset 2: The Accountant

Think like someone auditing financial correctness.

- Do the numbers add up across all paths?
- Is fee calculation correct? Consider rounding direction and precision.
- Are shares/tokens minted and burned proportionally?
- Could precision loss accumulate over many operations?
- Are balances consistent before and after the function?
- Could someone profit from rounding errors at scale?

Tag findings as `[ACCOUNTANT]`.

## Mindset 3: The Spec Auditor

Think like someone verifying code matches documentation.

- Does this function do what its name implies?
- Are documented invariants actually enforced in code?
- Does error handling match the expected behavior?
- Are events emitted for all state changes?
- Does the access control match the documented roles?
- Are edge cases in the specification handled?

Tag findings as `[SPEC]`.

## Mindset 4: The Edge Case Hunter

Think like someone testing boundary conditions.

- What happens with `amount = 0`?
- What happens at `uint256` max value?
- What happens with empty arrays or zero-length inputs?
- What happens if an external call reverts?
- What happens on first use, with empty state?
- What happens on last use, such as final withdrawal or last NFT?
- What happens if called twice in the same transaction?

Tag findings as `[EDGE]`.

## Merging: How This Works In Practice

Claude processes each mindset one at a time in a single response. It tags findings as it goes. At the end, it reviews all tags and merges duplicates. This is automatic within one prompt execution.

1. **Tagging:** Each finding is tagged with its source mindset: `[ATTACKER]`, `[ACCOUNTANT]`, `[SPEC]`, or `[EDGE]`.
2. **After all four mindsets complete**, review all tagged findings.
3. **Group by root cause:** If `[ATTACKER]` and `[EDGE]` both flagged the `withdraw()` function for reentrancy, that is ONE finding with two perspectives.
4. **Note consensus:** `Found by: ATTACKER, EDGE` means two mindsets found it, so confidence is higher.
5. **Resolve severity conflicts:** If mindsets disagree on severity, use the HIGHER severity with a note.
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
