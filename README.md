# eteethbrush-astro

A clean, modern product website for an electric toothbrush, built with Astro and TypeScript.

## Tech stack

- Astro 5 — static-first web framework
- TypeScript — strict type checking
- pnpm — package management
- Prettier — consistent formatting

## Getting started

Requirements: Node.js 20.19+ or 22.12+, and pnpm 9+.

```bash
corepack enable
pnpm install
pnpm dev
```

Open http://localhost:4321.

## Scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Start the local development server |
| `pnpm build` | Build the production site into `dist/` |
| `pnpm preview` | Preview the production build |
| `pnpm check` | Run Astro and TypeScript diagnostics |
| `pnpm format` | Format project files with Prettier |
| `pnpm format:check` | Check formatting |

## Structure

```
src/
  layouts/       Shared HTML document layout
  pages/         File-based routes
  styles/        Global styles and design tokens
public/          Static assets
.github/
  workflows/     Continuous integration
```

## Deployment

This is a static Astro site. Connect the GitHub repository to Vercel, Cloudflare Pages, or Netlify:

- Install command: `pnpm install`
- Build command: `pnpm build`
- Output directory: `dist`

Set the production site URL in `astro.config.mjs` before launch to enable canonical URLs.

## Environment variables

Copy `.env.example` to `.env` when adding integrations. Never commit real secrets. Only variables intentionally exposed to the browser should use Astro's `PUBLIC_` prefix.
