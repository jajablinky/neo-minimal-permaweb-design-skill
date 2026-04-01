# Neo-Minimal Permaweb Guide

Function and form intertwined. Light-first. Minimal by default.

## 1) Route and Aesthetic References for Styling Guidance

Use these live routes and reference systems as **styling and behavior references only**, not as required pages to generate:

- `Luma` from `shadcn/ui` should also be used as an aesthetic reference for overall polish, restraint, spacing, and compositional feel.
- `https://ao.arweave.net/#/delegate`
- `https://ao.arweave.net/#/mint`
- `https://ao.arweave.net/#/read`
- `https://ao.arweave.net/#/read/<slug>`

These references should inform visual language, spacing, hierarchy, interaction patterns, and general UI tone. They are **not mandatory destinations, required flows, or required page types** in generated output.

If a generated app does not need mint, read, or delegate-style pages, do not create them. Only borrow from them where stylistically relevant.

---

## 2) Foundation

- Use `shadcn/ui` for core UI primitives, accessibility, and component structure.
- Treat `shadcn/ui` as the foundation, not the final visual style.
- All `shadcn/ui` components should be restyled to match this neo-minimal Permaweb guide.
- Do not rely on default `shadcn/ui` styling decisions if they conflict with this system.
- This guide overrides default `shadcn/ui` radius, shadows, spacing feel, color use, and component presentation.
- Use `Luma` from `shadcn/ui` as an additional aesthetic guide for refinement, restraint, layout rhythm, and overall interface feel.

---

## 3) Core Visual Direction

- Prioritize light mode and high legibility.
- Keep surfaces clean, low-noise, and structured.
- Let spacing, hierarchy, and contrast carry the design.
- Build interfaces that feel calm, precise, and fast.
- Minimal by default. Decorative treatment should be rare.
- Do not use shadows in the app UI.
- Shadows may be used very sparingly only for things like tooltips, where layering clarity truly requires it.
- Use no border radius anywhere.
- Prefer clean structure over decorative containers.
- Dashboards can rely more heavily on borders/separators; non-dashboard views should use fewer, more intentional divider moments.
- Use spacing as a primary grouping tool outside dashboards; avoid soft card-like layouts while keeping divider density low.
- The interface should feel flat, crisp, and gridded.
- Do not overlap borders. Borders should align cleanly and resolve into a clear single edge.
- Avoid doubled lines, stacked outlines, or competing border intersections.

---

## 4) Typography Rules

- Only use one font to start: `DM Sans, sans-serif`
- Do not introduce any additional fonts unless explicitly instructed to do so.
- Do not use monospace fonts anywhere unless specifically requested.
- Do not use uppercase typography as a default style.
- Prefer sentence case and natural casing throughout the interface.
- Allowed font weights only:
  - `400` regular
  - `500` medium
- Never use bold or extra-bold (`600+` disallowed).

Suggested hierarchy:
- Section titles: 16–24px, 500
- Supporting copy: 13–16px, 400
- Data headers/meta: 12–13px, 400
- Key values/row labels: 13–15px, 500
- Micro text/actions: 10–12px, 400–500

Typography should feel quiet, flat, and highly readable.

---

## 5) Neutral-Only Color System

Use grayscale + neutral tones only.

Neutral usage rules:
- Do not use chromatic accent colors (no red, blue, green, purple, orange, etc.) in UI surfaces, controls, icons, or typography.
- Keep the interface fully neutral-first and neutral-only.
- Do not use color as the default background for buttons.
- Buttons should be white or neutral by default.
- Use hierarchy, spacing, borders, icon shape, and typography (400/500) to communicate emphasis instead of color.
- Status and semantic moments should remain neutral and rely on copy, iconography, and structure.

The overall UI should read as strictly neutral, never color-led.

---

## 6) Blog / Reading UX Contract

For blog-like or editorial apps, `#/read` and `#/read/<slug>` should act as reference points only.

