# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Design token repository for the Tech with Seth ecosystem. A Bun build script transforms JSON token definitions into a Tailwind CSS v4 `@theme` block with oklch colors.

## Commands

- **Build tokens:** `bun run build` (runs `build.ts`)

No external dependencies required.

## Architecture

- `tokens/` contains source JSON token files (hex values for readability).
- `build.ts` reads all `tokens/**/*.json`, converts hex to oklch, and outputs CSS.
- `build/css/tokens.css` is the generated output (gitignored). Do not edit it directly.

### Output format

- Tokens matching a Tailwind v4 namespace (`--color-*`, `--font-*`, `--text-*`, `--spacing-*`, `--radius-*`, `--shadow-*`, `--breakpoint-*`, `--ease-*`, etc.) go in `@theme { }` and auto-register as utility classes.
- Hex color values are converted to oklch at build time.
- Any tokens that don't match a TW4 namespace go in `:root { }` as plain CSS custom properties.
- Build produces both `tokens.css` (combined) and individual per-namespace files (e.g., `color.css`, `text.css`).

### Token files

- `color.json` — color scales (primary, secondary, success, warning, danger, info, neutral) with 50-950 shades in hex
- `text.json` — font size scale (xs through 9xl)
- `font.json` — font family stacks (sans, serif, mono)
- `spacing.json` — base spacing unit
- `radius.json` — border radius scale
- `shadow.json` — box shadow scale
- `breakpoint.json` — responsive breakpoints
- `ease.json` — easing curves

### Adding tokens

1. Add or modify JSON files under `tokens/`.
2. Use `{ "value": "..." }` objects for leaf tokens. Reference other tokens with `{path.to.token}`.
3. Run `bun run build` to regenerate output.

### Consuming in a Tailwind v4 project

```css
/* Import everything */
@import "tailwindcss";
@import "tws-tokens/build/css/tokens.css";

/* Or pick individual namespaces */
@import "tailwindcss";
@import "tws-tokens/build/css/color.css";
@import "tws-tokens/build/css/text.css";
```
