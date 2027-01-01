# Design System Specification

> [!IMPORTANT]
> Extends [Core Design System Specification (DESIGN-SYSTEM.core.md)](DESIGN-SYSTEM.core.md).
> Visual identity, token roles, art direction, and approved exceptions. All concrete CSS values (hex colors, font stacks, spacing, radii, shadows) live exclusively in `src/styles/tokens.css` — never duplicate them here. Local rules override core defaults; on discrepancies, ask the developer before altering existing styles.

## 1. Visual Direction & Brand Identity

- **Feeling (3 words)**: `[word, word, word]`
- **What we are NOT**: `[e.g., corporate, cutesy, generic SaaS]`
- **References & Inputs**: `[Figma links, mood board notes, structural references, or designer comments]`
- **Do's & Don'ts**:
  - **Do**: `[Core visual/layout signature moves]`
  - **Don't**: `[3 things that would break this identity]`

## 2. Typography (Google Fonts OFL)

- **Heading Font**: `[Font Name — weights, Google Fonts / self-hosted WOFF2]`
- **Body Font**: `[Font Name — weights, Google Fonts / self-hosted WOFF2]`
- **Code / Data Monospace (if needed)**: `[Deliberate Google Font mono, e.g. JetBrains Mono / Azeret Mono]`
- **Fallback Calibration**: `[font-size-adjust: from-font + @font-face overrides]`
- **Type Gotchas**: `[e.g., use body font or lining-nums tabular-nums for prices; min display size; ligature flags]`

## 3. Color Palette Tokens

Define concrete values with `light-dark()` (plus media query / `@supports` fallbacks) in `src/styles/tokens.css`. Document only semantic roles here:

- **Background**: `--color-bg`
- **Surface**: `--color-surface`
- **Text**: `--color-text`, `--color-text-muted`
- **Main Brand**: `--color-primary`
- **Accent**: `--color-accent`
- **Supporting**: `--color-support`

## 4. Art Direction, Media & Iconography

- **Photography / Visuals**: `[Lighting, contrast, cropping, texture, color grading — no stock clichés]`
- **Icons**: `[SVG icon library/stroke weight; no autonomous emojis]`
- **Logo Usage**: `[Asset paths, clearspace, light/dark variants, misuse rules]`

## 5. Voice & Copy Rules

- **Tone**: `[Concise description of how the brand speaks]`
- **Project Vocabulary**: `[Preferred terms / additional banned terms]`

## 6. Component Patterns & Approved Exceptions

- **Custom UI Patterns**: `[Navigation, cards, interactive widgets, layout signature moves]`
- **Approved Core Exceptions**: `[List any intentionally retained font/color/layout that overlaps DESIGN-SYSTEM.core.md §9]`
