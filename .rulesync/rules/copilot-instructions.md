---
targets:
  - copilot
root: true
description: 'project directions'
globs:
  - '**/*'
---

# Sheldonhull.com

This is a blog and digital garden.
Astro builds the site.
Netlify hosts it.

## Commands

```sh
mise install          # Install project tools
mise run init         # Install dependencies and Git hooks
mise run serve        # Start the Astro development server
mise run build        # Build to .artifacts/public
mise run preview      # Preview the production build
mise run check        # Run linters
mise run fmt          # Fix formatting
mise tasks ls         # List tasks
```

Use mise tasks for project commands.
The checked-in Yarn release installs dependencies from `yarn.lock`; Aube runs package scripts.
Keep `yarn.lock` consistent with dependency changes.
Keep the Node pins in `mise.toml` and `.node-version` aligned; Aube reads the latter.
Linting uses boot's shared configurations and Vale styles in `~/.config/hk`.

## Architecture

- Astro 5, MDX, Tailwind CSS 4, and the Netlify adapter.
- Posts: `src/content/posts/{year}/`.
- Notes: `src/content/notes/development/`.
- Content schema: `src/content/config.ts`.
- Site metadata: `src/config/site.ts`.
- MDX components are auto-imported by `src/plugins/mdx-auto-imports.ts`.
- Put post images in `public/posts/{year}/images/`, prefixed with the post slug.
- Keep `static/images/`: legacy posts still reference it.
- Netlify sets `DEPLOY_PRIME_URL` for deploy previews.
- Builds may need `GITHUB_TOKEN` to avoid GitHub API rate limits when fetching gists.

## Validation

Run `mise run build` for site changes and `mise run check` for linting.
Use `mise run echo-debug` to inspect runtime versions and Git status.