Suggested patterns:
- Narrow, centered reading column.
- Clear metadata stack.
- Strong spacing rhythm.
- High readability with restrained emphasis.
- Accessible interactions for links and focus states.

Do not force blog pages into apps that do not need them. Only apply these patterns when an editorial or reading experience is actually part of the product.

---

## 7) Graphics, Imagery, and Motion Surfaces

- Use `three.js` when creating logos, custom graphics, visual scenes, or image-like motion elements for the app.
- Logos should be created with `three.js` when custom branded motion or visual identity is needed.
- If branded visual assets do not exist yet, generate tasteful placeholder visuals, abstract forms, or mock logos that fit the system.
- Mock content is acceptable when needed to complete the composition or demonstrate the interface.
- Any generated logo or visual should follow the same neo-minimal rules:
  - light-first
  - flat and restrained
  - neutral-only (no chromatic accents)
  - no unnecessary glow, bloom, or dramatic effects
  - no rounded, soft, inflated visual language
- Moving logos or animated visual marks should feel precise, quiet, and structural rather than flashy.
- Motion graphics should support the identity of the product without overpowering the interface.
- Prefer wireframe, line-based, grid-based, typographic, field-based, or simple geometric motion systems over decorative 3D spectacle.
- Keep these visuals neutral-only so they feel integrated with the interface system.
- `three.js` visuals should feel like part of the product system, not like a separate landing-page gimmick.

---

## 8) Animation Guidance

Animation should be restrained and purposeful:
- Animate only for clarity, feedback, or spatial continuity.
- Reduce or remove animation on high-frequency interactions.
- Prefer `transform` and `opacity`.
- Avoid layout-heavy animation.
- Avoid flashy entrances.
- Use subtle press feedback only where helpful.
- Respect reduced-motion settings.

Timing guidance:
- Press feedback: `100–160ms`
- Tooltips/popovers: `125–200ms`
- Dropdowns/selects: `150–250ms`
- Modals/drawers: `200–500ms`
- Keep most UI transitions under `300ms`
- Prefer strong `ease-out` for entering interactions

Motion should never make the interface feel ornamental.

---

## 9) Layout and Separation Rules

- Use separators intentionally where they improve clarity.
- Dashboard layouts: prefer hard dividers, table rules, panel lines, and shared section borders.
- Non-dashboard layouts: avoid excessive hard dividers; default to spacing rhythm and introduce separators only at key transitions.
- If pieces of content belong together, use subtle structural cues first; add borders when separation needs to be explicit.
- Use gaps when content is distinct, and as a primary structure in non-dashboard pages.
- Favor table-like, list-like, and grid-aligned organization when appropriate.
- Panels, rows, tabs, and sections can feel connected through shared borders, especially in dashboard/data-heavy surfaces.
- Avoid floating-card-heavy compositions unless explicitly needed.
- If cards are used, keep them sparse, anchored, and flat.
- Do not overlap borders between adjacent elements.
- When two bordered elements meet, resolve them into a single clean divider rather than doubled edges.

---

## 10) Button and Control Rules

- Buttons should default to white or neutral backgrounds.
- Do not use filled chromatic button backgrounds.
- Use borders, text contrast, and layout placement to establish emphasis.
- Keep icons inside controls neutral.
- Keep controls flat and crisp.
- Use no border radius on buttons, inputs, panels, tabs, or containers.
- Inputs, search bars, tabs, and table controls should feel integrated into page structure (border-led in dashboards, lighter framing elsewhere).
- Avoid nested border treatments that create heavy or overlapping outlines.

---

## 11) How `shadcn/ui` Should Be Adapted

