# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v.1.0.0] — 2026-12-11

First official release.

### Added

- Single-file professional portfolio (one self-contained
  `index.html`; no frameworks, no build step) with the
  author's hybrid profile: HVAC site supervision, a software
  core, and an energy & environment specialisation. Sections:
  hero, About, What I build, Tech stack, Projects, Education
  and Contact, with the project catalogue maintained as data.
- Cinematic intro on absolute black: the headline
  "Software that touches the physical world." types itself
  with a red caret while red cmatrix rain falls behind the
  hero only; the final period blinks exactly three times and
  the page reveals. A scroll attempt during the intro
  completes it instantly, and the headline stays linked to
  the scroll afterwards (it deletes and re-types as the
  visitor moves through the hero range). The headline box
  reserves its full height at all times, so nothing below it
  ever shifts.
- Sound design with real recordings only, played back
  exactly as recorded (rate 1.0, no filtering, no
  processing). The intro types to a pool of twelve keystrokes
  plus a spacebar sample from a studio recording (Dragon
  Studio via Pixabay) at a human cadence, synchronised
  character by character. The three About cards sound on
  hover with a field recording each — a DeWalt power drill,
  a 1990s Compaq hard drive reading and forest birdsong (all
  CC0 via Freesound) — balanced by per-card playback levels.
  Sound starts only after a user gesture, `m` mutes and
  un-mutes the design, and everything is silent under
  `prefers-reduced-motion`.
- Hardening: strict Content Security Policy with SHA-256
  integrity hashes for every inline block, DOM-API rendering
  throughout (no `innerHTML`), external links with
  `rel="noopener noreferrer"`, EXIF-free images, and a
  measured transfer weight of 300 KB in 3 requests.
- Certification: 95/95 dynamic tests in a local laboratory
  (layout stability, sound behaviour, security, zero console
  errors) plus html-validate with zero findings.
