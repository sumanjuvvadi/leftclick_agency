# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Multi-page marketing website for LeftClick, an AI automation agency. Static HTML files with embedded CSS and JavaScript — no build step, no bundler, no npm packages.

- **Live Site**: https://leftclick-agency.netlify.app
- **Hosting**: Netlify

## Architecture

Each page is a self-contained HTML file with all CSS in `<style>` and all JS in `<script>` tags — no external stylesheets or script files. There are only 4 content files:

- `index.html` — Main landing page (hero, case studies, process, services overview)
- `services.html` — Detailed services with pricing tiers
- `about.html` — Company story, founder profiles, timeline
- `contact.html` — Contact form and booking info

**Key architectural constraint**: Keep this single-file-per-page pattern. Never introduce build tools, bundlers, or separate CSS/JS files.

The `netlify.toml` has a catch-all redirect (`/* → /index.html` with status 200). This means any unmatched route serves the landing page rather than a 404.

## Deployment

```bash
netlify deploy --prod    # Production deploy
netlify deploy           # Preview deploy
```

Requires Netlify CLI (`npm install -g netlify-cli`) and authentication (`netlify login`).

## Git Workflow

Feature branches use `feature/` prefix (e.g., `feature/services-page`).

**CRITICAL**: Feature branches sometimes use `index.html` as their working file during development. After merging, always verify `index.html` still contains the main landing page (title: "LeftClick | AI Automation Agency"), not the feature content. If overwritten, restore from the pre-merge commit and move feature content to its dedicated file.

## Design System

| Token | Hex | Usage |
|-------|-----|-------|
| Black base | `#000000` | Background |
| Dark gray | `#0a0a0a`, `#111111` | Cards, sections |
| Emerald primary | `#10b981` | Accents, CTAs |
| Emerald light | `#34d399` | Hover states |
| Emerald dark | `#059669` | Active states |

- **Font**: Inter (Google Fonts CDN), weights 300-800, letter-spacing `-0.03em`
- **Corner radii**: Squared/luxe aesthetic — `4px`, `6px`, `8px`. Never use rounded pills.
- **Logo**: Plain text "LeftClick" where "Click" is emerald green (`#10b981`)

## Cross-Page Patterns

All pages share these embedded JS features:
- Scroll-triggered reveal animations via `IntersectionObserver`
- Animated counters with `easeOutQuart` easing (trigger on scroll into view)
- Mouse-following cursor glow effect (desktop only)
- Scroll progress indicator in header
- Smooth scroll navigation

Test scroll animations after any content changes — adding/removing sections can break observer triggers.

## External Dependencies

- **Calendly**: Booking links use `calendly.com/leftclick-meeting-30` (referenced across all pages)
- **Google Fonts**: Inter font family via CDN
- No npm packages or build dependencies

## Common Modifications

- **Change colors**: Search for hex codes `#10b981`, `#34d399`, `#059669` across all files
- **Update Calendly link**: Search and replace `calendly.com/leftclick-meeting-30` across all files
- **Update pricing**: In `services.html`, find `.pricing-section` — tiers use `.pricing-name`, `.pricing-amount`, `.pricing-features`
- **Add/remove services**: In `services.html`, each category has `.services-detail-grid` containing `.service-detail-card` elements
