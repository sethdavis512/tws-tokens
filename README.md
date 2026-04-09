# tws-tokens

Design tokens for the Tech with Seth ecosystem. JSON tokens in, Tailwind CSS v4 `@theme` CSS out.

## Quick start

```bash
bun run build
```

No dependencies to install.

## Usage

Import everything:

```css
@import "tailwindcss";
@import "tws-tokens/build/css/tokens.css";
```

Or import only what you need:

```css
@import "tailwindcss";
@import "tws-tokens/build/css/color.css";
@import "tws-tokens/build/css/text.css";
```

Available individual files:

| File             | Tokens                                                    | Tailwind utilities                       |
| ---------------- | --------------------------------------------------------- | ---------------------------------------- |
| `color.css`      | Color scales (primary, secondary, success, warning, etc.) | `bg-primary-500`, `text-danger-600`      |
| `text.css`       | Font sizes (xs through 9xl)                               | `text-xs`, `text-2xl`                    |
| `font.css`       | Font families (sans, serif, mono)                         | `font-sans`, `font-mono`                 |
| `spacing.css`    | Base spacing unit                                         | `p-4`, `m-8`, `gap-2`                    |
| `radius.css`     | Border radius scale                                       | `rounded-sm`, `rounded-xl`               |
| `shadow.css`     | Box shadows                                               | `shadow-sm`, `shadow-lg`                 |
| `breakpoint.css` | Responsive breakpoints                                    | `sm:`, `md:`, `lg:`, `xl:`, `2xl:`       |
| `ease.css`       | Easing curves                                             | `ease-fluid`, `ease-snappy`              |

## How it works

Design tokens are a way to store your visual design decisions (colors, spacing, fonts, shadows, etc.) in a central place so every project uses the same values. Instead of hardcoding `#3b82f6` in five different repos, you define it once here and every project pulls from the same source.

This repo stores tokens as simple JSON files and builds them into CSS that Tailwind CSS v4 understands natively.

Here's the full picture:

```text
tokens/color.json          (you write this)
        ↓
    bun run build           (build script converts JSON to CSS)
        ↓
build/css/color.css         (generated CSS with @theme block)
        ↓
@import in your project     (Tailwind picks up the tokens as utility classes)
        ↓
bg-primary-500, text-danger-600, etc.   (available in your HTML/JSX)
```

### What happens during the build

1. The build script reads every `.json` file in `tokens/`.
2. It flattens the nested JSON into CSS variable names. For example, `color.primary.500` becomes `--color-primary-500`.
3. Hex color values (like `#3b82f6`) are converted to oklch format (like `oklch(62.3% 0.201 262.9)`), which is the modern color space Tailwind v4 prefers.
4. Variables are wrapped in a `@theme { }` block, which is how Tailwind v4 registers custom design tokens.
5. The output is written to `build/css/` as both a combined `tokens.css` and individual files per category (e.g., `color.css`, `radius.css`).

### Why `@theme` matters

In Tailwind CSS v4, the `@theme` directive replaced the old `tailwind.config.js` approach to customization. When you define a variable like `--color-primary-500` inside `@theme`, Tailwind automatically generates all the utility classes for it: `bg-primary-500`, `text-primary-500`, `border-primary-500`, `ring-primary-500`, and so on. You don't need to configure anything else.

### Using tokens in another project

**Step 1: Install this package** in your Tailwind v4 project:

```bash
npm install tws-tokens
```

**Step 2: Import the tokens** in your main CSS file, after the Tailwind import:

```css
@import "tailwindcss";
@import "tws-tokens/build/css/tokens.css";
```

That's it. You now have all the token-based utility classes available in your HTML:

```html
<button class="bg-primary-500 text-neutral-50 rounded-lg shadow-md px-4 py-2 font-sans text-sm ease-snappy">
  Save
</button>
```

Every class above (`bg-primary-500`, `rounded-lg`, `shadow-md`, etc.) comes from the tokens defined in this repo.

**Step 3 (optional): Import selectively.** If you only want colors and font sizes, skip the rest:

```css
@import "tailwindcss";
@import "tws-tokens/build/css/color.css";
@import "tws-tokens/build/css/text.css";
```

Tailwind's built-in defaults remain for any namespace you don't override.

## Adding and editing tokens

Tokens live in `tokens/*.json`. Each file maps to one Tailwind namespace.

### Edit an existing token

Open `tokens/color.json` and change a value:

```json
"primary": {
    "500": { "value": "#8b5cf6" }
}
```

Run `bun run build`. Every project that imports your tokens now gets the updated color on their next install/build.

### Add a new token to an existing file

Add a custom color scale to `tokens/color.json`:

```json
{
    "color": {
        "cactus": {
            "50":  { "value": "#f0fdf4" },
            "500": { "value": "#22c55e" },
            "950": { "value": "#052e16" }
        }
    }
}
```

Run `bun run build`. This produces `bg-cactus-50`, `text-cactus-500`, etc.

### Add a new token file

Create `tokens/tracking.json`:

```json
{
    "tracking": {
        "tight": { "value": "-0.025em" },
        "normal": { "value": "0em" },
        "wide": { "value": "0.025em" }
    }
}
```

Run `bun run build`. A new `build/css/tracking.css` is generated, and the values are included in `tokens.css`. This gives you `tracking-tight`, `tracking-normal`, `tracking-wide` in Tailwind.

### Token format rules

- Every leaf token is an object with a `value` key: `{ "value": "0.25rem" }`
- The top-level key must match a Tailwind v4 namespace (`color`, `font`, `text`, `spacing`, `radius`, `shadow`, `breakpoint`, `ease`, `tracking`, `leading`, `blur`, `animate`, etc.)
- You can reference other tokens using `{path.to.token}` syntax, e.g., `{ "value": "1px solid {color.primary.500}" }`
- Color values can be written in hex for readability; the build converts them to oklch automatically

## Output format

- Color hex values are automatically converted to oklch at build time
- All tokens matching a Tailwind v4 namespace go in `@theme { }`
- Tokens that don't match a TW4 namespace go in `:root { }` as plain CSS custom properties

## Project structure

```text
tokens/                   Source JSON token files (you edit these)
  breakpoint.json           Responsive breakpoints (sm, md, lg, xl, 2xl)
  color.json                Color scales with 50-950 shades
  ease.json                 Easing curves for transitions
  font.json                 Font family stacks
  radius.json               Border radius scale
  shadow.json               Box shadow scale
  spacing.json              Base spacing unit
  text.json                 Font size scale
build.ts                  Bun build script (reads JSON, outputs CSS)
build/css/                Generated output (do not edit)
  tokens.css                Combined file with all tokens
  color.css                 Individual per-namespace files
  text.css
  ...
```
