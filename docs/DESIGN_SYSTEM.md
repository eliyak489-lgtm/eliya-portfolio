# Design System

Dark interface. Large imagery. Minimal UI. Lots of spacing. Elegant typography. Subtle animation.

The content should always be the hero.

## Color Palette

A subtle orange & teal split tone — Eliya's favourite grade, carried into the site (chosen 2026-12-17). Shadows lean teal, highlights lean warm, the accent is a muted amber. Keep it gentle: low saturation and low contrast between hues; never push it into a strong, obvious teal/orange look. Never use saturated colors unless media requires it.

Implemented tokens in `src/styles/global.css` (names are historical: `--blue*` hold the amber accent):

| Token | Value | Role |
| --- | --- | --- |
| `--dark` | `#121516` | page background, teal-leaning charcoal |
| `--dark2` | `#1A1D1E` | secondary background |
| `--dark3` | `#222728` | cards and surfaces |
| `--white` | `#F0E6D8` | primary text, warm cream |
| `--gray` | `#A2A3A0` | secondary text, soft grey |
| `--blue` | `#B98463` | accent, muted amber |
| `--blue-light` | `#CF9F7F` | accent hover |

The light "Behind the Lens" band uses warm sand `#DCCAB3` with a darker amber `#6E4A33` for its accent. Every text colour passes WCAG AA on its background; check contrast when adding a new pairing.

## Typography

Elegant, minimal. Implemented with the Inter typeface (see `src/layouts/BaseLayout.astro`).

## Buttons

Rounded. Minimal. Simple. High contrast.

## Motion

Slow. Smooth. Natural. Never distracting.

**Preferred:** fade, reveal, parallax, soft hover.

**Avoid:** bounce, spin, elastic, flashy transitions.

Section-by-section behavior:

- Sections reveal slowly.
- Cards lift subtly.
- Logo carousel scrolls continuously.
- Videos autoplay muted.
- Hover interactions are subtle.
- Everything should remain performant.
