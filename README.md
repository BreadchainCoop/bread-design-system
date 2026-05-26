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
