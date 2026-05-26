# Solidarity Fund — Design Standards

> Figma file: [Bread Solidarity Fund](https://www.figma.com/design/B6pfKFiU3oVQRq7ACKcTmf/Bread-Solidarity-Fund) · File key: `B6pfKFiU3oVQRq7ACKcTmf`
> For shared foundations and components see [`design-system.md`](../design-system.md)

---

## Product Pages (Not in Figma Design System)

These pages exist in the live `crowdstaking-v2` codebase but have no corresponding component pages in the Figma design system file.

### Governance Page (`/governance`)

Displays the BREAD token distribution voting interface. Components:
- `DistributionOverview` — Shows current BREAD distribution pie chart / totals
- `VotingPower` — Shows user's current voting power
- `CastVote` — Voting UI with project rows
- `ProjectRow` — Individual project allocation row
- `ResultsPanel` — Shows governance results
- `VotingHistory` — Historical votes display
- `InfoCallout` — Information callout block
- `GapInfoIcon` / `GapModalContent` — GAP (Governance-Attributed Projects) info modal

Nav links: **Bake**, **Governance** (+ Vote, Vaults sublinks for users with `lpVaults` feature flag)

### LP Vaults Page (`/governance/lp-vaults`)

Allows users to lock LP tokens to gain governance voting power. Components:
- `LPVotingPowerPage` — Main page layout
- `SelectTransaction` — Choose lock/withdraw action
- `VaultPanel` — LP vault display card
- `VotingPowerPanel` — Shows voting power from locked tokens
- `LPVaultTransactionModal` — Multi-step transaction modal:
  - **Lock flow**: `IncreaseAllowance` → `Lock` → `LockingTransaction`
  - **Withdraw flow**: `WithdrawTransaction`
  - Shows `VPRate` (voting power rate display)

> These pages should be designed and added to the Figma file as new component pages.
