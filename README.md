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
| Performance       | Total transfer size ≈ 135 KB, three requests, no render-blocking assets. |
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

## 4. Content maintenance

Project entries are maintained in a single location: the `PROJECTS` catalogue
at the end of `index.html`, documented in place with its data schema. To
publish a project, populate its fields, set `status` to `"live"` and provide
the repository and/or demo URLs, then deploy. No other file requires changes.

## 5. Deployment

**Platform:** GitHub Pages, repository `eefrencicada.github.io` (selected over
Cloudflare Pages, Netlify and site builders for zero cost, permanence, HTTPS by
default and proximity to the source repositories it presents).

```bash
# One-time publication
git clone https://github.com/eefrencicada/eefrencicada.github.io
cp -r Developer-Portfolio/* eefrencicada.github.io/
cd eefrencicada.github.io
git add . && git commit -m "feat: publish portfolio v.1.0.0" && git push
```

Subsequent updates are deployed with a standard commit and push. An optional
custom domain (e.g. via Cloudflare Registrar) can be attached at any time
without affecting the GitHub Pages URL.

## 6. Security

The site is hardened at the level a static host permits:

- **Content Security Policy (strict):** delivered via meta tag with
  `default-src 'none'` and SHA-256 hashes for the four inline blocks
  (one stylesheet, two scripts, one JSON-LD data block). Only same-origin images and fonts are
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
- **Transport:** enable **"Enforce HTTPS"** in the repository settings
  (Settings → Pages) immediately after publication.
- **Platform limitation (documented):** GitHub Pages does not allow
  custom response headers, therefore `frame-ancestors` /
  `X-Frame-Options` cannot be configured on this host. If clickjacking
  protection becomes a requirement, the site can be placed behind
  Cloudflare without structural changes.

## 7. Quality assurance

The site is certified at production level (re-certified 2026-12-10 for
v.1.0.0): 62/62 dynamic tests in
a real Chrome engine — intro sequence, responsive behaviour across eight
viewports (320 × 568 to 1920 × 1080), collision detection, performance budget,
a scroll-linked headline battery (prefix integrity, full deletion beyond the
range, word-wise deletion on fast jumps, reload restart, reduced-motion
immunity), a security battery (CSP integrity, injection surface) and a
zero-error console audit — and 14/15 static checks (structure, anchors,
metadata, WCAG contrast). The single documented observation concerns the brand
red on black (4.23:1), which satisfies WCAG AA for large text; the colour is a
fixed element of the design system. In addition, every push runs the
**Validate** GitHub Actions workflow (html-validate, recommended ruleset),
which currently reports zero findings.

---

*Author: Efren Cigala — [github.com/eefrencicada](https://github.com/eefrencicada)*
