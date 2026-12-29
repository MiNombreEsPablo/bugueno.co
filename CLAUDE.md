# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

`bugueno.co` is a static personal "linktree" page (Pablo Bugueño / MiNombreEsPablo) — a single HTML file with social links, deployed via GitHub Pages (`CNAME` maps the custom domain).

## Development

There is no build system, package manager, or test suite. It's plain static HTML/CSS.

- Preview locally by opening `index.html` directly in a browser, or serving the directory with any static file server (e.g. `python3 -m http.server`).
- Deployment is automatic via GitHub Pages on push to the default branch — no build/deploy commands to run.

## Architecture

- `index.html` — the entire page: profile image/name header, two `ul.links-container` groups (professional: LinkedIn, GitHub; secondary "Elsewhere", i18n key `also`: YouTube, Instagram, Ko-fi), and a footer. All CSS (base reset, `.btn` button styles, theme variables) lives in the `<style>` block; icons are an inline SVG `<symbol>` sprite at the top of `<body>` (use `<svg class="icon"><use href="#i-name"/></svg>`). A small script in `<head>` applies the saved theme and language before first paint; the script at the bottom handles ES/EN and light/dark toggles.
- `img/` — self-hosted avatar (`avatar.webp` for the page, `avatar.png` for the Open Graph image).
- `robots.txt` — allow-all, points to `sitemap.xml`. `favicon.png` — 64px tab icon. `404.html` — custom not-found page. `apple-touch-icon.png` — 180px home-screen icon.
- `studio/` — the page for the app studio Pablo and his brother share, at `bugueno.co/studio/`: one self-contained `index.html` (own CSS, English text with Spanish in `data-es`) and its pictures. It shares the home page's saved `lang`, but has its own look (colours from the logo, Fredoka in `studio/fonts/`) and no dark theme. The studio is called Bug Brothers, `bugbros` for short (handles, addresses, IDs). Its logo is in the page (`#i-bug`) and in `studio/img/logo.svg`. The Impressum is unfinished and hidden; a comment in the file marks it.
- `CNAME` — custom domain (`bugueno.co`) for GitHub Pages.

To add or change a link, edit the `ul.links-container` block in `index.html` directly (icon `<use>` + href); there is no templating.
