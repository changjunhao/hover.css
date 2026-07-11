# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-07-11

### Added

- **110 hover effects** across 7 categories:
  - 2D Transitions (29): grow, shrink, pulse, float, sink, skew, wobble, buzz, and more
  - Background Transitions (18): fade, sweep, bounce, radial, shutter effects
  - Border Transitions (17): border-fade, hollow, trim, ripple, outline, underline, overline
  - Shadow and Glow (7): shadow, glow, float-shadow, box-shadow effects
  - Speech Bubbles (8): bubble and bubble-float effects for all directions
  - Icons (27): icon-back, icon-spin, icon-drop, icon-fade, icon-grow, icon-bob, and more
  - Curls (4): curl effects for all corners
- **CSS Custom Properties** for easy customization (durations, colors, sizes)
- **Native CSS nesting** (`&` selector) — no preprocessor required
- **`@layer` cascade management** for predictable specificity
- **Inline SVG icons** — no FontAwesome dependency
- **`prefers-reduced-motion`** accessibility support built-in
- **Modular architecture** — each effect is a standalone CSS file, import only what you need
- **Lightning CSS** build pipeline for minified bundle (`npm run build`)
- **Demo page** with all effects in action (`demo/index.html`)
- Apache 2.0 License
