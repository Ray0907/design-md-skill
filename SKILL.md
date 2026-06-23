---
name: design-md
triggers:
  - design-md
description: |
  Apply a design.md design system when building UI. Trigger whenever the user wants to build
  UI with a specific design system, mentions design.md, vercel.com/design.md,
  designsmd.vercel.app, Geist, or says things like "use Vercel design style", "apply this
  design system", "use this design.md", "help me pick a design from the gallery", "build UI
  with these tokens", or provides a design.md URL alongside a UI request. Also trigger when
  the user describes a visual style, shares a Figma file, or wants any design spec turned
  into UI. Fetches or generates design tokens, then applies them faithfully as the single
  source of truth for all color, typography, spacing, radius, shadow, and component decisions.
---

## What Is design.md

`design.md` is a machine-readable YAML-frontmatter file that encodes a complete design system.
Any site can expose one at `/design.md` (light) and `/design.dark.md` (dark). The gallery at
`designsmd.vercel.app` curates 156+ ready-made ones across aesthetic categories.

---

## Step 1 — Identify the Design Source

### A — User provides a design.md URL
Fetch it directly. Go to Step 2.

### B — User wants Vercel / Geist
Fetch both in parallel:
- Light: `https://vercel.com/design.md`
- Dark:  `https://vercel.com/design.dark.md`

Ask which theme to apply if not specified. If both fetches fail, load
`references/geist.md` as fallback. Go to Step 2.

### C — User wants to browse the gallery (or has no design in mind)

Do this proactively — do not just tell the user to go browse themselves.

1. Fetch `https://designsmd.vercel.app/` and read the full category + entry list
2. Ask the user: "What kind of aesthetic or vibe are you going for?"
   Give examples from actual gallery categories: Dark, Minimal, Bold, Brutalist, Organic,
   Healthcare, Finance, Gaming, Music, Editorial, Fashion, etc.
3. Based on their answer, pick 3-5 matching systems and show:
   - Name + one-line description (e.g. "3D viewport: studio grey, mesh cyan, normal magenta")
   - Category
4. Once the user picks one, fetch its page:
   `https://designsmd.vercel.app/design/{category}--{slug}`
   The full design.md YAML + markdown is embedded in the page. Parse it. Go to Step 2.

**URL slug format**: category and name lowercased, spaces to hyphens.
Examples:
- `https://designsmd.vercel.app/design/dark--3d-sculpt`
- `https://designsmd.vercel.app/design/minimal--ai-labs`
- `https://designsmd.vercel.app/design/bold--arcade-neon-pop`

Always fetch the gallery fresh — the count may have grown beyond 156.

### D — User describes a style (no URL, no gallery pick)
1. Synthesize a design.md-compatible spec from their description or reference images
2. Use the gallery YAML frontmatter format (see Step 2 below)
3. Show the spec to the user for confirmation before building

### E — User provides a Figma file URL
Use the Figma MCP to extract tokens directly:

1. Call `get_variable_defs` with the file key and a node ID from the URL to get all
   Variables (colors, spacing, radius, etc.)
2. Call `search_design_system` with queries like "color", "spacing", "typography" to
   get styles and component specs from the file's linked libraries
3. If the file has no variables, call `get_design_context` on a representative node
   to extract visual specs from the design itself
4. Map the extracted values into design.md YAML format (see Step 2)
5. Show the synthesized spec to the user for confirmation. Go to Step 2.

---

## Step 2 — Parse the Tokens

### Gallery format (designsmd.vercel.app — YAML frontmatter)
```yaml
---
name: System Name
description: Short aesthetic description
colors:
  primary: "#0F1112"       # primary text / foreground
  secondary: "#6F7478"     # secondary text
  tertiary: "#00A36C"      # accent / CTA
  neutral: "#FAFAF8"       # page background
  surface: "#FFFFFF"       # card / panel background
  on-primary: "#FFFFFF"    # text on primary-colored surfaces
typography:
  display:
    fontFamily: IBM Plex Sans
    fontSize: 3.5rem
    fontWeight: 500
    letterSpacing: "-0.02em"
  h1:
    fontFamily: IBM Plex Sans
    fontSize: 2rem
    fontWeight: 500
  body:
    fontFamily: IBM Plex Sans
    fontSize: 0.95rem
    lineHeight: 1.6
  label:
    fontFamily: IBM Plex Mono
    fontSize: 0.72rem
rounded:
  sm: 3px
  md: 5px
  lg: 8px
spacing:
  sm: 8px
  md: 16px
  lg: 32px
components:
  button-primary:
    backgroundColor: "{colors.tertiary}"    # {token.ref} resolves to actual value
    textColor: "{colors.on-primary}"
    rounded: "{rounded.md}"
    padding: 12px 20px
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    rounded: "{rounded.lg}"
    padding: 24px
---
```

Resolve all `{token.ref}` references before applying.

### Geist / vercel.com format (flat markdown token list)
Extract: color names + hex values, typography scale (size/weight/letter-spacing),
spacing scale, border-radius sizes, shadow definitions, motion easing + durations.
See `references/geist.md` for the full token structure.

---

## Step 3 — Apply Tokens as Source of Truth

Every color, size, and spacing value in the UI must trace back to the token sheet.

### Colors
- `colors.primary` / `gray-1000` → primary text, headings
- `colors.secondary` / `gray-900` → secondary text, captions
- `colors.tertiary` → accent, CTA buttons, links
- `colors.neutral` / `background-100` → page background
- `colors.surface` / `background-200` → card / panel surfaces
- Semantic: error = red accent, success = green, warning = amber, info = blue

### Typography
- `display` / `heading-*` → hero and page headings
- `h1`-`h3` / `heading-*` → section headings
- `body` / `copy-*` → paragraph text
- `label` / `label-*` → UI labels, metadata, captions
- Load specified font families from Google Fonts / CDN if not system fonts

### Spacing and Layout
- Use `spacing.sm/md/lg` or scale steps only — no invented intermediate values
- Within a component: smallest steps; between sections: largest

### Components
- Apply component specs directly after resolving `{token.ref}` values
- For Geist: component heights are sm=32px, md=40px, lg=48px

### Interactive States
- Hover: one step lighter/darker on the gray or accent scale
- Focus ring: `0 0 0 2px <background>, 0 0 0 4px <tertiary>` — always visible
- Disabled: secondary color at reduced opacity

---

## Step 4 — Implement

Declare tokens as CSS custom properties at `:root`:

```css
:root {
  --color-bg: #fafaf8;
  --color-text: #0f1112;
  --color-accent: #00a36c;
  --color-surface: #ffffff;
  --font-sans: 'IBM Plex Sans', sans-serif;
  --font-mono: 'IBM Plex Mono', monospace;
  --radius-sm: 3px;
  --radius-md: 5px;
  --radius-lg: 8px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 32px;
}
```

Token audit before finishing:
- [ ] No magic hex values outside the token sheet
- [ ] Typography uses spec sizes and families, not browser defaults
- [ ] Spacing follows the scale
- [ ] Hover / focus / disabled states handled
- [ ] WCAG AA contrast: 4.5:1 body text, 3:1 large text / UI components
