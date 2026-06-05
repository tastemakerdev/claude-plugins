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

For ready-to-merge tokens, read the brand's token resources:
- **`brand://{slug}/tokens.css`** — neutral CSS custom properties
  (`:root { --color-...: ... }`). Works in any stack; the safest default.
- **`brand://{slug}/tailwind`** — Tailwind theme tokens, for Tailwind projects.

## 3. Detect the project's styling stack, then apply

Inspect the repo before writing anything, and adapt to what's there rather than
imposing a new system:

- **Tailwind** (`tailwind.config.*` or `@theme` in CSS) → merge the
  `brand://{slug}/tailwind` tokens into the theme; map brand colors/fonts to the
  project's token names.
- **Plain CSS / CSS Modules / vanilla** → add the `tokens.css` custom properties
  to the global stylesheet and reference the variables.
- **CSS-in-JS, Radix, shadcn/ui, MUI, Chakra, etc.** → translate the
  `tokens.css` variables into that system's theme/token convention (e.g. a theme
  object, Radix accent scale, or shadcn `:root`/`.dark` vars). Preserve the
  project's existing structure; only swap in the brand's values.

Prefer the **`apply_brand_kit`** MCP prompt when available — it packages the
brand and instructs the agent to apply it without trampling existing styles.

## 4. Show your work

Summarize what you changed (which files, which tokens), call out anything you
mapped by hand for a non-Tailwind stack, and point the user at the public brand
page or PDF guide if they want the full reference. Don't overwrite a project's
existing design tokens silently — explain the swaps.
