# Core Design System Specification

> [!NOTE]
> Synced read-only from `alejandrocuba/repo-scaffolding-sync`. Project identity, token roles & approved exceptions live in root `DESIGN-SYSTEM.md` (inherits core, overrides defaults). Concrete token values live exclusively in CSS (e.g., `src/styles/tokens.css`).

## 1. Perf & Rendering

- Off-screen/heavy sections: `content-visibility: auto` + `contain-intrinsic-size` (`lh`/`rem`); isolate components w/ `contain: layout style paint`.
- Discrete transitions (`display: none`, `<dialog>`, `popover`): `transition-behavior: allow-discrete` + `@starting-style`.

## 2. Animation & Interaction

- Compositor-only: animate `transform` (incl. `translate`/`rotate`/`scale`) & `opacity`; ban layout triggers (`width`/`height`/margins/offsets).
- Timing: `<300ms`; `cubic-bezier(0.4, 0, 0.2, 1)` or `linear()`/spring.
- `prefers-reduced-motion`: scale/shorten via `--animation-reduced` (don't flat-disable all motion).
- States: `:focus-visible` w/ `outline` + `outline-offset` (never `outline: none` w/o visible alt); `:user-invalid`/`:user-valid` (no premature load errors); `:has()` for parent state styling (avoid JS classes).

## 3. Layout & Viewports

- Logical props (`inline-size`, `block-size`, `margin-inline`, `padding-block`, `inset-inline-start`) over physical props (RTL/i18n).
- Components: `@container` queries (`container-type: inline-size|size`, `cqi`/`cqb`) over viewport media queries.
- Grid (2D) + `subgrid` (`grid-template-rows: subgrid`) for sibling card alignment; Flexbox (1D); spacing via `gap`.
- Viewports: `dvh`/`dvw`/`dvb`/`dvi`; ban `100vw` (use `100%` or `100dvw` to prevent horizontal overflow).
- Scroll stability: `scrollbar-gutter: stable`.

## 4. Typography

- Units: `rem`/`em` (ban `px` font sizes); fluid `clamp()` combining `rem` + `cqi`/`vw` w/ `max <= 2.5 * min` (WCAG 1.4.4 200% zoom).
- Text boxes: ban fixed `height`/`block-size` (use `min-block-size`, WCAG 1.4.12); cap body measure `max-inline-size: 60ch`–`70ch`.
- Unitless `line-height`: `1.5`–`1.6` body, `1.2`–`1.3` headings.
- Wrapping: `text-wrap: balance` (headings `<4` lines, never on boxed elements w/ bg/border) & `text-wrap: pretty` (paragraphs); never on `*`.
- CLS-free fallbacks: pair brand fonts w/ `font-size-adjust: from-font` (`cap-height from-font` caps, `ch-width from-font` mono) + metric-calibrated `@font-face` fallbacks (`size-adjust`, `ascent-override`, `descent-override`, `line-gap-override`, `font-display: swap`) + generic family (`sans-serif|serif|monospace`).
- Type craft: `font-variant-numeric: lining-nums tabular-nums` on prices/metrics/tables; verify weights/italics exist; keep thin-stroke display faces large on clean backgrounds; disable colliding ligatures.

## 5. Accessibility & HTML

- Semantic HTML5 (`<main>`, `<section>`, etc.) + valid ARIA; no duplicate IDs, nested interactives (`<button>` in `<a>`), or invalid DOM parenting.
- Forms: explicit `<label>` + valid `autocomplete`.
- Mobile touch targets: `>= 44px x 44px`.
- Contrast: WCAG 2.2 AA (`>= 4.5:1` body, `>= 3:1` headings/UI borders).
- Forced Colors: usable under `@media (forced-colors: active)`; use `border`/`outline` w/ system keywords (`CanvasText`, `LinkText`, `ButtonText`, `Highlight`), never rely solely on `background-image`/`box-shadow`/gradients.

## 6. Theming & Dark Mode

- Anti-FOUC: `<meta name="color-scheme" content="light dark">` in `<head>` + brief inline blocking script reading `localStorage`.
- `:root` `color-scheme: light dark`; semantic tokens via `light-dark()` + media query/`@supports` fallback; local subtree override (`color-scheme: dark`) as needed.

## 7. Media & Assets

- CLS: explicit `width`/`height` or `aspect-ratio` on `<img>`; `object-fit: cover|contain` (no distortion).
- LCP: hero/above-the-fold eager + `fetchpriority="high"`/`preload`; off-screen `loading="lazy"`.
- Formats: AVIF/WebP over JPEG/PNG.
- App icons (Level 1 PWA): ship `favicon.svg`, `apple-touch-icon.png` (`180x180`), `192x192` + `512x512` (`purpose: "any"`), and opaque `512x512` (`purpose: "maskable"`, mark centered in 80% safe zone); never combine `"any maskable"`.

## 8. Governance, Tokens & Discrepancies

- Tokens: concrete values (hex colors, font stacks, spacing, radii, shadows) live exclusively in the project's CSS token file (e.g., `src/styles/tokens.css`). Reference semantic token names in `DESIGN-SYSTEM.md` without duplicating CSS values; no unauthorized ad-hoc styles/colors/fonts.
- Precedence: local `DESIGN-SYSTEM.md` overrides §9 defaults (zero silent regressions on existing repos).
- Discrepancies: if existing repo tokens/styles conflict w/ §9 or brand rules are missing/ambiguous, **never silently alter them** — report to developer and propose resolution options (`register approved exception` | `migrate to on-brand alternative` | `keep as-is`).
- Context inference: infer project archetype (editorial/portfolio vs web app/PWA/tool) from repo codebase.

## 9. Anti-Slop Defaults & Brand Hygiene

- **Fonts (Google Fonts OFL only for new/custom fonts)**: ban generic/AI defaults as primary brand faces across all archetypes (`Inter`, `Roboto`, `Poppins`, `Montserrat`, `Open Sans`, `Lato`, `Arial`, `Helvetica`, `Space Grotesk`, `DM Sans`, `DM Serif`, `Playfair Display`, `Cormorant Garamond`, `Fraunces`, `Archivo`, `IBM Plex`, `system-ui`); ban decorative monospace micro-labels (real code/data uses a deliberate Google Font monospace).
- **Color clichés**: ban purple/violet/blue-purple gradients; cream/beige + terracotta/orange; black + single neon/acid/bright-red/vermilion pop.
- **Layout clichés**: ban uniform rounded-card+soft-shadow per section; colored side-bar on every card; blanket frosted glass; centered-everything symmetry; dense thin-ruled newspaper columns; tiny uppercase kicker above every heading; boilerplate hero skeleton (top-left logo, kicker, giant H1, para, CTA); uniform rounded image tiles; 1 colored word per headline. Commit to deliberate hierarchy/asymmetry.
- **Emojis, Icons & Logos**: never autonomously insert emojis (as UI icons/decor) or invent/place brand logos; use consistent SVG icons. Add emojis/specific logos only when explicitly requested by user — ask user first if needed. Ban generic smiling-at-laptop stock photos.
- **Copy (EN; apply semantically across languages)**: ban AI clichés in generated copy/placeholders (`Elevate`, `Unlock`, `Transform`, `Empower`, `Discover`, `Welcome to`, `Seamless`, `Curated`, `Journey`, `Solutions`, `Game-changing`).
