# Bread Cooperative — Design System

> **Master reference** for shared foundations, components, and golden rules that apply across all Bread apps (Solidarity Fund, Stacks, Safety Net).
> For app-specific design standards see [`apps/`](apps/).

> Source: [Figma — Bread Co-op Design System V1.1](https://www.figma.com/design/OYtf96ROFhou9nHezG5SOD/Bread-Co-op-Design-System-V1.1)
> File key: `OYtf96ROFhou9nHezG5SOD`
> Status: In progress / evolving — last audited 2026-04-23 via Plugin API

---

## File Structure (30 Pages)

The Figma file is organized into 4 sections plus welcome pages. Section-header pages (marked with emoji) contain no components.

| Page Name | Page ID | Type |
|---|---|---|
| START HERE 🐣 | `0:1` | Welcome |
| Overview | `1:2` | Welcome |
| FOUNDATIONS🌞 | `2:2` | Section divider — no content |
| Grid | `1:14` | Foundation |
| Typeface/typography | `1:4` | Foundation |
| Colors | `1:5` | Foundation |
| Logo | `1:13` | Foundation |
| Social icons | `1:18` | Foundation |
| Iconography | `1:8` | Foundation |
| Effects | `1:6` | Foundation |
| CLICKABLE ELEMENTS 🌟 | `2:3` | Section divider — no content |
| Buttons | `1:7` | Component |
| Chips | `1:11` | Component |
| Tool tip [Complete] | `1:15` | Component |
| Toasters [complete] | `1:16` | Component |
| Banners [not complete] | `1:17` | Component — **EMPTY, not started** |
| NAVIGATION ELEMENTS 🪐 | `2:4` | Section divider — no content |
| Navigation bar | `1:10` | Component |
| Footer | `1:9` | Component |
| DEPOSIT ELEMENTS💸 | `2:5` | Section divider — no content |
| Tokens | `1:12` | Component |
| Swap module | `2:6` | Component |
| Deposit UI | `774:3984` | Component — deposit flow mockups |

---

## How to Use This System — Golden Rules

These rules apply to every design task in the Bread ecosystem. Read before touching any Figma file.

### 1. Always pull components from their source page — never build from scratch

If a design asset has a dedicated component page with variants in the design system, **always use an instance of that component**. Do not draw, copy pixels, or construct it manually.

**Components that must always be pulled from their source page:**

| Component | Figma Page | Page ID |
|---|---|---|
| Buttons (all sizes, all states) | Buttons | `1:7` |
| Chips | Chips | `1:11` |
| Tooltips | Tool tip | `1:15` |
| Toasters | Toasters | `1:16` |
| Banners | Banners | `1:17` |
| Navigation bar | Navigation bar | `1:10` |
| Footer | Footer | `1:9` |
| Swap module | Swap module | `2:6` |

> **The rule**: If a page exists for it with variant components, you use the component. No exceptions.

### 2. Correct component workflow — always instance, never detach

1. Navigate to the component's source page in the design system file
2. Copy the component instance (or insert it from the **Assets panel**)
3. Paste into your frame
4. Adjust **only through the component's exposed properties** (text label, icon toggle, variant state)
5. **Never detach** the instance from its main component

Acceptable adjustments **without detaching**:
- ✅ Label / text content
- ✅ Toggle icon left / icon right via component properties
- ✅ Resize width to fill a container
- ✅ Swap the icon via instance swap (component property)
- ✅ Change the active variant state (Default → Hover → Pressed → Disabled)
- ❌ Do not change fill colors, shadows, padding, or typography — those are locked to the component

### 3. Which button to use

> **Hard rule — screenshot to Figma**: Whenever a primary button is identified in a reference screenshot, always replace it with the Bread Design System Primary Button component (`importComponentByKeyAsync`). Never use a custom-drawn frame styled to look like the button. Adapt dimensions to fit the UI (resize the instance as needed), then update the label text and configure properties.

| Context | Button type | Default variant key | Component set key |
|---|---|---|---|
| Solidarity Fund — primary CTA | **Primary Button (Solidarity Fund)** | `5d909915f725178fbf3b3c3691780cc51f962f6f` (node `304:3321`) | `53d3e2d775f0fcb3ef35e6e37c396a62856014c8` |
| Solidarity Fund — secondary action | **Secondary Button (Solidarity Fund)** | `8d247d9333b45030a05b7f788e0dcfc9257426fb` (node `304:3368`) | `c69bba8737a3fd7e00defd3a4f24ca6376a2130a` |
| Stacks — primary CTA | **Primary Button – Stacks** | `35ecc4f4a48fdb031cee021718175c77e3ba79d2` (node `309:1085`) | `4cdc58533f4a6f982d320ffd6e0022c5da9e61a3` |
| Stacks — secondary action (View details, Back, Cancel) | **Secondary Button – Stacks** | `02f8c9900b9619fb16bd55a6256665cbd19fdaec` (node `309:1098`) | `ed19120bb2828c8205c78c2922b43c61296dc070` |
| Stacks — irreversible action only (Leave group, Delete) | **Destructive Button** | `24fba80501eae185f0f73b4a4382cc2495ab47fd` (node `307:3413`) | `8e4fb6fdbd3e7bb7cec9b6215ddde2e752c4e148` |
| Safety Net — primary CTA | **Primary Button – Safety Net** | `3fcaf9fdc170e756794db84f93e41c8fe68ba899` (node `314:950`) | `ee26f6412e01bf2d2042a03618224483f407318c` |
| Safety Net — secondary action | **Secondary Button – Safety Net** | `29a97fdb5777969f94809edc15e7877c0122fb34` (node `314:963`) | `6bb601e7ac1a8a11ae82d8f83a9fc4655727b723` |

> **Why different buttons per sub-app**: Each sub-app uses a distinct button color so users can visually distinguish which product they are in at a glance.

> ⚠️ **Component set keys vs. variant keys**: Always pass the **Default variant key** to `importComponentByKeyAsync` — not the component set key. The set key is for reference only and will throw "Component not found" if used for import.

> ⚠️ **Stacks Destructive Button**: Use only for truly irreversible actions (leave group, delete stack). Never use for "Cancel" or "Go back" — those use **Secondary Button – Stacks**.

**Always toggle ON when placing any primary or secondary button:**
- `Icon left` — ON (unless the design specifically calls for text-only, e.g. a simple "Send" action)
- `Text` — ON
- `Icon right` — OFF (unless the design specifically calls for it)
- `Show loading spinner` — OFF (only ON during loading states)

### 4. Phosphor Icons — always go directly to the community file

Phosphor is connected as a shared library inside the design system file, but it is **not re-exported** to product files (Solidarity Fund, Stacks, etc.). `importComponentByKeyAsync` with DS-file icon keys will fail in product files.

**Always import icons directly from the Phosphor community file `6chsKsbGWGpNhjynYv1XXZ`** — do not attempt to import via the design system file or the Assets panel shared library path. See Section 1.6 for the full import pattern, icon keys, and color rules.

### 5. Card / modal shells — build ad-hoc, follow the standard

Cards are not a shared component — they are built fresh per flow. Always follow this spec, taken from the reference deposit card (`node 1561:166`, Deposit UI page):

| Property | Value |
|---|---|
| Width | **563px** (desktop popup) |
| Background | `#FDFAF3` (Surface/Paper 0 — warm white) |
| Corner radius | **0px** — square edges always |
| Border | 1px inside, `#F0EBE0` (Surface/Paper 1) |
| Padding | 24px left / right · 16px top / bottom |
| Layout | Vertical auto-layout, 10px item gap |
| Backdrop | Full-frame `#1B201A` rectangle at 40% opacity |
| Canvas background | `#F6F3EB` (Surface/Main) |

> Reference: [Deposit card node 1561:166](https://www.figma.com/design/OYtf96ROFhou9nHezG5SOD/Bread-Co-op-Design-System-V1.1?node-id=1561-166)

### 6. App-specific design files

Additional components and screen patterns live in the per-product Figma files. Check these before designing product-specific screens:

| Product | Figma File | Node |
|---|---|---|
| Solidarity Fund | [Bread Solidarity Fund](https://www.figma.com/design/B6pfKFiU3oVQRq7ACKcTmf/Bread-Solidarity-Fund?node-id=1-4) | `1:4` |
| Stacks | [Bread Stacks](https://www.figma.com/design/CsleaPTgZVQXwkYnfUnUSE/Bread-Stacks?node-id=546-20242) | `546:20242` |

> When working on a Solidarity Fund or Stacks screen, check the app-specific file first for existing patterns before building anything new.

---

## 1. Foundations

### 1.1 Typography

**Confirmed via `getLocalTextStylesAsync()` Plugin API (Figma) and `bread-ui-kit/theme.css` (production web).**

> ⚠️ **Critical correction from previous docs**: H1 and H2 use **Akzidenz-Grotesk Next** (not Univers). H3, Body, and Caption use **Univers** (not Akzidenz). The role of the two typefaces was previously documented in reverse.

> ⚠️ **Web implementation note**: The live app uses custom **Pogaca** font files (`PogacaDisplayBlack`, `PogacaDisplayBold`, `PogacaBodyRegular`, `PogacaBodyBold`) served via `@breadcoop/ui`. These are exposed as `"Bread Display"` and `"Bread Body"` CSS font families. Akzidenz-Grotesk Next and Univers are used in the **Figma design file only** — likely due to web licensing. Treat both as the same typographic role.

#### Figma Type Scale (text style keys)

| Style Name | Style Key | Family | Weight | Size | Line Height | Letter Spacing |
|---|---|---|---|---|---|---|
| Header/1 | `5d0b796e023a8c78b06abefc76ac10c3fac56e71` | Akzidenz-Grotesk Next | Black | 80px | 63px | -3% |
| Header/2 | `57a245d2d18767d1655ac5679c8122b2cfdb8593` | Akzidenz-Grotesk Next | Black | 48px | 48px | -2% |
| Header/3 | `2f52b75c87fe75cff62793b99d5c304e8e0f4bda` | Univers | Bold | 24px | 100% | 0% |
| Body/Regular | `88222196de0398ac01da61c7782ceeceae637b24` | Univers | Regular | 16px | 150% | 0% |
| Body/Bold | `bafe4306953181b92322a4f3b1d9ce4ac1977a32` | Univers | Bold | 16px | 150% | 0% |
| Caption/Regular | `5a7bc9b9cfc06c4eaf8c543d3fa372013feed6fb` | Univers | Regular | 12px | ~140% | 0% |
| Caption/Bold | `49fd4d36846d4bdbeed8404fa2b2b9d7723e7894` | Univers | Bold | 12px | ~140% | 0% |
| Header/Tablet H1 | `dc748f5a6986a0c12508d35e244be4f89a0bc60a` | Akzidenz-Grotesk Next | Black | 64px | 56px | -3% |
| Header/Tablet H2 | `70532be37eb09b9783b8f2b1549b8b2bcb7bb9de` | Akzidenz-Grotesk Next | Black | 40px | 36px | -2% |
| Header/Mobile H1 | `c3cb5aa426665d5c4d5e60aba17856f389bd3ab0` | Akzidenz-Grotesk Next | Black | 48px | 36px | -3% |
| Header/Mobile H2 | `b11106fa8280869e20ecc8620f035818cb2e9814` | Akzidenz-Grotesk Next | Black | 24px | 24px | -2% |

**Known gap**: No Mobile H3 or mobile Caption style defined. Style count: 11 (mobile heading scale stops at H2).

#### Web Type Scale (from `@breadcoop/ui` — `theme.css`)

These CSS classes are applied via React typography components (`Heading1`–`Heading5`, `Body`, `Caption`).

| CSS Class | React Component | Font Family | Weight | Base Size | Responsive Sizes | Notes |
|---|---|---|---|---|---|---|
| `.text-h1` | `<Heading1>` | Bread Display (Pogaca Display) | 900 | 3rem / 48px | md: 96px, xl: 7rem / 112px | uppercase, tracking-tight |
| `.text-h2` | `<Heading2>` | Bread Display | 900 | 3rem / 48px | xl: 80px | tracking-tighter |
| `.text-h3` | `<Heading3>` | Bread Display | 900 | 1.5rem / 24px | md: 2.5rem, xl: 3rem / 48px | tracking-tight |
| `.text-h4` | `<Heading4>` | Bread Body (Pogaca Body) | 700 | 24px | xl: 32px | — |
| `.text-h5` | `<Heading5>` | Bread Body | 400 | 1rem / 16px | xl: 1.5rem / 24px | — |
| `.text-body` | `<Body>` | Bread Body | 400 | 1rem / 16px | — | — |
| `.text-caption` | `<Caption>` | Bread Body | 400 | 0.7rem / ~11px | — | — |

**`<Body bold>` shorthand**: Applies `.text-body-bold` (`font-breadBody text-base font-[700]`) — use for emphasis.

#### Usage Rules
- **Bread Display / Akzidenz-Grotesk Next Black** — H1, H2, H3 (display). H1/H2 uppercase with tight tracking. Figma H1=80px, Figma H2=48px; web H1/H2/H3 are responsive.
- **Bread Body / Univers** — H4, H5, Body, Caption. Normal letter-spacing. Use for all UI text, labels, and supporting copy.

---

### 1.2 Colors

**Confirmed via `getLocalPaintStylesAsync()` Plugin API (Figma) and `bread-ui-kit/tailwind-preset.js` + `theme.css` (production web).**

> ⚠️ **Primary Orange discrepancy**: Figma Plugin API audit gives `#EA5817`. The production codebase (`@breadcoop/ui`) uses `#ea6023`. **The code has NOT been updated to the corrected value.** Treat `#ea6023` as the current live color until the code is updated.

> ⚠️ **Jade scale discrepancy**: `jade-0` and `jade-1` in the code are blue-grey tones that do not match the Figma teal/jade values. See "Known Gaps" section.

#### CSS Token Names (Tailwind — `@breadcoop/ui`)

The code exposes these as Tailwind color utilities (e.g. `bg-primary-orange`, `text-surface-ink`):

| CSS Token | Figma Style Name | Code Hex | Figma Hex | Match? |
|---|---|---|---|---|
| `primary-orange` | Primary/Core Orange | `#ea6023` | `#EA5817` | ⚠️ Mismatch — code not updated |
| `primary-jade` | Primary/Core Jade | `#286b63` | `#286B63` | ✅ |
| `primary-blue` | Primary/Core Blue | `#1c5bb9` | `#1C5BB9` | ✅ |
| `orange-0` | Core Orange/0 | `#ffc080` | `#FFC080` | ✅ |
| `orange-1` | Core Orange/1 | `#d14a0f` | `#D14A0F` | ✅ |
| `orange-2` | Core Orange/2 | `#b83c08` | `#B83C08` | ✅ |
| `jade-0` | Core Jade/0 | `#9cacc6` | `#CBE9E6` | ❌ Code is blue-grey, Figma is light teal |
| `jade-1` | Core Jade/1 | `#72849d` | `#60A29A` | ❌ Code is blue-grey, Figma is mid teal |
| `jade-2` | Core Jade/2 | `#134a44` | `#134A44` | ✅ |
| `blue-0` | Core Blue/0 | `#a8c3ea` | `#A8C3EA` | ✅ |
| `blue-1` | Core Blue/1 | `#588ddb` | `#588CDB` | ✅ |
| `blue-2` | Core Blue/2 | `#1b4a90` | `#1B4A90` | ✅ |
| `paper-main` | Surface/Main | `#f6f3eb` | `#F6F3EB` | ✅ |
| `paper-0` | Surface/Paper 0 | `#fdfcf9` | `#FDFCF9` | ✅ |
| `paper-1` | Surface/Paper 1 | `#f0ebe0` | `#F0EBE0` | ✅ |
| `paper-2` | Surface/Paper 2 | `#eae2d6` | `#EAE2D6` | ✅ |
| `surface-ink` | Neutral/Ink | `#1b201a` | `#1B201A` | ✅ |
| `surface-grey` | Neutral/Grey | `#808080` | `#808080` | ✅ |
| `surface-grey-2` | Neutral/Grey1 | `#595959` | `#595959` | ✅ |
| `surface-brown` | Neutral/Brown 0 | `#513c35` | `#513C35` | ✅ |
| `surface-brown-1` | Neutral/Brown 1 | `#301f18` | `#301F18` | ✅ |
| `system-green` | System/Green | `#32a800` | `#32A800` | ✅ |
| `system-red` | System/Red | `#df0b00` | `#DF0B00` | ✅ |
| `system-warning` | System/Orange | `#ce7f00` | `#CE7F00` | ✅ |

#### Additional Code-Only Color Tokens (not in Figma)

| CSS Token | Hex | Usage |
|---|---|---|
| `red-0` | `#f7cac2` | Burn button background (light red tint) |
| `red-1` | `#f4b8ad` | Burn button hover background |
| `red-main` | `#df0b00` | Burn button text (same as `system-red`) |
| `text-standard` | `#171414` | Near-black for standard text |
| `white` | `#ffffff` | Pure white |
| `black` | `#000000` | Pure black |

#### Primary Palette (Figma keys)

| Figma Style Name | Style Key | Hex |
|---|---|---|
| Primary/Core Orange | `259b497fe4733d38ad810f71818989bd6b7da6b0` | `#EA5817` |
| Primary/Core Jade | `6c558f4e3659e9b40a378629457fefecedf12b72` | `#286B63` |
| Primary/Core Blue | `754adeeea2eccfa5ebf198d3f683008c018178ba` | `#1C5BB9` |

#### Orange Scale (Light → Dark)

| Figma Style Name | Style Key | Hex | Usage |
|---|---|---|---|
| Core Orange/0 | `c881043a3d2635cf49739caaad0c58c5b59a763f` | `#FFC080` | Lightest tint |
| Core Orange/1 | `6378fef2dee93f4814a85aa46a3de0eb57eebdf5` | `#D14A0F` | Dark variant |
| Core Orange/2 | `fcae1136782accae78b648a10478439001229e54` | `#B83C08` | Darkest |

#### Jade Scale (Light → Dark)

| Figma Style Name | Style Key | Figma Hex | Code Hex |
|---|---|---|---|
| Core Jade/0 | `39fbe3f663869670237ec6a1247ffe7bb3a0861f` | `#CBE9E6` | `#9cacc6` ⚠️ |
| Core Jade/1 | `e6ef3bbb02a91623bdca70b1849d866412d32907` | `#60A29A` | `#72849d` ⚠️ |
| Core Jade/2 | `4f102c20bca8295b6efe1e66de76806e5eeab384` | `#134A44` | `#134a44` ✅ |

#### Blue Scale (Light → Dark)

| Figma Style Name | Style Key | Hex |
|---|---|---|
| Core Blue/0 | `52c809883d7d782d698f4df962fc183d501afb49` | `#A8C3EA` |
| Core Blue/1 | `c124c2b4d77fc428bfd9ef9eb9c15e75f58dddf7` | `#588CDB` |
| Core Blue/2 | `163741981ed9d05fe8a847308081a33c5f1ff01e` | `#1B4A90` |

#### Neutral / Surface Palette

| Figma Style Name | Style Key | Hex | Usage |
|---|---|---|---|
| Neutral/Ink | `795bd3ab6eb76699a8be22459c4544a14117fa4f` | `#1B201A` | Primary text, near-black |
| Neutral/Brown 0 | `7e287466a3d9ac6f61362f660b799a73312c7c85` | `#513C35` | Warm dark brown |
| Neutral/Brown 1 | `e194e494581d5b65acfdf973bfc83f154ca8ab72` | `#301F18` | Deep brown |
| Neutral/Grey | `a3764dfa312982e4d204146eee478ea62d67b4b4` | `#808080` | Mid grey |
| Neutral/Grey1 | `dddec626a2554891ea0f44108b0b0b76247007b1` | `#595959` | Dark grey |

#### Surface / Paper Palette (Backgrounds)

| Figma Style Name | Style Key | Hex | Usage |
|---|---|---|---|
| Surface/Main | `7fc0436dcebd96208573f74a1715494e5cc89dbb` | `#F6F3EB` | Primary background — warm cream |
| Surface/Paper 0 | `ffde9f1553598b37c4726fea875ce89ed00df328` | `#FDFCF9` | Lightest paper tint |
| Surface/Paper 1 | `5458a22289f0c8522fa277d46dc38f76ce112590` | `#F0EBE0` | Medium paper tint |
| Surface/Paper 2 | `f50efc8cff6ad0198f1e801b11fd509eb5161c48` | `#EAE2D6` | Darker paper / card bg |

#### System / Status Colors

| Figma Style Name | Style Key | Hex | Usage |
|---|---|---|---|
| System/Green | `8fb38b8a06bd7c5d18f9994c1bf25361d5d8d1fe` | `#32A800` | Success states |
| System/Red | `03313eb8d8c8b3a95937a9c8b2bccc2f1f09dc92` | `#DF0B00` | Error / destructive |
| System/Orange | `4b21dbda0d9033362f118ae1ed02488f3a7a0407` | `#CE7F00` | Warning states |

---

### 1.3 Effects

**Confirmed via `getLocalEffectStylesAsync()` Plugin API. All drop shadows use the Ink color (`#1B201A`, y-offset 4px).**

| Effect Name | Style Key | Type | Blur Radius | Spread | Opacity |
|---|---|---|---|---|---|
| Drop Shadow - light | `e75b8e9bc734f4b9d04d3090cac9215ab8bbdf43` | DROP_SHADOW | 8px | 0 | 6% |
| Drop Shadow - Regular | `2ed3af3426130cb0e794ea211833b876b4eec810` | DROP_SHADOW | 12px | 0 | 15% |
| Drop Shadow Heavy | `2facba3a66bc6428019f2070ab4437972af39a32` | DROP_SHADOW | 15px | 0 | 25% |
| Background blur - Regular | `aab2a70908bf1dbe3a99922b598daa5d75985305` | BACKGROUND_BLUR | 6.83px | — | — |
| Background blur - Heavy | `038014a2f17a6fd371d78f2f5a731a73543c32a8` | BACKGROUND_BLUR | 17.3px | — | — |

---

### 1.4 Grid

**Confirmed via `layoutGrids` property from Plugin API.**

| Breakpoint | Frame Width | Columns | Gutter | Padding / Offset | Baseline Grid |
|---|---|---|---|---|---|
| Desktop | 1280px | 12 | 24px | Centered | 8px rows |
| Tablet | 834px | 8 | 24px | 32px sides | 8px rows |
| Mobile | 375px | 4 | 16px | 16px sides | 8px rows (56px top offset for nav) |

---

### 1.5 Logo

**26 component sets on the Logo page.** The system uses two logo shape styles — **Smooth** (geometric) and **Organic** (hand-drawn) — across multiple color treatments and sizes.

#### Logo Shape Styles
- **Smooth** — Clean geometric logomark
- **Organic** — Textured/hand-drawn logomark

#### Color Treatments
- White filled / White stroke
- Orange filled / Orange stroke
- Black filled / Black stroke
- Turquoise/Green filled (Jade)

#### Size Variants
Sizes available: **16, 24, 32, 40, 48, 56, 64, 72** (in px)

#### Logo + Wordmark Combos
Available as horizontal and vertical lockups in 3 sizes (24, 32, 40):
- Organic – White – Logo + text
- Smooth – White – Logo + text
- Smooth – White – Logo vertical
- Organic – Orange – Logo + text
- Smooth – Orange – Logo + text
- Smooth – Orange – Logo vertical

#### Sub-brand Logos (4 variants each: Default, Variant2, Variant3, Variant4)

> ⚠️ Naming issue: sub-brand logo variants use generic "Default, Variant2, Variant3, Variant4" — color/mode is not documented in the variant names.

| Component | Set ID | Key |
|---|---|---|
| Bread Stacks logo | `50:441` | `f01d8d788e9cdec597ed049e1261644d2cdd4c07` |
| Bread Stacks logo vertical | `50:600` | `cb47ed0829caae0730b1f4c94263edcdf637ed41` |
| Bread solidarity fund logo | `63:235` | `86832865c835c87029f3dd44cd359dd4f79ce8d6` |
| Bread solidarity fund logo vertical | `63:256` | `f2ed0e4e103bee42c1140aaf813c18aa7bae67af` |
| Bread Safety Net logo | `50:502` | `c21d820aebd0eb5ecfd2b6b66645efce2ebfeb10` |
| Bread Safety Net logo vertical | `50:554` | `a44b3d8ecffaa3f5569b4c31fa3b129bba4e2499` |

#### Key Logo Component Set Keys (for `importComponentByKeyAsync`)

| Component | Key |
|---|---|
| Smooth-Logo white - filled | `38579f2388260a81577997e4a414cfe795d2478a` |
| Smooth-Logo orange - filled | `dbcbd1c40691ffa6a993d15207fddc481a501042` |
| Smooth-Logo black - filled | `bc6e7a9f8a2ebb8ae32e08b171d64035865c2716` |
| Organic - Logo white - filled | `f2fffab8e0c5cb673f299c79f2ec6b2d1da3c5b5` |
| Organic - Logo orange - filled | `802c2448b6b42ad8f0b5fa98d3773d876e111cf0` |
| Organic - Logo black - filled | `c1811c7945d907052727f073aacb20eca4e23c3f` |
| Smooth - white- Logo + text | `5f5efccbf551e0d103d0cc153d958ca68cb84192` |
| Smooth - orange- Logo + text | `3f7b93b21720e8e76155b4377a17b6024dabafff` |
| Bread solidarity fund logo | `86832865c835c87029f3dd44cd359dd4f79ce8d6` |

---

### 1.6 Iconography

**Library**: [Phosphor Icons V2.1](https://phosphoricons.com) — open source
**Count**: 1,512 icons × 6 weights
**Weights**: Thin, Light, Regular, Bold, Fill, Duotone
**Figma community file**: `6chsKsbGWGpNhjynYv1XXZ` — [Phosphor Icons Community](https://www.figma.com/design/6chsKsbGWGpNhjynYv1XXZ/Phosphor-Icons--Community-?node-id=7484-1322)
**Code**: `phosphor-react` npm package

#### Hard rules — always follow

1. **Always source icons from the Phosphor community file** (`6chsKsbGWGpNhjynYv1XXZ`). Use `importComponentByKeyAsync` with keys from that file. Never draw icons manually or use text glyph fallbacks (⚠, ×, ⓘ) in production frames.

2. **Use the Stroke variant** — when importing a Phosphor icon, always select the variant with:
   - `Format = Stroke`
   - `Weight = Regular`
   This is the default UI weight. Only deviate (Fill, Bold) for emphasis or success states.

3. **Stroke weight is always 1.5** — after creating an instance, traverse all VECTOR children and set `strokeWeight = 1.5`. Never use the Phosphor default stroke weight.

4. **Icon sizing scale — three sizes only**:

   | Size | Use case |
   |---|---|
   | **24×24px** | Default — navigation, empty states, standalone icons |
   | **20×20px** | Prominent inline — modal headers, primary action rows |
   | **16×16px** | Compact inline — form fields, banners, secondary rows |

   Never go below 16×16. Never use arbitrary sizes outside this scale.

5. **Icon color follows sub-app** — always tint the icon strokes to match the active sub-app's primary color:

   | Sub-app | Icon color | Hex | Figma style key |
   |---|---|---|---|
   | Solidarity Fund | Primary Orange | `#EA5817` | `259b497fe4733d38ad810f71818989bd6b7da6b0` |
   | Stacks | Primary Blue | `#1C5BB9` | `754adeeea2eccfa5ebf198d3f683008c018178ba` |
   | Safety Net | Primary Jade | `#286B63` | `6c558f4e3659e9b40a378629457fefecedf12b72` |

   For neutral/muted icons (close, info, secondary actions) use `Neutral/Grey` `#808080`.

6. **Never use `importComponentByKeyAsync` with keys from the design system file for icons** — Phosphor is a shared library inside the design system file but is NOT re-exported to product files. Always go directly to `6chsKsbGWGpNhjynYv1XXZ`.

#### How to import Phosphor icons in use_figma scripts

```js
function colorIcon(instance, hexColor) {
  const r = parseInt(hexColor.slice(1, 3), 16) / 255;
  const g = parseInt(hexColor.slice(3, 5), 16) / 255;
  const b = parseInt(hexColor.slice(5, 7), 16) / 255;
  function traverse(node) {
    if (node.type === 'VECTOR') {
      if (node.strokes && node.strokes.length > 0) {
        node.strokes = node.strokes.map(s => ({ ...s, color: { r, g, b } }));
        node.strokeWeight = 1.5;
      }
    }
    if ('children' in node) node.children.forEach(traverse);
  }
  traverse(instance);
}

// Example — X icon (close), 20×20, Solidarity Fund orange:
const xComp = await figma.importComponentByKeyAsync('8b69dbdd6a19ec330f7d790c97b88eed36bf6874');
const xInst = xComp.createInstance();
parent.insertChild(index, xInst);
xInst.resize(20, 20);
xInst.layoutSizingHorizontal = 'FIXED';
xInst.layoutSizingVertical = 'FIXED';
colorIcon(xInst, '#EA5817');
```

#### Common icon keys (Phosphor community file `6chsKsbGWGpNhjynYv1XXZ`, Format=Stroke, Weight=Regular)

> Always verify by running `use_figma` on the Phosphor file at node `7484:1322` — keys may change between library versions.

| Icon name | Phosphor name | Component key | Use case |
|---|---|---|---|
| Close / dismiss | X | `8b69dbdd6a19ec330f7d790c97b88eed36bf6874` | Modal close, field clear |
| Warning | WarningCircle | `61d13cceda8fe2ead45f36156f691a5b7545df14` | Warning banners, error states |
| Info | Info | `1e577759b2f0f371be5ac13f9425a015774df894` | Tooltip triggers, info rows |
| Gas / flame | Flame | `5f120f982a313fcfea79b8ddb696c471d17a581a` | Gas fee rows |
| Chevron right | CaretRight | `4436cb07f4157c990d2cb2444585cbe5c1102aa7` | Navigation, selectors |
| Check | Check | `928ae18b6f06cc56cd8a7b6b343938537b90cf97` | Success states |
| Arrow up-right | ArrowUpRight | `f5e4ffa2d8ebe82df7a3d46bf6c0c4f3a48207d0` | External links |
| Circle X | XCircle | `c3ada6ea8e8b7a331e52208b115e71d54d0cb05d` | Dismissible pills, error clear |

No custom Bread icon set confirmed in the Figma file — Phosphor covers all UI needs.

---

### 1.7 Social Network Icons

**Library**: Open source social network icon library (linked from the Social icons page)
**Icons available**: GitHub, Discord, Telegram, LinkedIn, X (Twitter), YouTube, ChatGPT
**Color variants**: Original brand colors, Monochrome black/dark, Bread Orange

---

## 2. Clickable Elements

### 2.1 Buttons

> **Where to find**: Buttons page (`1:7`) in the design system Figma file, or search "Button" in the **Assets panel**. Always insert as a component instance — never draw buttons manually.

> **Production button system**: The live app uses `<LiftedButton>` from `@breadcoop/ui` as its primary interactive button — a square-edged button with a 3D shadow offset. The Figma button components below are used for design layouts but the code implementation differs visually. See **Section 7** for full LiftedButton documentation.

> ⚠️ **Naming issue**: All large button variants are named "Property 1=Default, Variant2, Variant3, Variant4" — not semantically named. From visual inspection and the Small button (which IS named): Variant2=Hover, Variant3=Pressed, Variant4=Disabled/Inactive.

#### Button Types

| Type | Set ID | Set key (reference only) | Default variant key (import this) | Size | States |
|---|---|---|---|---|---|
| Primary Button (Solidarity Fund) | `304:3333` | `53d3e2d775f0fcb3ef35e6e37c396a62856014c8` | `5d909915f725178fbf3b3c3691780cc51f962f6f` (node `304:3321`) | 272×56px | 4 |
| Secondary Button (Solidarity Fund) | `304:3367` | `c69bba8737a3fd7e00defd3a4f24ca6376a2130a` | `8d247d9333b45030a05b7f788e0dcfc9257426fb` (node `304:3368`) | 272×56px | 4 |
| Destructive Button | `307:3412` | `8e4fb6fdbd3e7bb7cec9b6215ddde2e752c4e148` | `24fba80501eae185f0f73b4a4382cc2495ab47fd` (node `307:3413`) | 240×56px | 4 |
| Destructive Button secondary | `726:1666` | `7e5a9cdc3991b8e95297c8f63f805711f43be030` | — | 240×56px | 4 |
| Positive Button | `307:3458` | `ce6b55c1e65e8198e64a8ccd01baff0d599e18f5` | — | 240×56px | 4 |
| Primary Button – icon only | `307:3515` | `2df5322067bb6d32c448e9fe5eedb6ed049ac5db` | — | 44×44px | 4 |
| Primary Button – icon only (v2) | `307:3613` | `9704449f0f1a8478c0efe9ff48e564b5619e43e5` | — | 44×44px | 4 |
| Primary Button – Stacks | `309:1084` | `4cdc58533f4a6f982d320ffd6e0022c5da9e61a3` | `35ecc4f4a48fdb031cee021718175c77e3ba79d2` (node `309:1085`) | 208×56px | 4 |
| Secondary Button – Stacks | `309:1097` | `ed19120bb2828c8205c78c2922b43c61296dc070` | `02f8c9900b9619fb16bd55a6256665cbd19fdaec` (node `309:1098`) | 240×56px | 4 |
| Primary Button – Safety Net | `314:949` | `ee26f6412e01bf2d2042a03618224483f407318c` | `3fcaf9fdc170e756794db84f93e41c8fe68ba899` (node `314:950`) | 208×56px | 4 |
| Secondary Button – Safety Net | `314:962` | `6bb601e7ac1a8a11ae82d8f83a9fc4655727b723` | `29a97fdb5777969f94809edc15e7877c0122fb34` (node `314:963`) | 240×56px | 4 |
| Small button | `509:837` | `0fdf7d0710f88265e63169fcdc81cebc9b122ac9` | — | 201×32px | 4: **Default, Hover, Pressed, Inactive** |

#### Button States (Inferred from Small button — only semantically named set)
| State | Description |
|---|---|
| Default | Resting |
| Hover | Mouse over |
| Pressed | Active / click |
| Disabled / Inactive | Greyed out, non-interactive |

#### Button Internal Component Properties

Each button instance contains a nested `"Button Level 2"` instance that exposes these boolean toggle properties. Access it by traversing `.children[0].children[0]` from the outer instance, then call `setProperties()`.

| Property Key | Type | Default rule |
|---|---|---|
| `Icon left#159:2` | BOOLEAN | **ON** — always show unless explicitly hidden |
| `Text#159:4` | BOOLEAN | **ON** — always show |
| `Icon right#159:1` | BOOLEAN | **OFF** — hidden unless specifically requested |
| `Show loading spinner#159:3` | BOOLEAN | **OFF** — hidden unless loading state needed |
| `Loader (white)#314:0` | BOOLEAN | **OFF** — hidden unless loading state needed |

```js
// Standard pattern — apply to every button instance placed in a file
const buttonLevel2 = btn.children[0].children[0]; // Button Level 2 nested instance
buttonLevel2.setProperties({
  'Icon left#159:2': true,
  'Text#159:4': true,
  'Icon right#159:1': false,
  'Show loading spinner#159:3': false,
  'Loader (white)#314:0': false,
});
```

#### Spinners / Loaders

| Component | Set ID | Key | Variants |
|---|---|---|---|
| Spinner/loader orange | `159:310` | `c0f1ea1f5e71862ee67bb3623111c17483e20fc4` | 4 animation frames (1, 2, 3, 4) |
| Spinner/loader white | `159:324` | `b4e748e60b651a3ec0a6f6014e093eb7850c2680` | 4 animation frames |
| Spinner/loader blue | `314:528` | `94c492d051de06055a628b7732120b35c7cc1dd3` | 4 animation frames |

#### Standalone (non-set) Components
- **Button content** (`159:690`, key `8fc15d67770ecc85ffa02531fa3a93cf318e5e04`) — base button content layer
- **Animation** (`115:2273`, key `8c6a0a5f358e5f7eb89de78ebd6e1d49d0067daf`) — 3 variants: Default, Variant2, Variant3

---

### 2.2 Chips

**Figma component sets** (for design layouts):

| Component | Set ID | Key | Variants |
|---|---|---|---|
| Regular Chip | `212:774` | `f438ffd396a367bda4f507d628197bf1cd6cc375` | 4: Default, Disabled, Pressed, Hover |
| Regular Chip Icons | `212:1513` | `e436d2a2d523126df92edd4d9b165c2d5a5ef5aa` | 4: Default, Disabled, Pressed, Hover |
| Small Chip | `212:996` | `e05b6a2b3717c63280811af148b0dc2b6a954826` | 4: Default, Hover, Pressed, Disabled |
| Small Chip Icons | `466:903` | `1e83fde5e44be2c9ff15c2fed428d4c9294815b1` | 4: Default, Disabled, Pressed, Hover |

**Production `<Chip>` component** (from `@breadcoop/ui`):

```tsx
<Chip size="small" icon={false}>Label</Chip>
<Chip size="regular" icon>🔔</Chip>
```

> ⚠️ **Code note**: The `@breadcoop/ui` Chip uses `border-surface-ink hover:border-[#EA5817]` (ink default → orange on hover).

---

### 2.3 Tooltips

| Component | Set ID | Key | Variants |
|---|---|---|---|
| 🧰 Tooltip | `59:1959` | `0b5a4ad2da50ce6a90bc44cb9f979bebee988640` | 3 widths: auto, 240, 360 |

---

### 2.4 Toasters

| Component | Set ID | Key | Variants |
|---|---|---|---|
| Web Toaster main | `212:2080` | `2939cb0dea8ad9c66d56fddd532ce19035fc9045` | 3: Success, Tentative, Failed |
| Mobile toaster | `212:2404` | `6d269c91a4bf8660e63daf402992778c029d15d4` | 3: Default, Success, Failed |

---

### 2.5 Badges

**Not in Figma** — production-only components defined in `src/app/core/components/Badge/Badge.tsx`.

| Variant | Component | Description |
|---|---|---|
| `<Badge>` | Icon + text | Static inline badge. Ink border. |
| `<LinkBadge>` | Icon + text + arrow → | Clickable external link badge. |
| `<GradientLinkBadge>` | Gradient border + icon + text | Gradient border via `<GradientBorder borderWidth={2}>`. |

---

### 2.6 Banners

**Status: EMPTY — not started.** The Banners page (`1:17`) exists as a placeholder but contains no components.

---

## 3. Navigation Elements

### 3.1 Nav Bar — Web

> ⚠️ **Naming issue**: The third variant on all web nav bars is named "Variant3" — this appears to be the "Connected" (wallet connected) state but is not labeled.

| Component | Set ID | Key | Variants |
|---|---|---|---|
| Bread solidarity fund navbar | `492:1497` | `73ae7c2a3a5e72d93a4810cb4377ec5f19755691` | 3: Nav bar solidarity fund, Hover solidarity fund, **Variant3** (Connected?) |
| Bread savings nav bar | `492:1496` | `9ad55947b34b6d30266202c4d2d629ab8619b82c` | 3: Nav bar savings, Hover savings, **Variant3** |
| Bread mutuals nav bar | `492:1495` | `d4e1dae68d71275b40116d27ec45e28846c3ce79` | 3: Nav bar Mutuals, Hover Mutuals, **Variant3** |
| web-navbar - stacks | `1125:1538` | `7681659234d9d37e2943700c41fd9230917c3edf` | 2: Regular Chip, **Frame 3184733** |

---

### 3.2 Nav Bar — Mobile

Mobile nav bars use a hamburger menu pattern that expands as a full-height side drawer.

#### Solidarity Fund mobile nav — Individual variant keys

| Variant | Key | Visual description |
|---|---|---|
| Default | `23e5b54f85d7ceb182921c6aa7f3540e86919d9a` | Logo left + hamburger icon right + Sign In button (orange) |
| Open | `6d74ede4bbc7081d04631efb4772fe137a6c9b62` | Full drawer: Bake, Governance, Vote, Vaults, app switcher chips |
| Connected | `d9ae849ce9bce56b0bb575b4912e619063af97dd` | Logo + hamburger only (wallet connected) |
| Open - not signed in | `f16f81228ea04ae1ec0020401a0d548def610416` | Drawer open, Sign In CTA at bottom |

#### All mobile nav component sets

| Component | Set ID | Key | States |
|---|---|---|---|
| Nav bar landing page Mobile | `397:2888` | `314f6451627e398fed8068d0527821fb09ac1323` | Default, Open |
| **Nav bread app bar Mobile** | `727:1729` | `414ac87a983ecf46081ca63bfe74ab99a9f34f53` | Default, Open, Connected, Open - not signed in |
| Nav Stacks app bar Mobile | `727:3604` | `43f826e9043b2f10e0713b4d2a69ff7c836c0c0e` | Default, Open-connected, Open-not connected, Connected |
| Nav Safety Net app bar Mobile | `765:1894` | `97646d2ce245d52011add2b2c04cb7d71ea2ba90` | Default, open-signed in, open-not signed in, Signed in |
| Mobile app nav bar – account (stacks) | `765:1855` | `6251169e23914e52df33f9f78f0f1c7e4342f7c4` | Closed, Account open |
| Mobile app nav bar – account (solidarity fund) | `1125:1281` | `c2dd8623df3b882115c1f119937ab6831bc0d2d5` | Closed, Account open |

---

### 3.3 Menu Items (Solidarity Fund dropdown)

| Component | Set ID | Key | Variants |
|---|---|---|---|
| Solidarity Menu item 1 | `212:2503` | `16d3d55fc4c779f099e907b6f395fe76679ce51f` | 2: Default, Hover |
| Solidarity Menu item 2 | `212:2517` | `74f834a4d4022780d6efb2c38961ecb52675d28f` | 2: Default, Hover |
| Solidarity Menu item 3 | `212:2550` | `b1bce20548538cdd644f91589bc74828080b0a37` | 2: Default, Hover |
| Solidarity Menu item 4 | `212:2619` | `637b92808f0063bd53d31395fc196963c48a6a55` | 2: Default, Hover |

---

### 3.4 Withdrawal Module

A **desktop popup card** (568px wide) that handles the full withdrawal flow in 4 states.

#### Solidarity Fund withdrawal — Individual variant keys

| Variant | Key | Dimensions | State description |
|---|---|---|---|
| No recipient | `4f094dc29ecc99d88f3f45baf602420d4f9b4ab9` | 568×378px | Empty address field |
| Withdraw | `54b2a8b024c6e3699f2b343653d0effb47d3a55b` | 568×377px | Address filled, CTA active |
| Loading | `449859a40e0f09ace33b789b5662cf83c8c875e6` | 568×381px | CTA in loading/spinner state |
| Success | `67c688262b3b5b77e6cd0c29e7ebc61caa5a0fe9` | 568×416px | Green checkmark, "Withdrawal Complete" |

#### Stacks withdrawal — Individual variant keys

| Variant | Key | Dimensions |
|---|---|---|
| No recipient | `fc8578f7a31ddb40fd837376ec0bcd195cc5fb70` | 568×378px |
| Withdraw | `d88724dadd4d0425e6d69c1f133e5a3213098684` | 568×381px |
| Loading | `425fccfa120a33a1f9a6dfd434e9994eea81788c` | 568×381px |
| Success | `8b3edb0164b297559950fcf7d52e88425c933496` | 568×416px |

| Component | Set ID | Key |
|---|---|---|
| Withdrawal module (Solidarity Fund) | `1276:1766` | `66835eb2df16a3ee79369b758efbdcc74340a548` |
| Withdrawal module – Stacks | `1276:1771` | `536b4583a85b63be4869615a5f9bedaa3214f171` |

---

### 3.5 Footer

| Component | Set ID | Key | Variants |
|---|---|---|---|
| Footer – desktop | `392:307` | `2f6796902b19285fad30da80f67735acdfa7ea11` | 2: Default, Orange bg |
| Footer – tablet | `567:5130` | `776f66d014d200dfa469b0a22c1eff8a0d4bbdfd` | 2: Default, Orange |
| Footer – mobile | `392:865` | `2f7b53edcdd5329feed51f8901a38bdce7717b6f` | 2: Default, Orange bg |

---

## 4. Deposit Elements

### 4.1 Token Library (page `1:12`)
Token & network icon library — covers xDAI, BREAD, USDT, USDC, ETH and chain icons.

### 4.2 Swap Module (page `2:6`)

3-tab card (Bake / Burn / Bridge) that handles the primary token operations.

#### Bake card (xDAI → BREAD)

| Variant | Key | State |
|---|---|---|
| Not signed in | `36071457d3f5eea90e7f5e1337efd207ee785091` | Both input fields empty, "Sign in" orange CTA |
| Connected – no input | `ab877e52470d1666241fe2f401933835edc37e06` | Inputs empty, "Bake" CTA, shows balances |
| Connected – with input | `c8ceb09450f6a6d0ea6d14c203b141ab0edaa1d3` | Amounts entered, "Bake" CTA active |
| Connected – text box selected | `8448819788e0e8be56f9e1a0a72fb3aa2f4acafc` | Input field focused |

| Component | Set ID | Key |
|---|---|---|
| Bake | `772:2050` | `faf4198568e17026232d595926eb578403d1ea13` |

#### Burn card (BREAD → xDAI)

| Variant | Key | State |
|---|---|---|
| Burn (not signed in) | `0a0bbe6801832fdd2f3240f180a3172dcd314f85` | "Sign in" CTA |
| Burn – signed in | `cb0ee6f86def2f125c3d3c366a4b659e30e97e56` | "Burn" secondary CTA |
| Variant3 | `10a882c2c6bb021b72e77282bef536094a95a133` | ⚠️ Unnamed — with input entered |
| Variant4 | `ffc45f4f5d4cb34e37d925c861b8148a5856e5b8` | ⚠️ Unnamed — likely text box selected |

| Component | Set ID | Key |
|---|---|---|
| Burn card | `772:2159` | `9d3f41460a0620856cf13411ae73dd0793f3b16f` |

#### Bridge card (cross-chain)

| Component | Set ID | Key | Variants |
|---|---|---|---|
| Bridge card | `772:2277` | `8066d54cfef5b9ff9e4e3ac8aea6c7f91fb6df1e` | 1: Burn (only 1 state designed) |

---

### 4.3 Deposit UI (page `774:3984`)

Design explorations for the full deposit popup flow.

#### Desktop popup card dimensions

| Card type | Node ID | Dimensions | Description |
|---|---|---|---|
| Deposit method selection | `775:5928` | 563×482px | Lists available methods with fees |
| Deposit amount | `776:807` | 563×511px | Large amount display, shortcuts, token pair |
| Deposit confirmation | `1346:214` | 563×722px | Full summary with fee breakdown |

> ⚠️ These are design mockups only — not yet built as reusable Figma components.

---

## 5. Cards & Modals

### 5.1 Desktop — Centered Dialog Cards

On desktop (≥1280px) all popups appear as **centered overlay dialogs** with a dimmed backdrop.

#### Specs

| Property | Figma Design | Production Code |
|---|---|---|
| Width | **563px** (confirmed from node `1561:166`) | max 448px → 640px |
| Background | `#FDFAF3` (Surface/Paper 0 — warm white) | `bread-paper` `#fdfaf3` |
| Corner radius | **0px** — square edges always | **0px** |
| Border | 1px inside, `#F0EBE0` (Surface/Paper 1) | `border border-paper-1` |
| Padding | 24px left/right · 16px top/bottom | `p-6` (24px) |
| Close button | Phosphor X icon, orange `#EA5817`, top-right | `primary-orange` |
| Backdrop | `#1B201A` full-frame rectangle at 40% opacity | — |

> **Reference card**: [node 1561:166](https://www.figma.com/design/OYtf96ROFhou9nHezG5SOD/Bread-Co-op-Design-System-V1.1?node-id=1561-166)

#### Card types confirmed in the design system

| Card | Designed width | Status |
|---|---|---|
| Withdrawal – No recipient | 568px | ✅ Component (4 states) |
| Withdrawal – With recipient | 568px | ✅ Component |
| Withdrawal – Loading | 568px | ✅ Component |
| Withdrawal – Success | 568px | ✅ Component |
| Deposit – Method selection | ~563px | ⚠️ Design mockup only |
| Deposit – Amount input | ~563px | ⚠️ Design mockup only |
| Deposit – Confirmation | ~563px | ⚠️ Design mockup only |

---

### 5.2 Mobile — Bottom Sheet Modules

On mobile (≤390px) **all cards that appear as centered dialogs on desktop must become bottom sheets**.

| Property | Value |
|---|---|
| Width | **375px** (full viewport) |
| Corner radius | Top corners only: **20px**. Bottom: 0px |
| Background | `Surface/Paper 0` — `#FDFCF9` |
| Effect | `Drop Shadow Heavy` |
| Drag handle | 40×4px pill, `Neutral/Grey` `#808080`, horizontally centered, 12px from top |
| Backdrop | `#1B201A` at ~40% opacity |
| Side padding | 16px |
| Bottom safe area | 34px (iOS home indicator clearance) |
| Animation | Slide up from bottom edge, ease-out, ~300ms |

---

### 5.3 Swap / Bake / Burn Card

The Bake/Burn/Bridge card is a **self-contained inline module** — not a dialog. It sits on the page, not in an overlay.

#### Desktop
- Width: fits content column (~440px typical)
- Background: `Surface/Main` `#F6F3EB`
- Corner radius: ~12px

#### Mobile
- Width: full column width minus grid padding (375 − 32px = 343px)
- Same background and radius — always inline, never a bottom sheet

---

### 5.4 Token Library (page `1:12`)

**Library**: [Token Icons](https://github.com/0xa3k5/token-icons) — 2,500+ optimized SVGs
**React**: `@token-icons/react` | **Core SVG**: `@token-icons/core`

---

## 6. @breadcoop/ui Component Library

The production codebase imports from `@breadcoop/ui` (`BreadchainCoop/bread-ui-kit` on GitHub, npm `^1.0.23`).

**Install**: Import `theme.css` in `app.css`: `@import "@breadcoop/ui/theme"`.

### 6.1 LiftedButton

The primary interactive button — square-edged with a 3D offset shadow.

```tsx
import { LiftedButton } from "@breadcoop/ui";

<LiftedButton preset="primary" width="full" rightIcon={<ArrowUpRightIcon />}>
  Bake
</LiftedButton>
```

#### Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `preset` | `"primary" \| "secondary" \| "destructive" \| "positive" \| "stroke" \| "burn"` | `"primary"` | Color theme |
| `width` | `"auto" \| "full" \| "mobile-full"` | `"auto"` | `"mobile-full"` = full on mobile, auto on xl+ |
| `leftIcon` | `ReactNode` | — | Icon rendered left of label |
| `rightIcon` | `ReactNode` | — | Icon rendered right of label |
| `disabled` | `boolean` | `false` | Removes shadow, 50% opacity |
| `offsetPx` | `number` | `4` | Shadow offset in px |

#### Presets

| Preset | Background | Text | Shadow |
|---|---|---|---|
| `primary` | `#ea6023` (orange) | `#f6f3eb` (paper) | `#595959` |
| `secondary` | `#FBDED1` (light orange-pink) | `#ea6023` | `#595959` |
| `destructive` | `#df0b00` (red) | `#f6f3eb` | `#595959` |
| `positive` | `#32a800` (green) | `#f6f3eb` | `#595959` |
| `stroke` | `#f6f3eb` (paper) | `#1b201a` (ink) | `#595959` |
| `burn` | `#f7cac2` (red-0) | `#df0b00` | `#595959` |

---

### 6.2 Typography Components

```tsx
import { Heading1, Heading2, Heading3, Heading4, Heading5, Body, Caption } from "@breadcoop/ui";

<Heading1 className="text-surface-ink">Title</Heading1>
<Body bold>Emphasized body text</Body>
<Caption className="text-surface-grey">Small label</Caption>
```

### 6.3 Chip (UI Kit)

```tsx
import Chip from "@breadcoop/ui";

<Chip size="small">Filter label</Chip>
<Chip size="regular" icon>🔔</Chip>
```

### 6.4 Footer

```tsx
import { Footer as LFooter } from "@breadcoop/ui";

<LFooter className="py-12 [&_ul]:space-y-3" topClassName="..." infoClassName="..." />
```

### 6.5 Logo

```tsx
import { Logo } from "@breadcoop/ui";

<Logo color="orange" variant="smooth" size={40} />
```

### 6.6 FormattedDecimalNumber

```tsx
import { FormattedDecimalNumber } from "@breadcoop/ui";
```

Renders a formatted decimal number with brand typography. Used for displaying token balances.

---

## 7. Known Gaps in the Design System

| Gap | Location | Status |
|---|---|---|
| Banners component | Page `1:17` | EMPTY — not started |
| Mobile H3 text style | Typeface page | Missing |
| Mobile caption text styles | Typeface page | Missing |
| Tablet H3 text style | Typeface page | Missing |
| Variables / design tokens | Whole file | Only 1 Figma variable defined |
| Deposit cards as components | Deposit UI page | Mockups exist but not componentised |
| Mobile bottom sheet pattern | Whole file | No mobile card/sheet components built |
| Burn card Variant3 / Variant4 | Swap module page | 2 of 4 burn card states unnamed |
| Bridge card states | Swap module page | Only 1 state designed |
| **Primary Orange color sync** | Colors + code | Figma: `#EA5817`, code: `#ea6023` |
| **Jade-0 / Jade-1 discrepancy** | Colors | Figma: teal, code: blue-grey |
| **LiftedButton in Figma** | Buttons page | No Figma equivalent of the production LiftedButton |
| **Modal size & style sync** | All modal pages | Figma: 568px. Code: 448–640px |
| **Badge components in Figma** | Missing page | `Badge`, `LinkBadge`, `GradientLinkBadge` in code only |
| **Governance page** | No Figma page | `/governance` route not designed in Figma |
| **LP Vaults page** | No Figma page | `/governance/lp-vaults` not designed in Figma |
| **Web type scale vs Figma** | Typography | Figma has flat px sizes; code has responsive sizes |

---

## 8. Naming Issues to Resolve in Figma

| Location | Current Name | Problem | Recommended Name |
|---|---|---|---|
| All large buttons | "Variant2", "Variant3", "Variant4" | Non-semantic | `Hover`, `Pressed`, `Disabled` |
| All web nav bars | Third variant = "Variant3" | Connected state not labeled | `Connected` |
| web-navbar - stacks | Variant = "Frame 3184733" | Auto-generated name | `Connected` |
| Nav bread app bar Mobile | "Variant4" | Unnamed fourth state | `Connected - Open` |
| Organic logo sets | "Variant5", "Variant6", "Variant8" | Size skipped or misnamed | `48`, `56`, `72` |
| Sub-brand logos | "Default, Variant2, Variant3, Variant4" | Color/mode not documented | `Dark`, `Light`, `Orange`, `White` |
| Chip base components | "Regular main", "Small main" | Ambiguous | `Chip/Base - Regular`, `Chip/Base - Small` |
| Burn card | "Variant3", "Variant4" | States unnamed | Descriptive state names |

---

*Last updated: 2026-04-29 — codebase audit of `BreadchainCoop/crowdstaking-v2` and `BreadchainCoop/bread-ui-kit`.*
