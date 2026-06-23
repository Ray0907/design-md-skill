# Geist Design System — Fallback Reference

Use this file only when fetching `vercel.com/design.md` or `vercel.com/design.dark.md` fails.
Always prefer fetching the live URLs for the most up-to-date tokens.

Live URLs:
- Light: https://vercel.com/design.md
- Dark:  https://vercel.com/design.dark.md

---

## Light Theme (vercel.com/design.md)

```
Background:    #ffffff / #fafafa
Primary text:  #171717
Secondary:     #4d4d4d
Border/stroke: #e6e6e6 (gray-200)
Accent blue:   #006bff
Error:         #ea001d
Success:       #00a63e
Font:          Geist Sans (UI), Geist Mono (code/data)
```

## Dark Theme (vercel.com/design.dark.md)

```
Background:    #000000
Primary text:  #ededed
Secondary:     #a0a0a0
Border/stroke: #1a1a1a (gray-200)
Accent blue:   #006efe
Error:         #e2162a
Font:          Geist Sans (UI), Geist Mono (code/data)
```

## Shared Tokens

```
Radius:    sm=6px  md=12px  lg=16px  full=9999px
Heights:   sm=32px  md=40px  lg=48px
Spacing:   4 / 8 / 12 / 16 / 24 / 32 / 40 / 64 / 96px
Motion:    cubic-bezier(0.175,0.885,0.32,1.1) — 150ms state / 200ms popover / 300ms overlay
Shadow card (light): 0 2px 2px rgba(0,0,0,0.04)
Shadow card (dark):  0 1px 2px rgba(0,0,0,0.16)
Shadow popover:      0 1px 1px rgba(0,0,0,0.02), 0 4px 8px -4px rgba(0,0,0,0.04), 0 16px 24px -8px rgba(0,0,0,0.06)
```

## Typography Scale

```
Headings (weight 600, tight tracking):
  heading-72: 72px / -4.32px letter-spacing
  heading-48: 48px / -2.88px
  heading-36: 36px / -1.8px
  heading-24: 24px / -0.96px
  heading-20: 20px / -0.6px
  heading-16: 16px / -0.32px
  heading-14: 14px / -0.28px

Labels (weight 400, single-line UI text):
  label-20 / label-16 / label-14 / label-12
  + mono variants: label-14-mono, label-12-mono

Copy (weight 400, taller line-height for prose):
  copy-24 / copy-20 / copy-16 / copy-14 / copy-13
  + mono variants

Buttons (weight 500):
  button-16 / button-14 / button-12
```

## Design Principles

- Minimal and high-contrast: whitespace, restrained color, content on neutral surfaces
- Gray scale encodes hierarchy: 1000 = primary, 900 = secondary, 700 = disabled
- Accent is for semantic state and primary action only — not decoration
- Never mix rounded and sharp corners; never use more than 2 font weights per view
- Never remove focus outlines without a visible replacement
- Focus ring: 0 0 0 2px <background>, 0 0 0 4px #006bff (light) / #006efe (dark)
