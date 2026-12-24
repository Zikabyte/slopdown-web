# AGENTS.md

Guidance for coding agents (and humans) working on **slopdown-web**, the landing page of slopdown.

## What this repo is

A single-page static website for **slopdown**, a fun CLI that turns your local AI coding agent logs into a Spotify Wrapped-style terminal slideshow and a share card.

- Site: https://slopdown.zikabyte.dev (planned)
- Tool repo: https://github.com/Zikabyte/slopdown (Go, MIT, Claude Code and Codex logs)
- Tagline: **Your vibe coding year, unwrapped.**
- Repo description of the tool: "A wrapped-style terminal recap of your year with AI coding agents."

The page has two jobs: make a visitor smile within five seconds, and get them to install and run the tool within one minute.

## Tone

- Playful, a little self-aware, never mean. slopdown is a parody "for fun" and its numbers are rough. The site must say so honestly and must not claim precision.
- Copy sounds like a person wrote it. Avoid stock AI phrasing: no em dashes, no "not X but Y" contrasts, no forced triads, no one-line dramatic closers, no marketing filler.
- Estimates carry a "~" (for example the water figure). Never present a made-up number as exact.
- The site is not affiliated with any AI vendor. Mention vendor products by name in text only. **Never use Claude, OpenAI, Codex or other vendor logos or artwork.**

## Page structure (one page, top to bottom)

1. **Hero**: name, tagline, a short demo (looping terminal recording or an animated CSS/React terminal), and the primary call to action (jump to install).
2. **What it does**: what it reads (local Claude Code and Codex logs), what it produces (a terminal slideshow and a share card), in a few short sentences.
3. **Demo / preview**: the demo GIF or video and the share card image.
4. **Install**: per-OS tabs with copy buttons (see "Install section" below), then the three usage lines.
5. **Privacy**: runs locally, no network calls, no telemetry, prompts are counted but never shown or stored. The screen and card show only numbers, model names, language names and the three most-used words.
6. **Footer**: GitHub link, MIT license, "not affiliated with any AI vendor", link back to zikabyte.dev if wanted.

Do not reveal the whole slide list or all slop tier titles. Tease a few (one or two screenshots) and leave the rest as a surprise.

## Install section (source of truth: the slopdown repo README)

Copy commands from the slopdown README.

## Study the CLI's look first (required)

The website must look like it belongs to the slopdown CLI. It should feel like the terminal slideshow moved onto a web page, a CLI-like site, not a generic landing page template.

**Before designing or writing any styling, the agent must open the slopdown source code** (https://github.com/Zikabyte/slopdown, or a local clone the maintainer points to) and actually study how the tool looks. Do not guess from the README or from the tagline. Specifically:

- Read the code that defines styles and rendering (the Lip Gloss styles, color values, borders, padding, gradients and layout of each slide) and the code of each slide, since every slide has its own identity.
- Look at `docs/demo.gif`, `docs/card.png` and `docs/logo.svg`, and at the pixel-art mascot and language logos, to see the real result.
- Run `slopdown --demo` if possible and look at the output.
- Write down what you found as a short **design tokens** note (palette per slide, accent colors, border and box styles, spacing rhythm, typography, how text is aligned, which glyphs and ASCII or block characters are used, how animations and transitions feel) and put it in `docs/design-tokens.md` in this repo. Build the site from those tokens, and update the note when the CLI changes.

What "CLI-like" means for the site:

- Monospace-first typography (JetBrains Mono), terminal-style boxes, borders drawn like box-drawing characters, prompt lines (`$ slopdown`), blinking cursor, and typed-out reveals.
- The same colors and per-slide palettes as the CLI, so a section of the page can visibly match a slide of the tool.
- Page sections behave like slides or terminal panes, with the same playful energy as the tool.
- The share card and mascot are part of the page's look, not decoration added on top.

If the CLI source and this file disagree about a visual detail, the CLI source wins. If you cannot access the source, stop and ask the maintainer to open it for you instead of inventing a style.

## Design direction

Visual appeal is a core goal here, like in the CLI itself. Aim for the maximum on styling, not "clean but plain".

- The page should feel like the tool: terminal energy, bold color, playful details, the pixel-art mascot and language logos from the tool repo.
- Each section gets its own identity (palette shift, layout, an animated moment), while the page still reads as one coherent whole.
- Motion is welcome: typing effects, a slide-through preview of the terminal, hover and scroll reveals. Keep it tasteful and fast.
- Respect `prefers-reduced-motion` with a calmer fallback. Keep contrast and text size accessible, and make it look right from a small phone to a wide desktop.
- If unsure about a visual choice, propose two options with a recommendation instead of silently picking the plain one.

## Assets

- Take assets from the tool repo and **copy them into this repo** (do not hotlink): `docs/logo.svg`, `docs/demo.gif`, `docs/card.png`. The mascot and language logos are the author's own pixel drawings.
- Font: JetBrains Mono (SIL OFL), self-hosted. Any other font must also have an open license and be self-hosted.
- Optimize images (modern formats, sizes, lazy loading). The demo GIF should become a compressed video or an animated component if it is heavy.
- Do not commit anything that contains real personal data. Screenshots must use `--demo` (but do not show the user typing `slopdown --demo` in the terminal, just `slopdown`) sample data, not the maintainer's real logs.

## Stack

- **Astro**, static output, TypeScript where useful.
- Plain HTML and Tailwind by default, with scoped styles in `.astro` components.
- Interactive parts (install tabs, copy buttons, animated demo) are small islands (`client:visible` or `client:idle`). Everything else ships zero JavaScript. React is allowed for islands that need it.
- Package manager: npm unless the maintainer says otherwise.
- No server, no database, no backend.

Commands:

```
npm install
npm run dev       # local dev server
npm run build     # static build to dist/
npm run preview   # serve the built site locally
```

## Privacy and external requests

The tool promises no network calls and no telemetry, and the site must match that spirit.

- No analytics, trackers, cookie banners, ad scripts or third-party embeds.
- No external fonts, CDNs or images at runtime. Everything is served from this repo.
- Links out are plain links (GitHub, zikabyte.dev), not embeds.

## Deployment

- Hosting: GitHub Pages (or Cloudflare Pages) from this repo, built by GitHub Actions.
- Domain: `slopdown.zikabyte.dev`. Put a `CNAME` file containing that name in `public/`, and set `site: 'https://slopdown.zikabyte.dev'` in `astro.config.mjs`. No `base` is needed on a root subdomain.
- DNS is a CNAME record for `slopdown` on `zikabyte.dev`, set by the maintainer.
- Set the tool repo's "Website" field to the site URL and link the site from the tool's README.

## Quality bar

- Lighthouse performance, accessibility and SEO all green on mobile. Page weight small, no layout shift.
- Add proper metadata: title, description, canonical URL, Open Graph and Twitter card images (use the share card), favicon from the logo.
- Works without JavaScript for reading and for copying commands manually.
- Check the page at phone, tablet and desktop widths, in light and dark system themes, before calling a change done.

## Working agreements

- All code, comments, commit messages and docs are in English. Talk to the maintainer (Zika) in Indonesian or English.
- Match the existing structure and conventions instead of adding new patterns. When unsure between two approaches, explain the trade-off briefly, then recommend one.
- Keep dependencies few. Every new package needs a reason.
- Do not add anything that contradicts the tool's README (commands, claims, privacy statements). When the tool changes, update this site in the same pass.
- Read the CLI source before touching styles (see "Study the CLI's look first").

## Open decisions

1. Final domain wiring and whether to host on GitHub Pages or Cloudflare Pages.
