# Changelog

All notable changes to this project are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [3.0.0] — 2026-12-23
### Changed
- **Research first** — publications now follow the hero; About, Skills and Apps come after.
- Eight papers grouped by theme, each with its main result shown as a figure.
- The intro is shorter, plays once per session, and is skipped on direct links.
- Hero, About, footer and SEO text rewritten around research.

### Added
- **Data & models** section: seven datasets, two models and `sindhinorm`, with size and licence.
- Structured data for the profile, papers and datasets; `robots.txt` and `sitemap.xml`.
- Skip link, and a readable page when JavaScript is off.
- Two arXiv papers and the Sindhi/Urdu tokenization preprint.

### Fixed
- ORCID and Zenodo links pointed at owner-only pages.
- The dead Resume link is now a CV request by email.

## [2.1.0] — 2026-06-30
### Added
- **Theme-aware portrait** — separate photo for light and dark mode, cross-fading on theme switch.
- Readability scrim behind the portrait caption so the stats stay legible over any image.

### Fixed
- **Mobile layout** — removed the large empty gap in the hero, tamed oversized type, and reduced
  section padding for a compact, single-flow scroll.
- **Mobile menu** — the close (✕) control is now above the overlay and reliably dismisses the menu.
- **Desktop navigation** — links are now truly centered between the logo and actions.
- Eliminated horizontal overflow on small screens (≤ 360px).

## [2.0.0] — 2026-06-29
### Added
- **Light / Dark mode** — full design-token swap with system-preference detection, `localStorage`
  persistence, a smooth crossfade, and a sun/moon toggle in the nav.

## [1.0.0] — 2026-06-29
### Added
- **Cinematic rebuild** powered by GSAP, ScrollTrigger, SplitText, and Lenis (all vendored inline):
  - Cinematic preloader with counter, curtain wipe, and SplitText name reveal.
  - Custom magnetic cursor with contextual labels, media awareness, and touch fallback.
  - Sticky, stacked project showcase with 3D phone tilt and per-project ambient tint.
  - Scroll storytelling: hero depth, word-by-word reveals, count-up stats, mouse-reactive portrait.
  - Animated footer wordmark that spreads on scroll.
  - Easter eggs: design grid (`G`), Konami code, logo accent cycle.
- Full `prefers-reduced-motion` support and keyboard accessibility.

## [0.1.0] — 2026-06-28
### Added
- Initial **monochrome editorial** design — Swiss-inspired layout, oversized grotesque typography,
  mono slash-labels, hero, about, services, work, contact, and footer sections.
