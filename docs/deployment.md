# Deployment

This project is designed for Git-based deployment to Cloudflare Workers static assets from the GitHub repository `pc-org`.

## Branch strategy

- `main` → staging/preview
- `production` → production

Regular development is completed and tested on `main`. Only reviewed changes from `main` should be merged into `production`.

Before connecting the repository to Cloudflare Workers Builds, ensure both branches exist in GitHub and select `production` explicitly as the production branch.

## Cloudflare Workers Builds setup

Use one assets-only Worker connected to the GitHub repository. This keeps production and preview deployments together while maintaining a clear branch boundary.

Configure the project as follows:

| Setting | Value |
| --- | --- |
| GitHub repository | `pc-org` |
| Production branch | `production` |
| Non-production preview branch | `main` |
| Build command | `npm run build` |
| Deploy command | `npx wrangler deploy` |
| Production custom domain | `polarcanvas.org` |
| Staging address | Workers preview URL for `main` |

The project requires Node.js 22.12.0 or later, as declared in `package.json`. The `wrangler.jsonc` file deploys `./dist` as static assets with preview URLs enabled. No Cloudflare adapter, Worker entry point, Pages Functions, database, backend, secrets or project-specific environment variables are required.

### Branch controls

- Set `production` as the production branch.
- Configure `main` as the non-production preview branch.
- Connect `polarcanvas.org` only to the production deployment.
- Never connect `polarcanvas.org` to `main`.
- Review the `main` preview before merging into `production`.
- Merge only tested code into `production`.
- Merge every production hotfix back into `main` to prevent branch drift.

## Release flow

1. Develop and validate changes on `main`.
2. Push `main` to GitHub.
3. Review the Cloudflare Workers preview deployment.
4. Merge the tested `main` branch into `production`.
5. Push `production` to GitHub.
6. Verify the production deployment and `polarcanvas.org`.

## References

- [Astro deployment guide](https://docs.astro.build/en/guides/deploy/)
- [Cloudflare Workers static assets](https://developers.cloudflare.com/workers/static-assets/)
- [Wrangler configuration](https://developers.cloudflare.com/workers/wrangler/configuration/)
- [Cloudflare Workers preview URLs](https://developers.cloudflare.com/workers/versions-and-deployments/preview-urls/)
