# Stacks — Design Standards

> Figma file: [Bread Stacks](https://www.figma.com/design/CsleaPTgZVQXwkYnfUnUSE/Bread-Stacks) · File key: `CsleaPTgZVQXwkYnfUnUSE`
> Reference pages audited: Prototype Stacks v1 (`1848:27624`), Main dashboard (`1:3`), Create Stacks group (`1:4`), My stacks group (`1:5`)
> For shared foundations and components see [`design-system.md`](../design-system.md)

---

## App identity

| Property | Value |
|---|---|
| Primary accent | `#1C5BB9` (Primary Blue) |
| Canvas background | `#F6F3EB` (Surface/Main — same across all Bread apps) |
| Page H1 colour | **`#1C5BB9` blue** — not Ink. Distinctive to Stacks. |
| Spinner/loader | Blue variant (`Spinner/loader blue`) |

> **Key difference from Solidarity Fund**: Stacks page titles and H1 headings are rendered in **Primary Blue `#1C5BB9`**, not Ink (`#1B201A`). This is the clearest visual signal that the user is in the Stacks app. Always apply this to page-level H1 text (e.g. "Your Stacks", "Summer trip 2026").

---

## Three card types — use the right one for the context

Stacks uses **three distinct card formats**. Using the wrong one breaks the design language.

### Type A — Dashboard grid card (stack list items)

Used on the main dashboard to represent individual stacks in a 2-column grid.

| Property | Value |
|---|---|
| Width | **376px** |
| Height | ~504px (content-driven) |
| Background | `#FFFFFF` (white) |
| Corner radius | 0px |
| Border | 1px `#F0EBE0` |
| Padding | 16px |
| Shadow | Drop Shadow – Regular (`2ed3af3426130cb0e794ea211833b876b4eec810`) |

**Anatomy (top to bottom):**
1. Stack name — H3 bold
2. ID badge — Caption grey (`stk-001`)
3. Status tag — see Status tags section
4. "Goal progress" label + percentage (Body/Bold right-aligned)
5. Progress bar — blue fill `#1C5BB9`
6. 4 metadata rows (Members · Token · BREAD/week · Goal) — Phosphor icon left per row
7. Primary CTA — full-width blue `Deposit X BREAD` — or green-text `Claim X BREAD`
8. Secondary link — full-width light-blue `View details`

### Type B — Centre-page action card (flows, creation, onboarding)

Used for multi-step flows: create stack, onboarding wizard, processing state. Sits centred on the page with **no backdrop dim**.

| Property | Value |
|---|---|
| Width | **620px** |
| Background | `#FFFFFF` (white) |
| Corner radius | 0px |
| Border | 1px `#F0EBE0` |
| Padding | 32px |
| Backdrop | **None** — no overlay |
| Shadow | Drop Shadow – Regular |

**Anatomy varies by step:**
- Top-right `Skip tutorial` link (blue) on onboarding cards
- Center Phosphor icon (blue, 40px) as visual anchor
- H2/H3 title centred
- Body text (2 lines)
- 5-step progress indicator (blue dash bars)
- Full-width Primary Button – Stacks

### Type C — Status popup modal (action confirmations, claim results)

Used for overlaid success/error/action dialogs (Claim BREAD success, deposit confirmation).

| Property | Value |
|---|---|
| Width | **568px** |
| Background | `#FDFAF3` (warm paper white) |
| Corner radius | 0px |
| Border | 1px `#F0EBE0` |
| Padding | 24px L/R · 16px T/B |
| Backdrop | Full-frame `#1B201A` at 40% opacity |
| Close button | Phosphor `X` top-right, `#EA5817` orange |

**Anatomy (claim success example):**
1. Header: title (H3) + Phosphor X close (orange, top-right)
2. Status icon: Phosphor `CheckCircle` Fill, 48px, `#32A800` green — centred
3. Status label: "Complete" — green, centred
4. Sub-label: "Successfully claimed!" — grey, centred
5. Warning banner (if applicable — see Warning banner section)
6. Full-width Primary Button – Stacks (blue)

> **Type C vs Solidarity Fund popup**: Same visual language but 568px wide (vs 563px) and uses blue Primary Button instead of orange.

---

## Component import rule — never build from scratch

> **Never draw or manually construct Stacks UI components.** Every button, nav bar, spinner, chip, and module has an existing component in the **Bread Design System file** (`OYtf96ROFhou9nHezG5SOD`). Always import via `importComponentByKeyAsync` so all variants, properties, and auto-layout are intact.
>
> The Stacks Figma prototype file (`CsleaPTgZVQXwkYnfUnUSE`) is **visual reference only** — never copy-paste raw frames from it into product designs.

---

## Stacks button variants — DS file keys

All imported from the DS Buttons page (`1:7`).

| Button | Use when | Default variant key | Component set key |
|---|---|---|---|
| **Primary Button – Stacks** | Main affirmative CTA (Deposit, Create, Next, Claim) | `35ecc4f4a48fdb031cee021718175c77e3ba79d2` | `4cdc58533f4a6f982d320ffd6e0022c5da9e61a3` |
| **Secondary Button – Stacks** | Secondary actions (View details, Back, Cancel) | `02f8c9900b9619fb16bd55a6256665cbd19fdaec` | `ed19120bb2828c8205c78c2922b43c61296dc070` |
| **Destructive Button** | Irreversible actions only (Leave group, Delete stack) | `24fba80501eae185f0f73b4a4382cc2495ab47fd` | `8e4fb6fdbd3e7bb7cec9b6215ddde2e752c4e148` |

All buttons are **56px tall**. Toggle `Icon left` ON + `Text` ON for Primary and Secondary. Destructive: text-only (no icon) is acceptable.

**Stacks spinner** (loading/processing states):

| Component | Default key | Set key |
|---|---|---|
| `Spinner/loader blue` | `d32910f9d5b9997bd34a5678100b69f8e9ebd7e5` | `94c492d051de06055a628b7732120b35c7cc1dd3` |

---

## Stacks navigation bar — DS file keys

All imported from the DS Navigation bar page (`1:10`).

| Component | Context | Default variant key | Set key |
|---|---|---|---|
| `Bread savings nav bar` | Full-page desktop designs | `f75074773f8db8c2b079948164be207bac8495ad` | `9ad55947b34b6d30266202c4d2d629ab8619b82c` |
| `web-navbar - stacks` | Simplified desktop variant | `65b5479de93bef827587d8e91ebe4371371a7388` | `7681659234d9d37e2943700c41fd9230917c3edf` |
| `Nav Stacks app bar Mobile` | Mobile app nav | — | `43f826e9043b2f10e0713b4d2a69ff7c836c0c0e` |
| `Mobile app nav bar – account (stacks)` | Mobile account nav | — | `6251169e23914e52df33f9f78f0f1c7e4342f7c4` |
| `Withdrawal module – Stacks` | Stacks withdrawal popup (4 states) | — | `536b4583a85b63be4869615a5f9bedaa3214f171` |

> Use `Bread savings nav bar` for full Stacks desktop screen designs — it includes the "BREAD Stacks ∨" logo + nav links + blue "Sign in →" button matching the Prototype Stacks v1 designs exactly.

---

## Warning banner pattern

| Property | Value |
|---|---|
| Background | `#FFF3E0` (amber tint — `#CE7F00` ~10% on white) |
| Left border | 3px solid `#CE7F00` (System/Orange) |
| Icon | Phosphor `Warning` 16px, `#CE7F00` |
| Title | Body/Bold, `#CE7F00` (e.g. `IMPORTANT: Missing a deposit retires your Stacks group`) |
| Body | Body/Regular, `#1B201A` — explanation text below title |
| Padding | 12px |
| Corner radius | 0px |

Appears both as a full-width page banner (stack detail page) and inline inside Type C popup cards.

---

## Status tags / badges

Status tags on stack grid cards show membership state and urgency.

| Tag | Text | Border colour | Text colour |
|---|---|---|---|
| Member | `Member` | `#32A800` green | `#32A800` |
| Payment due | `Payment due` | `#EA5817` orange | `#EA5817` |
| Group owner | `Group owner` | `#1C5BB9` blue | `#1C5BB9` |
| Pending invite | `Pending invite...` | `#808080` grey | `#808080` |

Build as a chip-style frame: 1px border, `border-radius: 0px`, 4px vertical / 8px horizontal padding, Caption/Bold text.

---

## Stack detail page layout

**Page header:**
- Warning banner full-width (if applicable)
- H1 stack name in `#1C5BB9` blue (Akzidenz Black)
- `← Return to dashboard` back link (Caption, blue)

**Two-column section:**
- Left: Deposit Status panel — days left, progress bar, green status chip, blue CTA
- Right: "Total stacked for you" panel — large H1 BREAD amount (Akzidenz Black) + token chip, `Claim` button (active) or `Awaiting start` (disabled)

**Stacks details section:**
- Large display: `$500.56` H1 Akzidenz Black (cents in smaller size) + BREAD token chip right-aligned
- 4 rows: Monthly deposit · Total rounds · Members deposit · Time left — Phosphor icon + bold value right-aligned

**Members section:**
- Member count header (Phosphor `Users` icon)
- Accordion rows: wallet address + expand/collapse — expanded shows next deposit, last deposit, total deposits, joined date
- Invite links: numbered list with URL field + blue `Copy` button

---

## Full component inventory — DS file keys

All components sourced from the Bread Design System file (`OYtf96ROFhou9nHezG5SOD`).

| Component | DS Page | Default variant key | Set key |
|---|---|---|---|
| `Primary Button – Stacks` | Buttons `1:7` | `35ecc4f4a48fdb031cee021718175c77e3ba79d2` | `4cdc58533f4a6f982d320ffd6e0022c5da9e61a3` |
| `Secondary Button – Stacks` | Buttons `1:7` | `02f8c9900b9619fb16bd55a6256665cbd19fdaec` | `ed19120bb2828c8205c78c2922b43c61296dc070` |
| `Destructive Button` | Buttons `1:7` | `24fba80501eae185f0f73b4a4382cc2495ab47fd` | `8e4fb6fdbd3e7bb7cec9b6215ddde2e752c4e148` |
| `Spinner/loader blue` | Buttons `1:7` | `d32910f9d5b9997bd34a5678100b69f8e9ebd7e5` | `94c492d051de06055a628b7732120b35c7cc1dd3` |
| `Bread savings nav bar` | Navigation bar `1:10` | `f75074773f8db8c2b079948164be207bac8495ad` | `9ad55947b34b6d30266202c4d2d629ab8619b82c` |
| `web-navbar - stacks` | Navigation bar `1:10` | `65b5479de93bef827587d8e91ebe4371371a7388` | `7681659234d9d37e2943700c41fd9230917c3edf` |
| `Nav Stacks app bar Mobile` | Navigation bar `1:10` | — | `43f826e9043b2f10e0713b4d2a69ff7c836c0c0e` |
| `Withdrawal module – Stacks` | Navigation bar `1:10` | — | `536b4583a85b63be4869615a5f9bedaa3214f171` |
| `Bread Stacks logo` | Logo `1:13` | — | `f01d8d788e9cdec597ed049e1261644d2cdd4c07` |
| `Bread stacks logo vertical` | Logo `1:13` | — | `cb47ed0829caae0730b1f4c94263edcdf637ed41` |
| `Regular Chip` | Chips `1:11` | — | `f438ffd396a367bda4f507d628197bf1cd6cc375` |
| `Small Chip` | Chips `1:11` | — | `e05b6a2b3717c63280811af148b0dc2b6a954826` |

**Phosphor icons used in Stacks UI** (import from Phosphor file `6chsKsbGWGpNhjynYv1XXZ`, Format=Stroke, Weight=Regular):

| Icon | Use in Stacks |
|---|---|
| `UsersThree` | Member count row |
| `HandCoins` | Deposit / claim actions |
| `ArrowUpRight` | External link / navigation |
| `Database` | Total deposit rounds |
| `Coins` | Token / BREAD amount display |
| `Coin` | Monthly deposit row |
| `Calendar` | Deposit frequency |
| `CalendarDots` | Time left / date |
| `Warning` | Warning banner icon |
| `ArrowsClockwise` | Processing / syncing state |
| `SlidersHorizontal` | Filter |
| `Copy` | Copy address / invite link |
| `SealCheck` | Stack creation success (use Fill weight) |
| `CheckCircle` | Claim success (use Fill weight) |
| `Layout` | Overview / dashboard |
| `EnvelopeOpen` | Invite sent |
| `HourglassSimpleHigh` | Pending state |
| `NotePencil` | Edit action |
| `CaretDown` | Accordion expand |
| `CaretCircleDown` | Claim / payout action |
| `HandFist` | Community / solidarity action |
