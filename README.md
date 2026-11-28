# Michael Gentile

I just wanted a place to write down notes on what I'm tinkering with. In the spirit of practical research, this site is based on my personal experiences and adventures, with the help of AI.

Clone it if you want a small personal site of your own. Change the name in `src/config.ts`, drop in your posts, and push. The live copy of this one is [michael-gentile.github.io/me](https://michael-gentile.github.io/me/), and PageSpeed Insights currently scores that home 100 on mobile and 100 on desktop.

## Run it locally

Node 22.23.4+ (Astro 7.4’s minimum Maintenance LTS).

```sh
git clone git@github.com:michael-gentile/me.git
cd me
npm install
npm run dev
```

Open `http://localhost:4321/me/`. The `/me/` path matches `base` in `astro.config.mjs`.

```sh
npm run build
npm run preview
```

## What's in here

Posts are markdown files in `src/content/blog/`. Topics are high-level: `ai`, `security`, `infrastructure`, `programming`, `web`, and `finance` (one or two per post). `finance` covers money rails, stablecoins, payments, and wallets; it is notes, not investment advice. The blog index can filter by title or tag (search box and tag chips; with JS the URL gets `?q=` / `?tag=`). On static GitHub Pages the prerendered list is unfiltered, so without JS those query params do not hide cards. No CMS, no form backend. Frontmatter `date` is the published date on the page; it can be backdated. Reading time is computed at build from the markdown word count (200 words per minute). Each post page has a collapsible table of contents from the markdown headings, and up to three related posts that share tags. The homepage lists the latest post. Post pages include a reading progress bar, older/newer links, a copy-link control, and a build-time Open Graph PNG under `/me/og/{slug}.png` (default card at `/me/og/default.png`). Soft page transitions use Astro View Transitions and respect `prefers-reduced-motion`. The Stats page (`/me/stats/`) shows build-time archive, tag, and stack inventory; it is not live analytics.

Newsreader and Source Sans 3 are downloaded at build and served from this site, so the pages do not wait on fonts.googleapis.com.

Name, tagline, LinkedIn, and GitHub live in `src/config.ts`. The contact page GitHub link is this repository, so point that at yours if you fork.

The same writing also ships as files that crawlers and agents can fetch:

- `/me/llms.txt`: curated index (llms.txt v2, scoped to this GitHub Pages path)
- `/me/posts.json`: catalog (title, date, tags, HTML and markdown URLs)
- `/me/stats.json`: build-time archive, tags, reading totals, stack facts
- `/me/openapi.json`: OpenAPI 3.1 for that catalog
- `/me/rss.xml`: RSS feed
- `/me/blog/{slug}.md`: markdown body for each post
- `/me/sitemap-index.xml` and `/me/robots.txt`

GitHub Pages is static, so there is no search API and no MCP endpoint. Filter `posts.json` locally, then GET the markdown.

## Add a post

Create a markdown file in `src/content/blog/`:

```md
---
title: "Post title"
date: 2026-09-15
tags:
  - ai
summary: "One or two sentences for the list."
# optional: MP4 under public/ (path without /me base)
# video: "/videos/example.mp4"
# videoLabel: "Short description for accessibility"
---

Body of the post.
```

The filename becomes the URL slug. Prefer a `Product: catchphrase` title that still matches that slug’s topic (e.g. `Tailscale: a private mesh for agent hosts`), not a clever CTA that hides the subject. Optional `video` renders a native `<video controls>` on the post page (markdown alone cannot host `<video>` reliably under the Sätteri processor).

### Blog voice

Write like a standalone engineering post, not a personal adventure diary or a security sermon:

- Open with a stake: a metric, ceiling, or sharp trade-off in the first paragraph.
- Prefer *I* for your own choices, builds, and measurements; use *we* only for a real household, team, or quoted voice—not a fake editorial team.
- Prefer claim- or question-shaped section titles over noun stacks.
- Spine: stake → vignette → mechanism → what you can build (or what I’d wire) → limits → what’s next.
- No mid-body cross-post rhymes (“same pattern as…”); keep Related links in Sources (2–3 max).
- Prefer longer, well-formed technical sentences over staccato fragments.

Screenshots live in `public/images/blog/` and are referenced as `/me/images/blog/filename.webp` so they also work in the markdown alternate. Interactive Archify diagrams ship from `public/archify/` (source JSON under `.archify/`).

HyperFrames kinetic launch (HTML → MP4 for the HyperFrames post) lives in `hyperframes/site-intro/`. The shipped file is `public/videos/me-launch.mp4` (embedded via post frontmatter `video`). Install skills with `npx skills add heygen-com/hyperframes` (see `skills-lock.json`). Preview with `cd hyperframes/site-intro && npx hyperframes preview`; lint with `npx hyperframes check --json`. Captures, check artifacts, thumbnails, local `.venv`, and raw renders are gitignored.

LiteParse / OCRia-nano bench scratch (sample PDFs, venv, Markdown dumps) lives under `.tmp-ocr/` and is gitignored; the post ships measured numbers and a page WebP under `public/images/blog/`.

## GitHub Pages

This repo deploys from `.github/workflows/deploy.yml` on push to `main`.

For your own copy:

1. Create a public GitHub repo and push `main`.
2. In the repo, open Settings, then Pages, and set Source to GitHub Actions.
3. If you rename the repo, change `base` in `astro.config.mjs` to match (this one is `/me`). Image paths in posts start with `/me/` for the same reason.

Until you attach a domain, the URL is `https://<your-github-username>.github.io/<repo>/`. This one is `https://michael-gentile.github.io/me/`.

## Custom domain

To use a custom domain:

1. In `astro.config.mjs`, set `site` to `https://your-domain` and `base` to `'/'`.
2. Add `public/CNAME` containing only that domain.
3. Point DNS at GitHub Pages, then set the custom domain under Settings, Pages.
