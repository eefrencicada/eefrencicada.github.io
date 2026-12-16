# Efren Cigala — Professional Portfolio

Static portfolio website of **Efren Cigala**, HVAC Site Supervisor and software
developer based in Monterrey, Mexico. The site presents a hybrid professional
profile — software engineering as the core discipline, energy and environmental
technology as the specialization, and HVAC field operations as the application
domain.

**Live URL:** https://eefrencicada.github.io

[![Validate](https://github.com/eefrencicada/eefrencicada.github.io/actions/workflows/validate.yml/badge.svg)](https://github.com/eefrencicada/eefrencicada.github.io/actions/workflows/validate.yml)

---

## 1. Architecture

The site is delivered as a **single self-contained document** (`index.html`)
containing the full HTML structure, the stylesheet and the behaviour module.
This architecture was selected deliberately:

| Criterion        | Rationale                                                                 |
| ---------------- | ------------------------------------------------------------------------- |
| Zero dependencies | No frameworks, no build step, no external runtime requests.              |
| Durability        | Plain HTML/CSS/JS does not deprecate; the site requires no toolchain maintenance. |
| Performance       | Total transfer ≈ 300 KB across three requests — the document embeds both sound systems; no render-blocking assets. |
| Portability       | The folder can be hosted by any static file server without modification. |

## 2. Project structure

```
Developer-Portfolio/
├── index.html                  # Complete site (structure, styles, behaviour)
├── CHANGELOG.md                # Version history (Keep a Changelog format)
├── .editorconfig               # Formatting contract for editors
├── .github/
│   └── workflows/
│       └── validate.yml        # CI: HTML validation on push / pull request
├── assets/
│   ├── torso.jpg               # Portrait photograph — torso (optimized, 720 × 720)
│   ├── torso.webp              # Portrait photograph, WebP variant
│   ├── og-image.jpg            # Social share image (Open Graph, 1200 × 630)
│   └── fonts/
│       └── Orbitron-Bold.woff2 # Display typeface (WOFF2, preloaded)
└── README.md                   # This document
```

## 3. Design system

- **Palette — "Beryllium Rojo":** pure black `#000000`, brand red `#e10600`,
  white `#ffffff`; yellow `#ffc400` is reserved for status signalling.
- **Typography:** Orbitron (display, self-hosted) and the operating system's
  native UI font stack (body text).
- **Motion:** typed intro sequence, a scroll-linked headline (scrolling
  deletes and re-types the headline, word-wise on fast scrolls), scroll-driven
  reveal, hero parallax and a canvas-based background animation. All motion
  honours `prefers-reduced-motion`. Reloading the page always restarts from
  the top, with the intro sequence playing from the beginning.
- **Sound:** the intro types the headline to real recorded
  keystrokes — a pool of twelve distinct strokes plus the
  spacebar, cut unprocessed from a studio keyboard recording
  (Dragon Studio, via Pixabay), embedded as base64 MP3 and
  decoded with the Web Audio API (no requests, no media
  elements). The
  pool rotates without immediate repetition and the typing
  follows a human cadence — accelerando inside words, a
  pause after spaces, jitter and occasional hesitations —
  so the sequence sounds played, not stamped. Spaces sound
  as the spacebar. The sound belongs to the intro alone: the
  scroll-linked headline deletes and re-types in silence. Browsers
  allow audio only after a user gesture, so the intro is heard
  only if a click, keypress or tap lands while it is typing;
  pressing `m` mutes and un-mutes the design. Sound is disabled
  under `prefers-reduced-motion`. The three About cards each carry
  a field recording in card order — a power drill, a hard drive
  reading and forest birdsong — throttled against fast sweeps
  (a sweep fades the previous recording out instead of stacking
  them) and bound by the same gesture, mute and reduced-motion
  rules.

## 4. Content maintenance

Project entries are maintained in a single location: the `PROJECTS` catalogue
at the end of `index.html`, documented in place with its data schema. To
publish a project, populate its fields, set `status` to `"live"` and provide
the repository and/or demo URLs, then deploy. No other file requires changes.

## 5. Deployment

**Platform:** GitHub Pages, repository `eefrencicada.github.io` (selected over
Cloudflare Pages, Netlify and site builders for zero cost, permanence, HTTPS by
default and proximity to the source repositories it presents).

Publication is made from the maintained project folder as a
signed release — no separate deployment copy exists:

```bash
# Publication of a release (from the project folder)
git add -A && git commit -S -m "v.X.Y.Z — <release title>"
git tag -s v.X.Y.Z -m "v.X.Y.Z — <release title>"
git push origin main --tags
gh release create v.X.Y.Z --title "v.X.Y.Z" --notes "<release notes>"
```

Every commit and tag is GPG-signed, and GitHub Pages rebuilds
the site automatically on each push to `main`. An optional
custom domain (e.g. via Cloudflare Registrar) can be attached at any time
without affecting the GitHub Pages URL.

## 6. Security

The site is hardened at the level a static host permits:

- **Content Security Policy (strict):** delivered via meta tag with
  `default-src 'none'` and SHA-256 hashes for the six inline blocks
  (one stylesheet and five scripts, including the JSON-LD
  data block). Only same-origin images and fonts are
  permitted; network connections, forms, plugins and framing sources
  are denied by default. **Maintenance note:** any modification to an
  inline block invalidates its hash — the certification suite
  (`pruebas.js`) detects mismatches and the hash must be regenerated.
- **Injection surface:** all dynamic content (project catalogue, marquee)
  is rendered exclusively through DOM APIs and `textContent`. The code
  base contains zero uses of `innerHTML`.
- **Link policy:** external links carry `rel="noopener noreferrer"`;
  a `strict-origin-when-cross-origin` referrer policy prevents path
  leakage to third parties.
- **Transport:** HTTPS is enforced in the repository settings
  (Settings → Pages); the site is served over HTTPS only.
- **Platform limitation (documented):** GitHub Pages does not allow
  custom response headers, therefore `frame-ancestors` /
  `X-Frame-Options` cannot be configured on this host. If clickjacking
  protection becomes a requirement, the site can be placed behind
  Cloudflare without structural changes.

## 7. Quality assurance

The site is certified at production level (first official
release, 2026-12-11): 95/95 dynamic tests in
a real Chrome engine — intro sequence, responsive behaviour across eight
viewports (320 × 568 to 1920 × 1080), collision detection, performance budget,
a scroll-linked headline battery (prefix integrity, full deletion beyond the
range, word-wise deletion on fast jumps, reload restart, reduced-motion
immunity), a headline-stability battery (no headline motion at reveal, fixed
lead position during typing, scroll deletion and resize), a sound battery (silent intro before user activation, a rotating pool
of real key samples and the spacebar sample in an activated
intro, verification that the samples play back unprocessed —
playback rate exactly 1.0 and no filter node in their path —
human-cadence typing duration measured over repeated loads, an
intro scroll-skip check, a silent scroll phase,
the `m` mute switch, reduced-motion silence, and the About-card
hover recordings with their per-card identity and retrigger
throttle), a security battery (CSP integrity, injection surface) and a
zero-error console audit — and 14/15 static checks (structure, anchors,
metadata, WCAG contrast). The single documented observation concerns the brand
red on black (4.23:1), which satisfies WCAG AA for large text; the colour is a
fixed element of the design system. In addition, every push runs the
**Validate** GitHub Actions workflow (html-validate, recommended ruleset),
which currently reports zero findings.

## 8. Attributions

The intro's keystroke samples are excerpts of a studio
recording sourced from Pixabay:

- Keystroke pool and spacebar — "Clicking Keyboard ASMR SFX"
  by Dragon Studio, published under the Pixabay Content
  License (free for commercial use; attribution is not
  required and is given voluntarily):
  <https://pixabay.com/sound-effects/film-special-effects-clicking-keyboard-asmr-sfx-356115/>

Twelve distinct strokes were extracted with their full
natural decay (0.55 s windows) and are played back exactly
as recorded — no rate shift, no filtering, no noise
reduction, no equalisation, no levelling. Processed variants
(synthesised, pitch-deepened, noise-reduced, equalised) were
evaluated during development and rejected in listening
tests. The full extraction notes are kept with the project's
laboratory archive.

The hover recordings are likewise Creative Commons 0,
sourced from Freesound: a DeWalt power drill by
NinjaSharkStudios (#566206), a 1990s Compaq hard drive
reading by jaegrover (#262872) and forest birdsong by upkey
(#826326). Each is reproduced trimmed but otherwise exactly
as recorded, through a per-card playback level that balances
the three recordings. (Earlier development builds used other keystroke
recordings; the laboratory archive keeps their licences and
notes.)

---

*Author: Efren Cigala — [github.com/eefrencicada](https://github.com/eefrencicada)*
