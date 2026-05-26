# Bread Cooperative — Design System

This repository is the single source of truth for design standards across all Bread Cooperative apps — **Solidarity Fund**, **Stacks**, and **Safety Net**. It is structured to be used both by human designers/developers and by AI tools like Claude Code to generate accurate, on-brand UI designs in Figma.

---

## Who this is for

- **Designers** building screens in Figma for any Bread app
- **Developers** implementing UI from designs
- **AI tools** (Claude Code + Figma MCP) generating or editing designs programmatically

---

## Repo structure

```
bread-design-system/
├── README.md                  ← you are here
├── CLAUDE.md                  ← machine-readable rules for Claude Code
├── setup/
│   └── getting-started.md    ← how to set up Claude Code + Figma for Bread design work
├── design-system.md          ← master: foundations + shared components + golden rules
└── apps/
    ├── solidarity-fund.md    ← Solidarity Fund–specific design standards
    ├── stacks.md             ← Stacks–specific design standards
    └── safety-net.md         ← Safety Net design standards (TBD)
```

---

## Figma files

| File | Link | File key |
|---|---|---|
| **Bread Design System** | [Open in Figma](https://www.figma.com/design/OYtf96ROFhou9nHezG5SOD/Bread-Co-op-Design-System-V1.1) | `OYtf96ROFhou9nHezG5SOD` |
| **Solidarity Fund** | [Open in Figma](https://www.figma.com/design/B6pfKFiU3oVQRq7ACKcTmf/Bread-Solidarity-Fund) | `B6pfKFiU3oVQRq7ACKcTmf` |
| **Stacks** | [Open in Figma](https://www.figma.com/design/CsleaPTgZVQXwkYnfUnUSE/Bread-Stacks) | `CsleaPTgZVQXwkYnfUnUSE` |
| **Phosphor Icons** | [Open in Figma](https://www.figma.com/community/file/6chsKsbGWGpNhjynYv1XXZ) | `6chsKsbGWGpNhjynYv1XXZ` |

---

## Golden Rules (quick reference)

1. **Never build components from scratch** — always pull from the Bread Design System Figma file using `importComponentByKeyAsync`
2. **Never detach component instances** — adjust only through exposed component properties
3. **Use the right button per sub-app** — each app has its own button colour. See [`design-system.md`](design-system.md) → Golden Rule 3 for the full table with component keys
4. **Phosphor icons** — always import directly from the Phosphor community file (`6chsKsbGWGpNhjynYv1XXZ`), never via the Design System file
5. **Card/modal shells** — built ad-hoc per flow following the standard spec in [`design-system.md`](design-system.md)

---

## Using this with Claude Code

Claude Code can read these files automatically and use them to generate Figma designs that match the Bread design system precisely. See [`setup/getting-started.md`](setup/getting-started.md) for the full setup guide.

The [`CLAUDE.md`](CLAUDE.md) file in this repo is auto-read by Claude Code when you open the project — it contains the condensed critical rules and required tool configuration.

> ⚠️ Never commit your Figma MCP token to this repo. See [`CLAUDE.md`](CLAUDE.md) for token setup instructions.

---

## Keeping the design system docs up to date

**Whenever a new component is added to Figma, or an existing component is updated, the relevant `.md` file in this repo must be updated before the component is used in production designs.**

### What triggers an update

| Change in Figma | File to update |
|---|---|
| New component added to the DS file (`OYtf96ROFhou9nHezG5SOD`) | `design-system.md` — add to the relevant section with component key, set key, and variants |
| New Stacks-specific component or pattern | `apps/stacks.md` |
| New Solidarity Fund-specific component or pattern | `apps/solidarity-fund.md` |
| New Safety Net component or pattern | `apps/safety-net.md` |
| Button variant added or renamed | `design-system.md` → Section 2.1 + `CLAUDE.md` → button table |
| New nav bar variant or withdrawal module state | `design-system.md` → Section 3 |
| New color token or Figma paint style | `design-system.md` → Section 1.2 |
| New text style | `design-system.md` → Section 1.1 |
| Known gap resolved | `design-system.md` → Section 7 (remove from Known Gaps) |
| Naming issue fixed in Figma | `design-system.md` → Section 8 (remove from Naming Issues) |

### What to include when adding a component

For every new Figma component, record:
- **Component name** — exact name as it appears in Figma
- **DS Page** — which page it lives on (`1:7`, `1:10`, etc.)
- **Default variant key** — the key used with `importComponentByKeyAsync`
- **Component set key** — for reference (do not use for import)
- **Number of variants and their names**
- **Usage rule** — when to use this component vs. alternatives

### How to find component keys

Use Claude Code with the `figma-use` skill to query the DS file directly:

```
/figma-use
List all components on the Buttons page (1:7) of the Bread Design System file
(OYtf96ROFhou9nHezG5SOD) with their node IDs and component keys.
```
