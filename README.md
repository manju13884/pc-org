# pc-org

The source project for [polarcanvas.org](https://polarcanvas.org).

## Purpose

A sustainability-focused packaging knowledge and corporate website for Polar Canvas.

## Technology

- Astro
- TypeScript
- Plain CSS
- Cloudflare Workers static assets
- GitHub

The project is a static Astro site. Production builds are generated in `dist/`.

## Requirements

- Node.js 22.12.0 or later
- npm

## Local development

```sh
npm install
npm run dev
```

The local development site is available at `http://localhost:4321` by default.

## Production build

```sh
npm run build
```

## Preview build

Run the production build first, then start the local preview server:

```sh
npm run build
npm run preview
```

## Branch strategy

- `main` — testing and staging
- `production` — live production

Cloudflare Workers Builds should deploy `main` as the staging/preview environment and `production` as the live production environment. The `polarcanvas.org` custom domain must point only to the production deployment.

## Cloudflare Workers Builds

Configure the connected Git repository with:

| Setting | Value |
| --- | --- |
| Production branch | `production` |
| Non-production preview branch | `main` |
| Build command | `npm run build` |
| Deploy command | `npx wrangler deploy` |

The Worker is assets-only. Its configuration serves the generated `./dist` directory and does not include Worker code, Pages Functions, backend services or environment variables.

For a complete local build followed by deployment, use:

```sh
npm run deploy
```

## Release workflow

1. Develop and test on `main`.
2. Push `main`.
3. Verify the Workers preview deployment.
4. Merge `main` into `production`.
5. Push `production`.
6. Verify the live website.

Detailed deployment guidance and release checks are available in [docs/deployment.md](docs/deployment.md) and [docs/release-checklist.md](docs/release-checklist.md).
Testing preview deployment
