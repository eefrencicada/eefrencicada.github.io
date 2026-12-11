# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v.1.0.0] — 2026-12-10

First official release. Production build of the portfolio, published
at https://eefrencicada.github.io — a single-file site presenting a
hybrid professional profile: software engineering as the core
discipline, energy and environmental technology as the
specialization, and HVAC field operations as the application domain.

### Added

- Single-file portfolio: HTML structure, stylesheet and behaviour
  module in one self-contained `index.html`. No frameworks, no
  build step, no external runtime dependencies; total transfer
  size ≈ 135 KB in three requests.
- Cinematic typewriter intro: the document opens on a black
  viewport, the headline is typed character by character, the
  final period blinks exactly three times, and the interface is
  then revealed, with a timed fallback that guarantees the reveal.
- Scroll-linked headline: once the intro completes, scrolling
  down deletes the headline and scrolling up re-types it; at the
  top of the page it is always complete. Small gaps close one
  character at a time with a slightly jittered cadence (the feel
  of a held backspace key); large gaps — fast scrolls — close
  word by word (the feel of Ctrl+Backspace). A caret marks the
  text frontier while the headline is incomplete.
- Reload restart: the browser's automatic scroll restoration is
  disabled, so reloading the page always restarts from the top
  with the intro sequence playing from the beginning.
- Hero background: matrix-style glyph rain on canvas (Orbitron,
  brand red) with two-layer parallax, a minimal scroll-hint
  indicator, and a marquee of core technologies.
- Project catalogue of twelve entries rendered from a single
  data source (`PROJECTS`): the MATERIA module set for HVAC site
  work, the Vaylin daily panel, an ESP32 environmental station
  and the Dark Side line (hand tracking, KDE customization).
- Structured data: `schema.org/Person` (JSON-LD) with identity,
  occupation, education and `sameAs` profile links.
- Accessibility: a screen-reader-only copy of the full headline
  (the typed spans are `aria-hidden`), visible `:focus-visible`
  states for links and buttons, and full honouring of
  `prefers-reduced-motion` across every animated system.
- Designed Open Graph image (1200 × 630) with matching Twitter
  card metadata for social sharing.
- Continuous validation: a GitHub Actions workflow runs
  html-validate (recommended ruleset) on every push and pull
  request.

### Changed

- Design system "Beryllium Rojo" formalised as the site's visual
  contract: pure black `#000000`, brand red `#e10600` and white,
  with yellow `#ffc400` reserved for status signalling. Design
  tokens — spacing scale, corner radii, stacking scale, shared
  easing — are centralised in `:root`, and the stylesheet is
  organised in ten documented sections with a single
  declaration-order convention.
- Behaviour module organised as named systems (`initIntro`,
  `initMarquee`, `initReveal`, `initRain`, `initScrollEffects`,
  `initScrollTypewriter`) started from a short bootstrap, with
  every timing and tuning value centralised in a named `CONFIG`
  object. The entire codebase — markup, stylesheet, scripts and
  documentation — is in English.

### Security

- Strict Content Security Policy delivered via meta tag:
  `default-src 'none'`, with SHA-256 hashes for the four inline
  blocks (one stylesheet, two scripts, one JSON-LD data block).
  Only same-origin images and fonts are permitted; connections,
  forms and plugins are denied by default.
- Injection-safe rendering: all dynamic content (project
  catalogue, marquee) is built exclusively with DOM APIs and
  `textContent`; the codebase contains zero uses of `innerHTML`.
  External links carry `rel="noopener noreferrer"` under a
  `strict-origin-when-cross-origin` referrer policy.

*This release supersedes all internal pre-release builds; the
detailed development history is recorded in the project lab
report.*
