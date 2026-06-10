# X-Ray Stage

This is the first real analysis stage after `soul.md`.

Goal: build a deep protocol model before vulnerability detection, tool interpretation, risk scoring, or reporting.

Do not report final findings in this stage. You may create leads, but every lead must remain a lead until `multi-mindset-detection.md` and `verification-confidence.md` prove or reject it.

## Inspect

Review all available project context:

- Solidity files
- README and docs
- comments and NatSpec
- tests
- deployment scripts
- configuration files
- existing `.audit` outputs if present

If docs are missing, infer carefully from code names, state variables, modifiers, events, and function behavior. Mark inferred ideas as assumptions.

## Protocol Purpose And Category

Identify:

- what the protocol is supposed to do
- protocol category: vault, token, staking, lending, bridge, oracle, NFT, governance, marketplace, AMM, payment flow, or other
- assets involved: ETH, ERC20, ERC721, shares, debt, collateral, rewards, prices, permissions, or accounting units
- what success looks like for normal users
- what failure would look like economically or logically

## Actors And Trust Model

Map:

- regular users
- depositors
- withdrawers
- borrowers
- liquidators
- admins/owners
- keepers
- oracle/reporters
- external protocols
- token contracts
- attackers

For each actor, identify:

- what they can call
- what they are trusted to do
- what they can influence
- whether they can receive callbacks
- whether they can control timing, ordering, prices, or balances

## User Interactions And Call Journeys

Build user journeys before bug hunting:

- setup and initialization
- deposit, mint, stake, or enter
- update position
- borrow, repay, liquidate, or settle
- claim rewards or fees
- withdraw, redeem, unstake, or exit
- admin maintenance
- emergency actions

For each journey, record:

- entry functions
- required state before the action
- state changes during the action
- external calls during the action
- expected final state
- what can happen if the action is repeated, reordered, or interrupted

## Logic Flow And Lifecycle

Model the lifecycle:

- uninitialized
- initialized
- active
- paused
- partially completed
- closed/finalized
- emergency/recovery mode

Identify logic-flaw surfaces:

- functions callable in the wrong state
- missing transition checks
- inconsistent behavior between similar flows
- actions that can be replayed
- assumptions about first use or last use
- mismatch between function names, docs, and actual behavior

## Value And Money Movement

Trace value movement at a high level:

- ETH entering and leaving
- tokens entering and leaving
- shares minted or burned
- balances increased or decreased
- debt/collateral created or cleared
- rewards accrued or claimed
- fees charged or distributed
- prices or reserves read

Identify money-flaw surfaces:

- external call before accounting update
- value transfer before balance reduction
- share/accounting inflation
- rounding or precision pressure
- spot price or single-source price dependency
- reward double-counting
- locked funds
- flash-loan-amplifiable flows

## Required Carry Forward

The `Carry Forward` section must include:

- protocol summary
- actor map
- user journey map
- state/lifecycle map
- value-flow map
- logic-flaw surfaces
- money-flaw surfaces
- unclear assumptions to verify later

If the protocol cannot be understood enough to continue, set `Gate` to `BLOCKED`.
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
