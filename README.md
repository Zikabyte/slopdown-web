# slopdown-web

Static landing page for **[slopdown](https://github.com/Zikabyte/slopdown)**, the Wrapped-style terminal slideshow and share card for local AI coding agent logs.

- **Live site:** [slopdown.zikabyte.dev](https://slopdown.zikabyte.dev)
- **CLI repo:** [github.com/Zikabyte/slopdown](https://github.com/Zikabyte/slopdown)

## Stack

- [Astro](https://astro.build) (static output) + [Tailwind CSS](https://tailwindcss.com)
- Self-hosted JetBrains Mono (SIL OFL) and bundled [Devicon](https://devicon.dev) SVGs
- No analytics, trackers, cookies, or third-party runtime requests

Visual tokens mirrored from the CLI source live in [docs/design-tokens.md](docs/design-tokens.md).

## Development

```sh
npm install
npm run dev       # start local dev server
npm run build     # build static site to dist/
npm run preview   # preview dist/ locally
```

## Deployment

Pushes to `main` build and deploy automatically to GitHub Pages via [.github/workflows/deploy.yml](.github/workflows/deploy.yml), using `public/CNAME` for `slopdown.zikabyte.dev`.

## License

MIT © Zikabyte
