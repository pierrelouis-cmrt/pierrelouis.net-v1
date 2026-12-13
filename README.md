# Pierre-Louis’ Portfolio — Version 1

> [!NOTE]
> This repository contains an older version of my portfolio and is no longer maintained.

The current version is available in the [`pierrelouis.net`](https://github.com/pierrelouis-cmrt/pierrelouis.net) repository and at [pierrelouis.net](https://pierrelouis.net).

[![Status: Archived](https://img.shields.io/badge/Status-Archived-lightgrey.svg)](https://github.com/pierrelouis-cmrt/pierrelouis.net)
[![MIT License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This repository contains the source code for the first version of my personal portfolio website, built with HTML, Tailwind CSS, and Alpine.js.

## Build and preview

Use Node.js 24 and run `npm ci`, then `npm run dev` for local editing.
`npm run build` generates posts and bookmarks, compiles Tailwind CSS with Vite,
copies static files and caches icons for the Uses page. Run `npm run preview`
to serve `dist/`. The homepage music widget is a static demo (“Blue Hour Tram”).

## Deployment

On a push to `main`, [GitHub Actions](.github/workflows/deploy.yml) builds the
archive and checks the public files, including the demo, 404 page and security
headers. It publishes only `dist/` and `wrangler.jsonc` in a single snapshot
on the generated `dist` branch. Cloudflare Workers Builds watches that branch
and runs `npx wrangler deploy`. Workers Static Assets serves the archive.

## License

This project is licensed under the [MIT License](LICENSE).

## Credits

Credits and attributions for this version are documented in the repository’s source and commit history.
