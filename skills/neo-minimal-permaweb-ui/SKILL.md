---
name: neo-minimal-permaweb-ui
description: Use this skill when designing or generating app UI, dashboards, editorial pages, or product interfaces that should follow the Neo-Minimal Permaweb visual system.
---

# Neo-Minimal Permaweb UI

Use this skill when generating interfaces that should feel flat, precise, light-first, border-led, and structurally minimal.

## Core requirements

- Use `shadcn/ui` as a structural foundation when helpful, but override its default styling.
- Use only `DM Sans` to start unless explicitly instructed otherwise.
- Use only font weights `400` and `500`.
- Do not use uppercase typography by default.
- Do not use monospace fonts unless explicitly requested.
- Do not use border radius.
- Do not use shadows in the app UI, except possibly very subtle tooltip shadows when needed.
- Use borders and separators as the primary layout system.
- Do not overlap borders. Resolve adjacent borders into a single clean divider.
- Keep color usage very restrained.
- Do not use filled accent-color buttons by default.
- Buttons should usually be white or neutral.
- If accent color is used, choose only one family per interface: red, blue, or green.

## Accent families

- Red: `#CD0D34`, `#FD9069`, `#FFCDCD`, `#FFE4E4`
- Blue: `#0072C8`, `#BDC9FF`, `#CDECFF`, `#E4F4FF`
- Green: `#008F20`, `#D3FF8C`, `#CDFFD9`, `#E4FFEA`

Use darker shades for small emphasis; lighter shades only for subtle support states.

## Layout rules

- Prefer dividers, rules, and borders over soft containers.
- Use borders to separate related content.
- Use gaps only when content is meaningfully distinct.
- Favor table-like, list-like, and grid-aligned compositions.
- Avoid floating-card compositions unless explicitly appropriate.

## Typography

- Font stack: `DM Sans, sans-serif`
- Hierarchy: section titles 16–24px / 500; body 13–16px / 400; metadata 12–13px / 400; key values and row labels 13–15px / 500; micro 10–12px / 400–500

## `shadcn/ui` adaptation

- Remove rounded corners, default shadows, and default filled primary buttons.
- Reduce color in tabs, badges, buttons, and icons; connect regions with shared borders.
- Aim flatter and more architectural than stock `shadcn/ui`.

## Graphics and logos

- Use `three.js` for logos, branded motion, and custom visual identity surfaces when needed.
- Keep generated visuals minimal, structural, and integrated with the product system—avoid bloom, glow, or inflated 3D styling unless explicitly requested.

## Reference routes

Use these as styling references only:

- `https://ao.arweave.net/#/delegate`
- `https://ao.arweave.net/#/mint`
- `https://ao.arweave.net/#/read`
- `https://ao.arweave.net/#/read/<slug>`

Do not force those page types into the output unless actually needed.

## When responding

1. Start from a light-first, neutral interface.
2. Use `shadcn/ui` only as structure; override defaults to match this system.
3. Keep color restrained and controls neutral; borders as the primary layout language.
4. Use `three.js` for logos or branded motion when appropriate.
5. Preserve clarity and hierarchy over decoration.

## Output expectation

Generated UI should feel flat, precise, calm, structural, minimal, and editorial where relevant—never soft, bubbly, or overly decorative.
