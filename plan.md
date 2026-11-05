# Wyn Muyano Portfolio — Approved Design Record

The project blueprint is confirmed. This record captures the approved implementation direction without reopening planning.

## Design direction

- **Design movement:** Editorial minimalism with high-fashion art direction and a tactile, quiet luxury sensibility.
- **Core principles:** Strong typographic contrast, asymmetrical composition, generous negative space, and purposeful motion.
- **Color philosophy:** Warm beige makes the portfolio feel human and tactile; charcoal and black create editorial contrast; muted brass provides a single subtle signature accent.
- **Layout paradigm:** A magazine-like vertical rhythm with offset columns, oversized typography, and image-led project spreads rather than centered product grids.
- **Signature elements:** Oversized serif display type, circular orbit badge, and thin mono utility labels.
- **Interaction philosophy:** Motion is restrained and useful: imagery eases forward on hover, links reveal underlines, and content enters with a soft editorial lift.
- **Animation:** Scroll reveals use short, low-distance transitions. The orbit badge rotates slowly. Reduced-motion users receive the same content without animation.
- **Typography system:** Playfair Display carries the editorial voice; DM Sans carries body copy; DM Mono handles utility labels and metadata.
- **Brand essence:** Thoughtful digital experiences for modern brands that want clarity with character. Personality: precise, warm, assured.
- **Brand voice:** Clear and intimate, with lines such as “Thoughtful structure. Distinctive feeling.” and “For brands with something worth saying.”
- **Wordmark & logo:** A compact WM monogram split by a warm brass slash.
- **Signature brand color:** Muted brass `#C6A36A`.

## Project structure

- `index.html` — accessible single-page content and semantic sections.
- `src/styles.css` — responsive design system, editorial layout, responsive breakpoints, and motion.
- `src/main.js` — mobile nav, scroll reveals, and active section state.
- `public/manus-routes.json` — managed route declaration for the home page.
- `server.mjs` — zero-dependency static server for Preview and publication.
- `TODO.md` — source requirements and delivery outcomes.
