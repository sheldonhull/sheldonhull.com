# Sheldonhull.com

Personal blog and digital garden at [sheldonhull.com](https://www.sheldonhull.com).

## Overview

This site has used WordPress, Jekyll, Ghost, Hugo, and Astro.

From 2019 to 2025, it used the [DoIt](https://codeit.suntprogramator.dev/) theme with custom shortcodes, photo galleries, series navigation, and Algolia search.
Mage and Hugo modules handled the build.

Astro replaced Hugo in 2025-2026.
Its stack uses MDX, Tailwind CSS 4, and Netlify.
It has 396 posts and 34 notes.
The move retired the Hugo build, Go tools, and theme vendor directory.

## Stack

- **Framework** - [Astro 5](https://astro.build) with MDX
- **Styling** - [Tailwind CSS 4](https://tailwindcss.com)
- **Deployment** - [Netlify](https://netlify.com)
- **Tool management** - [mise](https://mise.jdx.dev) (aqua backend)
- **Task runner** - [mise](https://mise.jdx.dev)
- **Package scripts** - [Aube](https://github.com/aubepkg/aube); Yarn installs the existing lockfile

## Getting started

```bash
mise install          # Install CLI tools
mise run init         # Install dependencies and Git hooks
mise run serve        # Start dev server
```

## Commands

| Command | Action |
| :--- | :--- |
| `mise run serve` | Start Astro dev server with live reload |
| `mise run build` | Build production site to `.artifacts/public` |
| `mise run preview` | Preview production build locally |
| `mise run init` | Install dependencies and Git hooks |
| `mise tasks ls` | List all available tasks |

## Content

- **Posts**: `src/content/posts/{year}/` - 396 blog posts (2013-2024) as MDX
- **Notes**: `src/content/notes/development/` - 34 technical notes/digital garden
- **Images**: `public/posts/{year}/images/` for post images (2023+), `static/images/` for legacy

MDX components (Gallery, GistWindow, Aside, YouTube, TypeIt, MermaidGraph, etc.) are auto-imported via `src/plugins/mdx-auto-imports.ts`; no manual imports needed.

## Customizations

- Auto-imported MDX components for galleries, code embeds, asciinema, mermaid diagrams
- Series navigation for multi-part posts
- Life RPG achievements page with gamified stats
- Notes section with sticky sidebar navigation
- Liquid glass header with random quotes
- Legacy URL redirects for Jekyll/Hugo era links
