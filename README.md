# wallet-app

> Wallet screens and component sets as **local JSON** files — synced to Figma via [figma-sync-plugin](https://github.com/mmerson/figma-sync-plugin).

![BloomUI](https://img.shields.io/badge/BloomUI-Tokens-ec008c) ![Figma](https://img.shields.io/badge/Figma-Sync-blueviolet)

---

## Overview

This repository contains **design screen definitions** as JSON files that can be imported into Figma using the [figma-sync-plugin](https://github.com/mmerson/figma-sync-plugin). Each JSON describes a full screen or component set with nested auto-layout, BloomUI token references, and proper resize constraints.

---

## Screens

| File | Description | Components |
|---|---|---|
| [`screen-nav.json`](src/data/screen-nav.json) | Navigation bar with VpTabs | StatusBar, NavigationBar, VpTabs (3 tabs) |
| [`screen-mes-avantages.json`](src/data/screen-mes-avantages.json) | "Mes avantages" advantage cards | PromoCard, VoucherCard, CodeToShareV2, SavingsHeader |
| [`screen-wallet-checkout.json`](src/data/screen-wallet-checkout.json) | Wallet checkout flow | PromoCards (×2), VoucherCard with VpSwitch, MGM referral, legal section |
| [`test.json`](src/data/test.json) | 3 VoucherCards with VpSwitch | VoucherCard (×3) with tag variants and on/off switches |
| [`checkbox-component-set.json`](src/data/checkbox-component-set.json) | VpCheckbox component set | 11 variants: brand/disabled/error × checked/unchecked/indeterminate |

---

## Component Set: VpCheckbox

The `checkbox-component-set.json` implements the full **VpCheckbox** component from [Bloom UI Kit](https://www.figma.com/design/B3rBilEc7ghJYzbQagUVXP/Bloom-UI-Kit?node-id=6465-23442) with these variant axes:

| Axis | Values |
|---|---|
| **variant** | `brand` · `error` |
| **state** | `Default` · `Hover` · `Disabled` |
| **active** | `Yes` (checked) · `No` (unchecked) |
| **indeterminate** | `Yes` · `No` |
| **alignment** | `Left` · `Right` |

### Anatomy

```
┌─ Check and Label Wrap (HORIZONTAL, gap: spacing/md) ─────┐
│  ┌─ CheckboxInput (20×20, r=4) ─┐  Label (body/small)    │
│  │  [✓ or − icon if active]     │                        │
│  └───────────────────────────────┘                        │
└───────────────────────────────────────────────────────────┘
```

### Token mapping

| State | CheckboxInput | Label |
|---|---|---|
| Unchecked | `bg: neutral/primary` · `stroke: border/neutral/secondary` | `color: content/neutral/primary` |
| Checked Brand | `bg: bg/brand/default` · no stroke · white `✓` | `color: content/neutral/primary` |
| Hover Unchecked | `bg: neutral/primary` · `stroke: content/neutral/primary` | `color: content/neutral/primary` |
| Hover Checked | `bg: bg/brand/hover` · white `✓` | `color: content/neutral/primary` |
| Disabled Unchecked | `bg: neutral/secondary` · `stroke: border/neutral/tertiary` | `color: content/neutral/disabled` |
| Disabled Checked | `bg: bg/brand/disabled` · white `✓` | `color: content/neutral/disabled` |
| Error Unchecked | `bg: neutral/primary` · `stroke: bg/error/default` | `color: bg/error/default` |
| Error Checked | `bg: bg/error/default` · white `✓` | `color: content/neutral/primary` |

---

## JSON Schema

See the full JSON schema documentation in [figma-sync-plugin README](https://github.com/mmerson/figma-sync-plugin#json-schema).

### Quick reference

```json
{
  "frame": {
    "id": "unique-id",
    "name": "Screen Name",
    "width": 375,
    "height": 812,
    "layoutMode": "VERTICAL",
    "layoutSizingHorizontal": "FIXED",
    "layoutSizingVertical": "HUG",
    "fills": [{ "type": "SOLID", "color": "color/bg/neutral/secondary" }]
  },
  "nodes": [
    {
      "id": "node-id",
      "type": "FRAME",
      "name": "Component",
      "layoutMode": "VERTICAL",
      "layoutSizingHorizontal": "FILL",
      "layoutSizingVertical": "HUG",
      "children": [
        {
          "id": "text-id",
          "type": "TEXT",
          "text": "Hello",
          "textStyle": "body/small",
          "color": "color/content/neutral/primary"
        }
      ]
    }
  ]
}
```

### Resize constraints

Every node declares how it sizes:

| Property | Values | Description |
|---|---|---|
| `layoutSizingHorizontal` | `FILL` · `HUG` · `FIXED` | Horizontal sizing behavior |
| `layoutSizingVertical` | `FILL` · `HUG` · `FIXED` | Vertical sizing behavior |

---

## How to Sync

1. Install [figma-sync-plugin](https://github.com/mmerson/figma-sync-plugin) in Figma Desktop
2. Open a Figma file
3. Run the plugin → **Plugins → Development → Local Design Sync**
4. Select any `.json` file from `src/data/`
5. Click **"Sync to current page"**

---

## Figma Source References

| Screen | Figma Source |
|---|---|
| Wallet screens | [👛 Wallet — User flow & prototypes](https://www.figma.com/design/YS4ixAyYqfebLD3YDeOYZg/%F0%9F%91%9B-Wallet---User-flow---prototypes?node-id=804-7127&m=dev) |
| VpCheckbox | [Bloom UI Kit — Checkbox](https://www.figma.com/design/B3rBilEc7ghJYzbQagUVXP/Bloom-UI-Kit?node-id=6465-23442&m=dev) |

---

## Related Repositories

| Repository | Description |
|---|---|
| [mmerson/design](https://github.com/mmerson/design) | BloomUI design system — `design.md` with all tokens |
| [mmerson/figma-sync-plugin](https://github.com/mmerson/figma-sync-plugin) | Figma plugin that reads these JSON files |

---

## Tooling

### Figma MCP

To extract new component data from Figma, configure the MCP server in `~/.copilot/mcp.json`:

```json
{
  "mcpServers": {
    "figma": {
      "command": "npx",
      "args": ["-y", "figma-developer-mcp", "--figma-api-key=YOUR_TOKEN", "--stdio"]
    }
  }
}
```

### Copilot Skills

| Skill | Location | Purpose |
|---|---|---|
| `design-sync` | `design/.github/skills/design-sync/SKILL.md` | Enforces strict BloomUI token usage |
| `figma-react-mcp-extract` | `Copilot-1/.github/skills/figma-react-mcp-extract/SKILL.md` | Extracts Figma nodes via MCP → components |

---

## License

ISC
