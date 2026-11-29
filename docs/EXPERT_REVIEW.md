# Expert review: notes from a web specialist (2026-11-26)

Source: a 4:13 WhatsApp video (`~/Downloads/WhatsApp Video 2026-11-26 at 13.21.55.mp4`)
in which a web specialist scrolls through eliyakapach.com on a laptop and comments.
It was transcribed with whisper (large-v3) and the frames were checked to see what he
points at. **Nothing here is approved.** Each item needs Eliya's go-ahead before work
starts (see `CLAUDE.md`).

## His main message

"Most people don't click." The site sells films, so the films should **play on their
own** (muted, no click) wherever possible: in the grid, in the categories, and early on
the page. The visitor should understand within a second what they are looking at and
what level of work this is.

He also opened some inspiration pages first: an Elementor template called "Producers -
Film & Video" and a "50+ Best Videographers" gallery. In his words, he hadn't seen
anything there that was really killer.

## Points in the order he gave them

| # | Time | Section | What he said | Where in the code |
|---|---|---|---|---|
| 1 | 0:10 | Hero | Opening with a reel that runs through your work is killer. Keep it. | `Hero.astro` |
| 2 | 0:17 | Hero | Write "ELIYA KAPACH", not just "ELIYA". On its own it feels too empty. | `Hero.astro`, wordmark |
| 3 | 0:27 | Hero buttons | Make "Let's Create" the main action: white background, black text, so it stands out in the hierarchy. | `Hero.astro:44-45` (`.hero-btn.primary` is "See Work" today) |
| 4 | 0:47 | Logos | Seeing that you worked with Columbia and other brands only further down is too late. You want to impress fast, so move the logos up near the top. | `index.astro` order: Hero → FilmGrid → **LogoTicker** |
| 5 | 1:05 | Selected Work | Good that the projects are here, since that's what most people care about. Show them wider and give each project room. | `FilmGrid.astro`, `.films-grid--selected` |
| 6 | 1:25 | Selected Work | People don't click, and even while scrolling he couldn't really see the work. Like **Netflix**: hover the mouse and the video opens and plays in a larger preview. | `FilmCard.astro` |
| 7 | 1:54 | Selected Work (alternative) | Even better: each project as an open, already-playing video with explanatory text beside it, seen one by one while scrolling. **5–6 projects**, then a "to all projects" button for anyone who wants more. | `FilmGrid.astro` → a new layout |
| 8 | 2:23 | Projects by Category | The cards feel very small. Give them more room so each one stands out. | `CategoryLinks.astro` |
| 9 | 2:40 | Projects by Category | Show a video in each category (Hotels & Resorts = a hotel video) playing without a click, so a hotel client gets the hotel feeling right away. "In the end this is what you sell." | `CategoryLinks.astro` |
| 10 | 3:21 | Behind the Lens | The most killer section. Put your name as the heading, a warm "Nice to meet you, Eliya Kapach" kind of vibe. | `About.astro` (heading "Behind the Lens") |
| 11 | 3:35 | Contact form | It should catch the eye more: a killer photo of you, with the form on its left or right. | `ContactForm.astro` |
| 12 | 3:55 | FAQ | Push it to the end: the form first, then the FAQ. | `index.astro`: About → **FAQ → ContactForm** today |
| 13 | 4:00 | Global CTA | An always-visible button, "Your next project" / "Let's Create", like the one in the hero. | Nav / new sticky button |

## Triage

### A. Small, can be done right away once approved
> **Status (2026-11-29):** built, verified at 1440/375, committed and pushed to `main`.
> Points 3, 4, 10, 12 and 13 are done. The nav button fades in after 60px of
> scrolling and is hidden while the mobile menu is open. The About heading is now
> "Nice to meet you. I'm Eliya Kapach."
- **3: "Let's Create" as the primary button.** Swap which button is primary (white background, black text). Pure CSS and markup, about 2 lines.
- **12: FAQ after the form.** Swap two lines in `index.astro`.
- **13: Persistent CTA.** A "Let's Create" button in the nav, visible at all times (desktop and mobile). Must not cover the hero pause button or the video modal.
- **10: About heading.** "Behind the Lens" → for example "Nice to meet you. I'm Eliya Kapach." Copy follows `docs/VOICE.md`; positioning stays "Filmmaker" (never "Director").
- **4: Logos higher up.** Move `LogoTicker` straight after the Hero, or into the bottom edge of the hero. This connects to design-review finding 3 (full-screen hero).

### B. Bigger changes (a redesign of a section, so a mockup first)
> **Status (2026-11-29):** direction (b) approved from a mockup and built
> (`SelectedShowcase.astro`). Still needed from Eliya: a preview loop per project, 2–3
> lines of story per project, and clean frames for Mongolia and Georgia.
- **5 + 7: Selected Work.** Choose one of two directions:
  - (a) A wider grid with bigger cards;
  - (b) His preferred direction: a vertical showcase of 5–6 projects, each a large muted video playing on its own with 2–3 lines of story beside it, then "All Projects →". This also solves design-review finding 6 (thin stories).
- **6: Netflix-style hover preview.** If we keep a grid, the video plays on hover. On mobile there is no hover, so it plays when the card enters the screen.
- **8 + 9: Bigger categories with a playing video.**
- **11: Form with a large photo.** A two-column layout, photo on one side and form on the other.

### C. Conflicts with decisions already made (Eliya decides)
- **2: "ELIYA" → "ELIYA KAPACH".** Option A (approved and live) uses the "ELIYA" wordmark and forbids recreating the mark in type. Possible paths:
  - (1) Keep it as it is;
  - (2) Add "KAPACH" as small spaced-out type under the wordmark (not as a copy of the wordmark);
  - (3) A full "ELIYA KAPACH" wordmark file from Eliya, if one exists.
- **6/7 and mobile:** the "no titles on mobile Selected Work" decision still stands. A new layout with text beside each video changes it, so it needs a clear decision.

### D. Needs material from Eliya
- **Short preview loops (needed for 6, 7, 9):** 6–10 seconds each, no sound, exported from Resolve. YouTube can't serve a clean silent preview (branding, heavy load, no autoplay on mobile).
  - Target: H.264 MP4 plus WebM, 1280px wide, about 1–2 MB each, with a poster frame.
  - Needed for: 5–6 Selected Work projects and one per category (4).
  - Without these files, points 6/7/9 can't be built properly.
- **A strong photo of Eliya (for 11)**, preferably landscape or tall, different from the About photo.
- **Story text (for 7 and 10):** 2–3 facts per project (location, what the challenge was, what came out of it).

## Proposed order (recommendation, not approved)
1. Batch A (small, immediate win): 3, 12, 13, 10, 4.
2. Decision on 2 (the name in the hero).
3. A mockup of the new Selected Work (7) plus categories with video (9), while Eliya prepares the loops.
4. Build B once the loops arrive.
