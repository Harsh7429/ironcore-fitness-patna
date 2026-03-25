# IronCore Fitness Website Plan

## Goal Description
Build a premium, high-converting, mobile-first static website for "IronCore Fitness", a gym based in Patna, Bihar, India. The website needs to incorporate strong local SEO, a modern dark-theme design with neon accents, smooth animations, and comprehensive sections to drive membership conversions.

## Design Inspiration & System
**Inspiration:** High-end global gyms (Equinox, Gold's Gym) emphasizing bold typography, dramatic lighting in photography, high contrast, and energetic micro-interactions.
**Color Palette:**
- Primary Background: #0a0a0a (Almost Black)
- Secondary Background: #1a1a1a (Dark Grey)
- Accent Color 1: #ccff00 (Neon Green) - Primary CTA
- Accent Color 2: #ff5500 (Neon Orange) - Highlights/Secondary CTA
- Text: #ffffff (White), #a0a0a0 (Light Grey for paragraphs)

**Typography:**
- Headings: 'Teko' or 'Oswald' or 'Montserrat' for bold, impactful statements.
- Body text: 'Inter' or 'Roboto' for clean readability.

## Proposed Changes
### Base Project Settings
#### [NEW] `d:/Projects/IronCore Fitness/index.html`
- Full semantic HTML structure.
- Local SEO meta tags (Title: "Best Gym in Patna | IronCore Fitness | Join Now", Meta Description, Local Business Schema).
- Integration of Google Fonts, FontAwesome for icons.

#### [NEW] `d:/Projects/IronCore Fitness/style.css`
- CSS variables for theme setup.
- Utility classes for layout (Flexbox/Grid).
- Specific section styling (Hero with overlay, Stats, Product Cards, Testimonials).
- Animations (Scroll reveals, Parallax, Button hovers, Sticky Header).

#### [NEW] `d:/Projects/IronCore Fitness/script.js`
- Scroll observer for staggered reveal animations.
- Number counter logic for stats section.
- Mobile navigation toggle.
- Sticky navbar style switch on scroll.

## Verification Plan
### Manual Verification
- View `index.html` in browser.
- Validate responsive design using browser dev tools (mobile, tablet, desktop).
- Test all links, buttons, and mobile menu.
- Verify animations trigger correctly on scroll.
- Check SEO meta tags and structural semantic HTML.
