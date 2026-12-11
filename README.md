# Thomas Eardley’s portfolio

A static Astro site styled with Tailwind CSS.

## Local development

From the repository root, run `nvm install` and `nvm use` (or install the Node.js version in `.nvmrc`), then `npm ci`.

Run `npm run dev -- --background` to start development. Use `npm run astro -- dev status`, `npm run astro -- dev logs` and `npm run astro -- dev stop` to manage the server.

Run `npm run check` for Astro and TypeScript diagnostics. Run `npm run build` to generate the site in `dist/`. Use `npm run preview` to serve the production build locally.

## Cloudflare Pages

1. Choose your GitHub repository. For a new repository, create it empty. From the portfolio directory, use `git remote -v` to check the connection. If no remote is configured, copy the repository URL from GitHub and add it as `origin` with `git remote add origin` followed by the copied URL. Review `git status`, include the source, public assets, lockfile and configuration in your commit, then run `git push -u origin master`.
2. In Cloudflare **Workers & Pages**, select **Create application → Continue to Pages → Import an existing Git repository**. Choose GitHub, grant Cloudflare access to the portfolio repository, select it and choose **Begin setup**.
3. Select **Astro**, production branch **master**, build command **npm run build**, and output directory **dist**. Leave the root directory blank. The build reads the Node version from `.nvmrc`. No application environment variables are required.
4. Deploy and verify the homepage, both project links and an unknown URL on the assigned Pages address.
5. In the Pages project, open **Custom domains → Set up a custom domain**, enter `tomeardley.me` and review the proposed DNS change. Wait for DNS and certificate activation, then verify the site at `https://tomeardley.me` and check `/robots.txt` and `/sitemap-index.xml`.

Subsequent pushes or merges to `master` trigger production builds automatically.

[Cloudflare Git integration](https://developers.cloudflare.com/pages/get-started/git-integration/) · [Custom domains](https://developers.cloudflare.com/pages/configuration/custom-domains/)
