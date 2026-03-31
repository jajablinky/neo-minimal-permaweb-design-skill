# Neo-Minimal Permaweb — design guide

Companion reference for `SKILL.md`. Load when the task needs deeper rationale or checklists.

## Principles

- **Light-first:** default surfaces are white or near-white; color earns its place.
- **Border-led:** structure comes from 1px rules and dividers, not elevation or radius.
- **Single accent family:** one of red, blue, or green per screen or flow—not a rainbow.

## Anti-patterns

- Rounded cards as the default layout primitive
- Primary buttons that are solid brand fills on every screen
- Multiple font families or weight explosion beyond 400/500
- Dense drop shadows, glassmorphism, or neon glow
- Uppercase labels and monospace for non-code UI

## Component stance

Treat UI kits as **scaffolding**: strip radius and shadow, neutralize chroma on chrome (tabs, inputs, buttons), and merge adjacent bordered areas so dividers do not double up.

## Three.js

Reserve for identity moments (mark, loader, hero artifact). Keep geometry and materials restrained; match the flat UI rather than contrasting with glossy 3D.