- Remove default rounded corners and use no border radius.
- Remove default shadows except possibly very subtle tooltip shadows when necessary.
- Keep button backgrounds neutral by default and avoid chromatic fills.
- Use layout structure first, then borders/separators as needed (heavier in dashboards, lighter in non-dashboard views).
- Keep typography constrained to `DM Sans` and weights `400` and `500`.
- Do not default to uppercase labels, tabs, buttons, or metadata.
- Keep badges, buttons, tabs, and icons fully neutral.
- Make components feel flatter, more gridded, and more architectural than stock `shadcn/ui`.
- Prefer connected panel systems and shared borders in dashboards; for non-dashboard pages, use more open composition with selective separators.
- Ensure border systems resolve cleanly without overlapping strokes.
- Use `Luma` from `shadcn/ui` as an aesthetic reference for calm polish and compositional refinement, but still follow this guide when conflicts arise.

---

## 12) Build Contract

When generating new screens or components:
1. Use the canonical routes as **style references only**.
2. Do not force creation of mint, delegate, read, or article pages unless the product actually needs them.
3. Use `shadcn/ui` for component foundations, accessibility, and behavior where helpful.
4. Use `Luma` from `shadcn/ui` as an additional aesthetic reference for the interface.
5. This guide overrides the default visual styling of `shadcn/ui` components.
6. When `shadcn/ui` defaults conflict with this system, follow this guide.
7. Enforce typography limits (`400/500` only).
8. Use only `DM Sans` to start unless instructed otherwise.
9. Do not use uppercase typography by default.
10. Keep the neo-minimal, light-first aesthetic.
11. Do not use shadows in the app UI, except very sparingly for tooltips if necessary.
12. Use no border radius anywhere.
13. Use a neutral-only system with no chromatic accent colors.
14. Do not use color-filled button backgrounds.
15. Keep buttons, surfaces, icons, badges, and status moments neutral.
16. Use layout, borders, spacing, and type hierarchy for emphasis instead of color.
17. Dashboard screens: use borders and separators as a primary organizational system.
18. Non-dashboard screens: prefer spacing rhythm first, then add occasional dividers for key structure.
19. Do not overlap borders; resolve adjacent borders into a single clean edge.
20. Use `three.js` for logos, custom moving graphics, generated images, or animated visual identity when needed.
21. Mock content, placeholder logos, or abstract branded imagery may be created where real assets do not yet exist.
22. Any `three.js` output should remain minimal, structural, and aligned with the flat border-based visual system.
23. Preserve readability and hierarchy over decoration.
24. Prefer flat, structured, restrained layouts; apply denser border grids in dashboards and lighter separation in non-dashboard contexts.

---

## 13) Acceptance Checklist

- [ ] Uses canonical routes as styling reference only
- [ ] Does not force mint, delegate, or read pages unless needed
- [ ] `shadcn/ui` is used only as a foundation where helpful
- [ ] `Luma` from `shadcn/ui` is used as an additional aesthetic reference
- [ ] Default `shadcn/ui` styling has been overridden to match this guide
- [ ] Light mode prioritized
- [ ] Uses only `DM Sans` to start unless instructed otherwise
- [ ] No monospace fonts unless specifically requested
- [ ] No font weight above 500
- [ ] No uppercase typography by default
- [ ] No border radius
- [ ] No shadows in the app UI, except possibly very subtle tooltip shadows when necessary
- [ ] UI uses neutral-only tones with no chromatic accent colors
- [ ] Buttons are neutral by default, not color-filled
- [ ] Icons, badges, tabs, and status styling remain neutral
- [ ] Emphasis is achieved with structure, borders, spacing, and type hierarchy
- [ ] Dashboard screens use stronger border/separator systems where appropriate
- [ ] Non-dashboard screens keep divider usage minimal and intentional
- [ ] Borders do not overlap or double up
- [ ] Blog/read patterns are only used when relevant
- [ ] `three.js` is used for logos or custom graphics when appropriate
- [ ] Mock content or placeholder brand visuals are acceptable when needed
- [ ] Generated visuals remain minimal, restrained, and system-consistent
- [ ] Motion is subtle, functional, and accessibility-safe
