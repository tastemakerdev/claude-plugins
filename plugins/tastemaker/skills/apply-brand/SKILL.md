---
name: apply-brand
description: >-
  Apply a TasteMaker brand kit (colors, typography, logo, design tokens) to the
  current project. Use when the user asks to "apply my brand", "use my
  TasteMaker brand", "pull my brand kit", "bring in my design tokens", "make
  this match my brand", or names a TasteMaker brand to style a project with.
  Pulls the brand over the TasteMaker MCP and adapts it to the project's stack.
---

# Apply a TasteMaker brand kit

This skill applies a brand the user built in **TasteMaker** to the project
you're working in. The brand data is served live by the **TasteMaker MCP**
(`tastemaker`), which this plugin connects to.

## 0. Make sure the MCP is connected

The `tastemaker` MCP server is read-only and authenticates with OAuth. If its
tools aren't available yet:

1. Tell the user to run `/mcp`, select **tastemaker**, and choose
   **Authenticate** — a browser window opens for sign-in.
2. Once it shows `✓ Connected`, the tools and resources below are available.

## 1. Find the brand

Call **`list_my_brands`** to list the user's brands and get each one's `slug`.
- If there's exactly one brand, use it.
- If there are several, ask the user which brand (by name) to apply.
- The `slug` is how every other tool/resource addresses the brand.

## 2. Pull the brand kit

Call **`get_brand_kit`** with the chosen `slug` for the full structured kit:
color palette, typography, icon set, logo URL, positioning statement, and the
brand's style rules. Read it before changing any files so the result actually
matches the brand.

TasteMaker renders ready-to-merge tokens **per framework**. Call
**`list_token_targets`** to see what's available, then read
**`brand://{slug}/tokens/{target}`** for the right one. Targets include:
- **`css`** — neutral CSS custom properties (`--brand-*` + semantic `--color-*`).
  Works in any stack; the safe default.
- **`tailwind`** — Tailwind v4 `@theme` block. (`tailwind-v3` for v3 `theme.extend`.)
- **`shadcn`** — shadcn/ui `:root` semantic variables.
- **`radix`** — Radix Themes accent-scale override (`--accent-9`) + `<Theme>` props.
- **`dtcg`** — a **W3C DTCG** design-tokens JSON. This is the canonical file and
  the **bring-your-own** payload: if the project's stack isn't listed above, read
  `dtcg` and translate it into the project's convention.

## 3. Detect the project's styling stack, then apply

Inspect the repo before writing anything, pick the matching `target`, and adapt
to what's there rather than imposing a new system:

- **Tailwind** → `tailwind.config.*` with `theme.extend` ⇒ `tailwind-v3`;
  `@import "tailwindcss"` + `@theme` in CSS ⇒ `tailwind`. Merge into the theme.
- **shadcn/ui** (`components.json` + `--primary`/`--foreground` in globals) ⇒
  read `shadcn` and merge into the `:root` block of `globals.css`.
- **Radix Themes** (`@radix-ui/themes`) ⇒ read `radix`; apply the `--accent-9`
  override after `@radix-ui/themes/styles.css`. (Radix **Primitives** only ⇒ use
  `css` or `tailwind`.)
- **Plain CSS / CSS Modules / vanilla** ⇒ read `css` and add the custom
  properties to the global stylesheet.
- **Anything else** (CSS-in-JS, MUI, Chakra, SCSS, …) ⇒ read **`dtcg`** and
  translate it into that system's token convention, preserving its naming.

Prefer the **`apply_brand_kit`** MCP prompt when available — pass `target` if you
already know the stack (or let it default to `auto`); it runs this whole flow and
applies the brand without trampling existing styles.

## 4. Show your work

Summarize what you changed (which files, which tokens), call out anything you
mapped by hand for a non-Tailwind stack, and point the user at the public brand
page or PDF guide if they want the full reference. Don't overwrite a project's
existing design tokens silently — explain the swaps.
