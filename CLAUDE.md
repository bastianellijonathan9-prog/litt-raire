# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static HTML portfolio website for Jonathan Bastianelli, a French poet, storyteller, and musician. No build system, no dependencies, no compilation step.

## Running the Site

```bash
python3 -m http.server
```

Then open `http://localhost:8000` in a browser. Alternatively, open `index.html` directly.

## Architecture

Two interconnected HTML files with all CSS embedded in `<style>` tags:

- **index.html** — Main landing page: navigation, hero, biography, poem extracts, upcoming books, events, contact.
- **poemes.html** — Full poem collection (60 poems) with a table of contents; poems have anchor IDs linked from `index.html`.
- **portrait.jpg** — Author portrait used in the about section.

## Design System

All styling lives inline in each file's `<style>` block. Key CSS variables (defined in `:root`):

| Variable | Role |
|---|---|
| `--fond` | Background (limestone) |
| `--terra` | Terra cotta accent |
| `--ocre` | Ocre accent |
| `--azur` | Azure accent |
| `--texte` | Body text color |

Fonts loaded from Google Fonts CDN: **Playfair Display** (headings), **EB Garamond** (body), **Cormorant Garamond** (accents).

Responsive breakpoints: 900px, 700px, 480px.

## Content Updates

All content is hardcoded HTML — editing text, poems, or book info means editing the HTML directly. Poems in `poemes.html` use `id` attributes (e.g., `id="poeme-title"`) that `index.html` links to via fragment URLs (`poemes.html#poeme-title`).
