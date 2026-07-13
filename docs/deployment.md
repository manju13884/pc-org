# Deployment

This project is designed for Git-based deployment to Cloudflare Pages from the GitHub repository `pc-org`.

## Branch strategy

- `main` → staging preview
- `production` → production

Regular development is completed and tested on `main`. Only reviewed changes from `main` should be merged into `production`.

Before connecting the repository to Cloudflare Pages, ensure both branches exist in GitHub and select `production` explicitly as the production branch. The current local branch should also be renamed to `main` before the first push if it still uses another name.

## Recommended Cloudflare Pages setup

Use one Cloudflare Pages project. This is the simpler and safer option for the current static website because it keeps production and preview deployments together while maintaining a clear branch boundary.

Configure the project as follows:

| Setting | Value |
| --- | --- |
| GitHub repository | `pc-org` |
| Framework preset | Astro |
| Production branch | `production` |
| Preview branch | `main` |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Root directory | Repository root |
| Production custom domain | `polarcanvas.org` |
| Staging address | Cloudflare preview URL for `main` |

The project requires Node.js 22.12.0 or later, as declared in `package.json`. Use a compatible Node 22 version in Cloudflare Pages. No Cloudflare adapter, Wrangler configuration, Pages Functions, database, backend, secrets or project-specific environment variables are required for this static build.

### Branch controls

- Set `production` as the production branch.
- Enable preview deployments for `main`.
- Connect `polarcanvas.org` only to the production deployment.
- Never connect `polarcanvas.org` to `main`.
- Review the `main` preview before merging into `production`.
- Merge only tested code into `production`.
- Merge every production hotfix back into `main` to prevent branch drift.

## Alternative: two Pages projects

An alternative configuration would use:

- `pc-org-staging`, built from `main`
- `pc-org-production`, built from `production`

This adds separate project configuration and operational overhead without a current technical need. It may become useful later if staging requires a separate custom domain, access controls or deployment settings.

## Release flow

1. Develop and validate changes on `main`.
2. Push `main` to GitHub.
3. Review the Cloudflare Pages preview deployment.
4. Merge the tested `main` branch into `production`.
5. Push `production` to GitHub.
6. Verify the production deployment and `polarcanvas.org`.

## References

- [Astro deployment guide](https://docs.astro.build/en/guides/deploy/)
- [Cloudflare Pages build configuration](https://developers.cloudflare.com/pages/configuration/build-configuration/)
- [Cloudflare Pages Git integration](https://developers.cloudflare.com/pages/configuration/git-integration/)
- [Cloudflare Pages preview deployments](https://developers.cloudflare.com/pages/configuration/preview-deployments/)
