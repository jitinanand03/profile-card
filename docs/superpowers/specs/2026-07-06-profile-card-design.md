# Profile Card — Design Spec
**Date:** 2026-07-06

## Overview
A single `index.html` profile card for Jitin Anand. Self-contained, no build step.

## Content
- **Name:** Jitin Anand
- **Bio:** Full-stack developer who loves building elegant, accessible web experiences.
- **Social links:** GitHub, LinkedIn, Twitter/X (placeholder `#` hrefs)

## Structure
```
<html data-theme="light|dark">
  <body>
    <button id="theme-toggle" aria-label="Toggle dark mode">
    <main>
      <article role="region" aria-label="Profile card">
        <img alt="Jitin Anand avatar">
        <h1>Jitin Anand</h1>
        <p>Bio text</p>
        <nav aria-label="Social links">
          <a href="#" aria-label="GitHub profile">   <!-- SVG icon -->
          <a href="#" aria-label="LinkedIn profile"> <!-- SVG icon -->
          <a href="#" aria-label="Twitter profile">  <!-- SVG icon -->
        </nav>
      </article>
    </main>
  </body>
</html>
```

## Dark Mode
- CSS custom properties (`--bg`, `--surface`, `--text`, `--muted`, `--accent`, `--shadow`) defined on `:root` and overridden on `[data-theme="dark"]`
- JS toggles `data-theme` on `<html>` and persists choice to `localStorage`
- On load, reads `localStorage` preference (falls back to `prefers-color-scheme`)

## Styling
- Card: `border-radius: 1.25rem`, `box-shadow` using `--shadow`, `max-width: 420px`
- Transitions: `background-color 0.3s ease, color 0.3s ease, box-shadow 0.3s ease` on body and card
- Font sizes via `clamp()` for fluid responsiveness
- Avatar: circular, 96px, gradient placeholder background
- Social icon links: `48px` tap targets, hover scale transform

## Accessibility
- All interactive elements are native `<button>` and `<a>` — keyboard-navigable by default
- Focus rings via `:focus-visible` (not suppressed)
- `aria-label` on every icon link (no visible text) and on the toggle button
- `aria-pressed` on toggle button reflecting current state
- `<article role="region" aria-label="Profile card">` for landmark navigation
