# Getting Started — AI-Assisted Design for Bread Cooperative

This guide walks you through setting up **Claude Code** with the **Figma connector** so you can generate accurate Bread Co-op designs in Figma using the design system — without building anything from scratch.

---

## What you'll need

- **Claude Code** (the AI coding/design assistant) — [claude.ai/code](https://claude.ai/code)
- A **Figma account** with edit access to the Bread Co-op Figma files
- This repo cloned locally

---

## Step 1 — Install Claude Code

Claude Code is a command-line AI assistant. Install it by following the official guide at [claude.ai/code](https://claude.ai/code).

Once installed, open your terminal and verify it works:
```bash
claude --version
```

---

## Step 2 — Connect the Figma connector

The Figma connector is what lets Claude Code write directly to your Figma files — creating frames, importing components, setting properties — all programmatically.

**To connect:**
1. Open Claude Code in your terminal: `claude`
2. Go to **Settings → Connectors**
3. Find **Figma** and click **Add**
4. Follow the authentication flow — you'll be asked to log in to Figma and grant access
5. Once connected, Claude Code will have access to the `use_figma` tool

> ⚠️ **Your Figma token is personal — never share it or commit it to the repo.**
> It lives only in your local Claude Code settings.

---

## Step 3 — Clone this repo and open the project

```bash
git clone https://github.com/bread-cooperative/bread-design-system.git
cd bread-design-system
claude
```

When Claude Code starts inside the `bread-design-system` folder, it automatically reads `CLAUDE.md` — this loads all the Bread design system rules, Figma file keys, and critical instructions into the AI's context. You don't need to paste anything manually.

---

## Step 4 — Load the required skills

Before starting any design task, type these commands in the Claude Code chat:

```
/figma-use
```
> **Always load this first.** It's mandatory before any Figma write operation. Skipping it causes silent failures.

```
/figma-generate-design
```
> Load this when building a full page, screen, or multi-section layout in Figma from a description or code.

```
/figma-generate-library
```
> Load this when creating or updating design system tokens, variables, or components in the Figma DS file.

Each skill teaches Claude Code *how* to work with Figma correctly — they complement the `CLAUDE.md` rules, which tell it *what* to build.

---

## Step 5 — Start designing

Once skills are loaded, describe what you want to build. Be specific about which app and which Figma file.

### Example prompts

**Build a Stacks dashboard screen:**
```
Build the Stacks dashboard in the Bread Stacks Figma file (CsleaPTgZVQXwkYnfUnUSE).
Use the design standards in apps/stacks.md — import all components from the DS file.
```

**Add a deposit card to Solidarity Fund:**
```
Add a new centered deposit card to the Solidarity Fund Figma file (B6pfKFiU3oVQRq7ACKcTmf)
following the card spec in design-system.md Section 5. Use the Primary Button (Solidarity Fund).
```

**Create a Stacks detail page:**
```
Create a Stacks group detail page for a stack called "Summer Trip 2026" in the Stacks Figma file.
Follow the layout in apps/stacks.md section 10.8. Import all components from the DS file.
```

---

## Tips for best results

- **Always name the app** — say "Solidarity Fund", "Stacks", or "Safety Net" so Claude uses the right components and colours
- **Always name the Figma file** to write to (include the file key if possible)
- **Reference the design doc** — e.g. "follow the card spec in design-system.md Section 5" keeps Claude precise
- **Work incrementally** — ask Claude to build one section at a time and verify with a screenshot before continuing
- **If something looks wrong**, ask Claude to take a screenshot (`get_screenshot`) and compare against the design doc

---

## Figma file keys (quick reference)

| File | Key |
|---|---|
| Bread Design System | `OYtf96ROFhou9nHezG5SOD` |
| Solidarity Fund | `B6pfKFiU3oVQRq7ACKcTmf` |
| Stacks | `CsleaPTgZVQXwkYnfUnUSE` |
| Phosphor Icons | `6chsKsbGWGpNhjynYv1XXZ` |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `use_figma` tool not available | Check that the Figma connector is connected in Claude Code settings |
| Components look wrong / detached | Make sure `/figma-use` skill was loaded; ensure you're using the Default variant key, not the set key |
| Icons not importing | Import Phosphor icons from file `6chsKsbGWGpNhjynYv1XXZ` directly — not from the DS file |
| Claude builds components from scratch | Remind it: "Import from the DS file (`OYtf96ROFhou9nHezG5SOD`) using `importComponentByKeyAsync`" |
