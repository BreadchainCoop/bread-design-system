# Solidarity Fund — Design Standards

> Figma file: [Bread Solidarity Fund](https://www.figma.com/design/B6pfKFiU3oVQRq7ACKcTmf/Bread-Solidarity-Fund) · File key: `B6pfKFiU3oVQRq7ACKcTmf`
> For shared foundations and components see [`design-system.md`](../design-system.md)

---

## App identity

| Property | Value |
|---|---|
| Primary accent | `#EA5817` (Primary Orange) |
| Canvas background | `#F6F3EB` (Surface/Main — same across all Bread apps) |
| Page H1 colour | `#1B201A` (Ink) — standard, not coloured like Stacks |
| Icon colour | `#EA5817` (Primary Orange) |
| Button colour | Orange — Primary Button (Solidarity Fund) |
| Close button (modals) | Phosphor `X`, `#EA5817` orange, top-right |

> **Key difference from Stacks**: Solidarity Fund page titles and H1 headings are rendered in **Ink (`#1B201A`)**, not in the primary accent colour. The orange accent appears on buttons, icons, CTAs, and interactive elements — not headings.

---

## Buttons — DS file keys

All buttons imported from the Bread Design System file (`OYtf96ROFhou9nHezG5SOD`), Buttons page (`1:7`).

| Button | Use when | Default variant key | Component set key |
|---|---|---|---|
| **Primary Button (Solidarity Fund)** | Main affirmative CTA (Bake, Deposit, Confirm, Proceed) | `5d909915f725178fbf3b3c3691780cc51f962f6f` | `53d3e2d775f0fcb3ef35e6e37c396a62856014c8` |
| **Secondary Button (Solidarity Fund)** | Secondary actions (Cancel, Back, Close) | `8d247d9333b45030a05b7f788e0dcfc9257426fb` | `c69bba8737a3fd7e00defd3a4f24ca6376a2130a` |
| **Destructive Button** | Irreversible actions only | `24fba80501eae185f0f73b4a4382cc2495ab47fd` | `8e4fb6fdbd3e7bb7cec9b6215ddde2e752c4e148` |
| **Positive Button** | Success / confirm states (green) | — | `ce6b55c1e65e8198e64a8ccd01baff0d599e18f5` |

All buttons are **56px tall**. Always toggle `Icon left` ON + `Text` ON after placing. See [`design-system.md`](../design-system.md) → Section 2.1 for internal property keys.

**Production equivalent**: `<LiftedButton preset="primary">` from `@breadcoop/ui` — square-edged with 3D offset shadow. See [`design-system.md`](../design-system.md) → Section 6.1.

---

## Navigation bar — DS file keys

All nav bars imported from the Bread Design System file, Navigation bar page (`1:10`).

### Web nav bar

| Component | Context | Default variant key | Set key |
|---|---|---|---|
| `Bread solidarity fund navbar` | Standard desktop nav | `23e5b54f85d7ceb182921c6aa7f3540e86919d9a` (Default) | `73ae7c2a3a5e72d93a4810cb4377ec5f19755691` |

**Three variants:**
| Variant | Description |
|---|---|
| `Nav bar solidarity fund` | Default — not signed in |
| `Hover solidarity fund` | Hover state |
| `Variant3` | Connected (wallet connected) — ⚠️ naming issue, should be `Connected` |

### Mobile nav bar

| Component | Context | Default variant key | Set key |
|---|---|---|---|
| `Nav bread app bar Mobile` | Solidarity Fund mobile nav | `23e5b54f85d7ceb182921c6aa7f3540e86919d9a` | `414ac87a983ecf46081ca63bfe74ab99a9f34f53` |
| `Mobile app nav bar – account (solidarity fund)` | Account menu open state | — | `c2dd8623df3b882115c1f119937ab6831bc0d2d5` |

**Four mobile variants:**
| Variant key | State |
|---|---|
| `23e5b54f85d7ceb182921c6aa7f3540e86919d9a` | Default — logo + hamburger + orange Sign In button |
| `6d74ede4bbc7081d04631efb4772fe137a6c9b62` | Open — full drawer with nav links + app switcher |
| `d9ae849ce9bce56b0bb575b4912e619063af97dd` | Connected — logo + hamburger only |
| `f16f81228ea04ae1ec0020401a0d548def610416` | Open - not signed in — drawer with Sign In CTA at bottom |

> Use the `Connected` variant on any authenticated screen. Use `Open - not signed in` when the user needs to connect a wallet from the open menu.

### Dropdown menu items

Used in the Solidarity Fund desktop navigation dropdown.

| Component | Set ID | Key | Variants |
|---|---|---|---|
| Solidarity Menu item 1 | `212:2503` | `16d3d55fc4c779f099e907b6f395fe76679ce51f` | 2: Default, Hover |
| Solidarity Menu item 2 | `212:2517` | `74f834a4d4022780d6efb2c38961ecb52675d28f` | 2: Default, Hover |
| Solidarity Menu item 3 | `212:2550` | `b1bce20548538cdd644f91589bc74828080b0a37` | 2: Default, Hover |
| Solidarity Menu item 4 | `212:2619` | `637b92808f0063bd53d31395fc196963c48a6a55` | 2: Default, Hover |

---

## Icons

Always import from the Phosphor community file (`6chsKsbGWGpNhjynYv1XXZ`) — never from the DS file.

**Solidarity Fund icon colour**: `#EA5817` (Primary Orange)

After importing, set stroke colour to `#EA5817` and `strokeWeight = 1.5` on all VECTOR children. For neutral/secondary icons use `#808080` (Neutral/Grey).

See [`design-system.md`](../design-system.md) → Section 1.6 for the full import pattern and common icon keys.

---

## Cards & modals

Solidarity Fund follows the shared card spec. No custom card format — use the standard from [`design-system.md`](../design-system.md) → Section 5.

### Desktop dialog card (standard)

| Property | Value |
|---|---|
| Width | **563px** |
| Background | `#FDFAF3` (Surface/Paper 0) |
| Corner radius | **0px** — square edges always |
| Border | 1px `#F0EBE0` (Surface/Paper 1) |
| Padding | 24px left/right · 16px top/bottom |
| Item gap | 10px (vertical auto-layout) |
| Backdrop | `#1B201A` at 40% opacity, full-frame |
| Close button | Phosphor `X`, `#EA5817` orange, top-right |
| Primary CTA | Full-width **Primary Button (Solidarity Fund)** |

> Reference node: [1561:166](https://www.figma.com/design/OYtf96ROFhou9nHezG5SOD/Bread-Co-op-Design-System-V1.1?node-id=1561-166)

### Mobile bottom sheet

On mobile all dialog cards become bottom sheets. See [`design-system.md`](../design-system.md) → Section 5.2 for full spec (375px wide, top-only 20px radius, drag handle, 34px safe area).

---

## Withdrawal module

A 568px popup card handling the full withdrawal flow in 4 states.

| Variant | Key | Dimensions | State |
|---|---|---|---|
| No recipient | `4f094dc29ecc99d88f3f45baf602420d4f9b4ab9` | 568×378px | Empty address field, CTA disabled |
| Withdraw | `54b2a8b024c6e3699f2b343653d0effb47d3a55b` | 568×377px | Address + amount filled, orange CTA active |
| Loading | `449859a40e0f09ace33b789b5662cf83c8c875e6` | 568×381px | Spinner state |
| Success | `67c688262b3b5b77e6cd0c29e7ebc61caa5a0fe9` | 568×416px | Green checkmark, "Withdrawal Complete" |

| Component | Set key |
|---|---|
| Withdrawal module (Solidarity Fund) | `66835eb2df16a3ee79369b758efbdcc74340a548` |

Import the **Default variant key** of each state individually, or the set key to get all 4 states.

---

## Bake / Burn / Bridge card

The primary token operation module. Sits **inline on the page** — not in an overlay. 3-tab interface: Bake (xDAI → BREAD), Burn (BREAD → xDAI), Bridge.

Background: `#F6F3EB` (Surface/Main). Corner radius: ~12px.

### Bake card states

| State | Key |
|---|---|
| Not signed in | `36071457d3f5eea90e7f5e1337efd207ee785091` |
| Connected – no input | `ab877e52470d1666241fe2f401933835edc37e06` |
| Connected – with input | `c8ceb09450f6a6d0ea6d14c203b141ab0edaa1d3` |
| Text box selected | `8448819788e0e8be56f9e1a0a72fb3aa2f4acafc` |

Bake component set key: `faf4198568e17026232d595926eb578403d1ea13`

### Burn card states

| State | Key |
|---|---|
| Not signed in | `0a0bbe6801832fdd2f3240f180a3172dcd314f85` |
| Signed in | `cb0ee6f86def2f125c3d3c366a4b659e30e97e56` |
| With input (Variant3) | `10a882c2c6bb021b72e77282bef536094a95a133` |
| Text box selected (Variant4) | `ffc45f4f5d4cb34e37d925c861b8148a5856e5b8` |

Burn component set key: `9d3f41460a0620856cf13411ae73dd0793f3b16f`

### Bridge card

| Component | Set key |
|---|---|
| Bridge card | `8066d54cfef5b9ff9e4e3ac8aea6c7f91fb6df1e` |

Dark background variant — "Connect wallet" teal CTA (Li.Fi powered). Only 1 state currently designed.

---

## Deposit flow cards

Design mockups exist on the Deposit UI page (`774:3984`) but are not yet built as reusable components.

| Card | Node ID | Dimensions |
|---|---|---|
| Deposit method selection | `775:5928` | 563×482px |
| Deposit amount input | `776:807` | 563×511px |
| Deposit confirmation | `1346:214` | 563×722px |

> ⚠️ These should be componentised following the withdrawal module pattern (4 states, 568px wide) in a future design sprint.

---

## Component inventory — DS file keys

All imported from the Bread Design System file (`OYtf96ROFhou9nHezG5SOD`).

| Component | DS Page | Default variant key | Set key |
|---|---|---|---|
| `Primary Button (Solidarity Fund)` | Buttons `1:7` | `5d909915f725178fbf3b3c3691780cc51f962f6f` | `53d3e2d775f0fcb3ef35e6e37c396a62856014c8` |
| `Secondary Button (Solidarity Fund)` | Buttons `1:7` | `8d247d9333b45030a05b7f788e0dcfc9257426fb` | `c69bba8737a3fd7e00defd3a4f24ca6376a2130a` |
| `Destructive Button` | Buttons `1:7` | `24fba80501eae185f0f73b4a4382cc2495ab47fd` | `8e4fb6fdbd3e7bb7cec9b6215ddde2e752c4e148` |
| `Positive Button` | Buttons `1:7` | — | `ce6b55c1e65e8198e64a8ccd01baff0d599e18f5` |
| `Spinner/loader orange` | Buttons `1:7` | — | `c0f1ea1f5e71862ee67bb3623111c17483e20fc4` |
| `Bread solidarity fund navbar` | Navigation bar `1:10` | `23e5b54f85d7ceb182921c6aa7f3540e86919d9a` | `73ae7c2a3a5e72d93a4810cb4377ec5f19755691` |
| `Nav bread app bar Mobile` | Navigation bar `1:10` | `23e5b54f85d7ceb182921c6aa7f3540e86919d9a` | `414ac87a983ecf46081ca63bfe74ab99a9f34f53` |
| `Mobile app nav bar – account (SF)` | Navigation bar `1:10` | — | `c2dd8623df3b882115c1f119937ab6831bc0d2d5` |
| `Withdrawal module (Solidarity Fund)` | Navigation bar `1:10` | — | `66835eb2df16a3ee79369b758efbdcc74340a548` |
| `Bread solidarity fund logo` | Logo `1:13` | — | `86832865c835c87029f3dd44cd359dd4f79ce8d6` |
| `Bread solidarity fund logo vertical` | Logo `1:13` | — | `f2ed0e4e103bee42c1140aaf813c18aa7bae67af` |
| `Regular Chip` | Chips `1:11` | — | `f438ffd396a367bda4f507d628197bf1cd6cc375` |
| `Small Chip` | Chips `1:11` | — | `e05b6a2b3717c63280811af148b0dc2b6a954826` |
| `Bake card` | Swap module `2:6` | `36071457d3f5eea90e7f5e1337efd207ee785091` | `faf4198568e17026232d595926eb578403d1ea13` |
| `Burn card` | Swap module `2:6` | `0a0bbe6801832fdd2f3240f180a3172dcd314f85` | `9d3f41460a0620856cf13411ae73dd0793f3b16f` |
| `Bridge card` | Swap module `2:6` | — | `8066d54cfef5b9ff9e4e3ac8aea6c7f91fb6df1e` |
| `Footer – desktop` | Footer `1:9` | — | `2f6796902b19285fad30da80f67735acdfa7ea11` |
| `Footer – mobile` | Footer `1:9` | — | `2f7b53edcdd5329feed51f8901a38bdce7717b6f` |

---

## Product pages (not yet in Figma)

These pages exist in the live `crowdstaking-v2` codebase but have no corresponding Figma designs yet.

### Governance page (`/governance`)

Displays the BREAD token distribution voting interface.

| Component | Description |
|---|---|
| `DistributionOverview` | BREAD distribution pie chart / totals |
| `VotingPower` | User's current voting power |
| `CastVote` | Voting UI with project rows |
| `ProjectRow` | Individual project allocation row |
| `ResultsPanel` | Governance results display |
| `VotingHistory` | Historical votes |
| `InfoCallout` | Information callout block |
| `GapInfoIcon` / `GapModalContent` | GAP (Governance-Attributed Projects) info modal |

Nav links: **Bake**, **Governance** (+ Vote, Vaults sublinks for users with `lpVaults` feature flag)

### LP Vaults page (`/governance/lp-vaults`)

Allows users to lock LP tokens to gain governance voting power.

| Component | Description |
|---|---|
| `LPVotingPowerPage` | Main page layout |
| `SelectTransaction` | Choose lock/withdraw action |
| `VaultPanel` | LP vault display card |
| `VotingPowerPanel` | Voting power from locked tokens |
| `LPVaultTransactionModal` | Multi-step transaction modal |

**Lock flow**: `IncreaseAllowance` → `Lock` → `LockingTransaction`
**Withdraw flow**: `WithdrawTransaction`

> These pages should be designed in Figma following the standard card and modal specs above, then added to the Solidarity Fund Figma file (`B6pfKFiU3oVQRq7ACKcTmf`).
