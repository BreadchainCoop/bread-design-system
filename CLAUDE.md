# Bread Cooperative — Claude Code Instructions

This file is automatically read by Claude Code when working in this project. It contains the critical rules and tool requirements for generating accurate Bread Co-op UI designs in Figma.

---

## Required tools & skills

Before doing any design work, ensure these are configured:

### 1. Figma connector (MCP plugin)

The Figma connector enables the `use_figma` tool — without it, no Figma writes are possible.

**Setup:**
1. Open Claude Code settings → Connectors
2. Add the Figma connector and authenticate with your Figma account
3. Your personal Figma MCP token goes here — see your Claude Code settings

> ⚠️ **Never paste your Figma MCP token into this file or commit it to the repo.**
> Each team member configures their own token locally via Claude Code settings.
> Token placeholder for reference only: `INSERT YOUR FIGMA MCP TOKEN IN CLAUDE CODE SETTINGS`

### 2. Required skills — load at the start of every design session

Type these slash commands in Claude Code chat before starting:

| Skill | Command | When to use |
|---|---|---|
| **figma-use** | `/figma-use` | MANDATORY before every `use_figma` call — always load this first |
| **figma-generate-design** | `/figma-generate-design` | Building a full page, screen, or multi-section layout in Figma |
| **figma-generate-library** | `/figma-generate-library` | Creating or updating design system tokens, variables, or components |

> `/figma-use` is not optional — skipping it causes common, hard-to-debug failures.

---

## Figma file keys

Always use these exact keys. Never guess or look up file keys from URLs.

| File | Key |
|---|---|
| Bread Design System (source of all components) | `OYtf96ROFhou9nHezG5SOD` |
| Solidarity Fund | `B6pfKFiU3oVQRq7ACKcTmf` |
| Stacks | `CsleaPTgZVQXwkYnfUnUSE` |
| Phosphor Icons (community file) | `6chsKsbGWGpNhjynYv1XXZ` |

---

## Critical rules — always follow

### Components — never build from scratch
Always import components from the **Bread Design System file** (`OYtf96ROFhou9nHezG5SOD`) using `importComponentByKeyAsync`. Never draw, copy pixels, or manually construct a component that already exists in the DS file.

Use the **Default variant key** for import — never the component set key.

```js
// Correct
const btn = await figma.importComponentByKeyAsync('35ecc4f4a48fdb031cee021718175c77e3ba79d2');

// Wrong — component set key will throw "Component not found"
const btn = await figma.importComponentByKeyAsync('4cdc58533f4a6f982d320ffd6e0022c5da9e61a3');
```

### Which button to use per sub-app

| Context | Button | Default variant key | Set key |
|---|---|---|---|
| Solidarity Fund — primary | Primary Button (Solidarity Fund) | `5d909915f725178fbf3b3c3691780cc51f962f6f` | `53d3e2d775f0fcb3ef35e6e37c396a62856014c8` |
| Solidarity Fund — secondary | Secondary Button (Solidarity Fund) | `8d247d9333b45030a05b7f788e0dcfc9257426fb` | `c69bba8737a3fd7e00defd3a4f24ca6376a2130a` |
| Stacks — primary | Primary Button – Stacks | `35ecc4f4a48fdb031cee021718175c77e3ba79d2` | `4cdc58533f4a6f982d320ffd6e0022c5da9e61a3` |
| Stacks — secondary | Secondary Button – Stacks | `02f8c9900b9619fb16bd55a6256665cbd19fdaec` | `ed19120bb2828c8205c78c2922b43c61296dc070` |
| Stacks — destructive (irreversible only) | Destructive Button | `24fba80501eae185f0f73b4a4382cc2495ab47fd` | `8e4fb6fdbd3e7bb7cec9b6215ddde2e752c4e148` |
| Safety Net — primary | Primary Button – Safety Net | `3fcaf9fdc170e756794db84f93e41c8fe68ba899` | `ee26f6412e01bf2d2042a03618224483f407318c` |
| Safety Net — secondary | Secondary Button – Safety Net | `29a97fdb5777969f94809edc15e7877c0122fb34` | `6bb601e7ac1a8a11ae82d8f83a9fc4655727b723` |

Always toggle `Icon left` ON and `Text` ON after placing any button.

### Phosphor icons
Always import icons directly from the Phosphor community file (`6chsKsbGWGpNhjynYv1XXZ`) — never via the Design System file. See `design-system.md` → Section 1.6 for the full import pattern and common icon keys.

### Product files are reference only
The Solidarity Fund (`B6pfKFiU3oVQRq7ACKcTmf`) and Stacks (`CsleaPTgZVQXwkYnfUnUSE`) Figma files are **visual reference only**. Never copy-paste raw frames from them into new designs — always import from the DS file.

---

## Keeping docs in sync with Figma — mandatory rule

> **Whenever a new component is added to Figma or an existing one changes, the relevant `.md` file in this repo must be updated to reflect it.**
> AI tools rely entirely on this documentation to generate accurate designs. Stale docs = inaccurate AI output.

| What changed in Figma | Update this file |
|---|---|
| New shared component in DS file | `design-system.md` — add name, DS page, default variant key, set key, variants |
| New or updated Stacks component/pattern | `apps/stacks.md` |
| New or updated Solidarity Fund pattern | `apps/solidarity-fund.md` |
| New or updated Safety Net component | `apps/safety-net.md` |
| Button variant added or key changed | `design-system.md` Section 2.1 **and** `CLAUDE.md` button table |
| New color, text style, or effect style | `design-system.md` Section 1 |
| Known gap resolved | Remove from `design-system.md` Section 7 |

**To find component keys**, run in Claude Code:
```
/figma-use
List all components on page [page name] of file OYtf96ROFhou9nHezG5SOD with their keys.
```

---

## Full documentation

| Document | Contents |
|---|---|
| [`design-system.md`](design-system.md) | Foundations, all shared components, golden rules |
| [`apps/solidarity-fund.md`](apps/solidarity-fund.md) | Solidarity Fund–specific design standards |
| [`apps/stacks.md`](apps/stacks.md) | Stacks–specific design standards |
| [`apps/safety-net.md`](apps/safety-net.md) | Safety Net design standards (TBD) |
| [`setup/getting-started.md`](setup/getting-started.md) | How to set up Claude Code + Figma for Bread design work |
