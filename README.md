# blog.srmt.dev — Thoughts by Soroush Mortazavi

Occasional writing on reinforcement learning, AI, and whatever I'm learning
along the way. A small [Jekyll](https://jekyllrb.com/) site served by
GitHub Pages as a *project site* of the `srmt99` account (repo `srmt99/blog`),
reachable at [blog.srmt.dev](https://blog.srmt.dev).

The main personal site lives in the separate `srmt99/srmt99.github.io` repo
at [srmt.dev](https://srmt.dev); `srmt.dev/blog/` redirects here. GitHub Pages
allows one custom domain per repository, so the blog needs its own repo to
have its own subdomain.

## How it's organized

- `_layouts/default.html` — the page shell (head, header/footer includes)
- `_layouts/post.html` — article wrapper for posts
- `_includes/header.html`, `footer.html` — shared blocks (nav links back to `srmt.dev`)
- `_posts/` — thoughts posts (Markdown); `index.html` (route `/`) lists them automatically
- `styles.css`, `script.js`, `data/` — static assets

`styles.css` and `script.js` are copies of the ones in `srmt99.github.io` —
keep them in sync manually when the main site's design changes.

## Adding a post

Create `_posts/<YYYY-MM-DD>-<slug>.md`:

```md
---
layout: post
title: My post title
description: One sentence used on the index and in search results.
permalink: /<slug>/
---

Write in **Markdown** like this.
Images: put files in `data/` and reference them as
`{{ '/data/your-image.jpg' | relative_url }}`. Everything in `data/` is
published exactly as committed — strip image metadata first (e.g.
`exiftool -all= -overwrite_original data/your-image.jpg`) and never put
private files there.
```

Note the permalink has **no `/blog/` prefix** — this whole site is the blog,
served at the root of `blog.srmt.dev`. The index (`/`) is generated from
`site.posts`, newest first — no manual list editing. Commit and push;
GitHub Pages rebuilds automatically.

## Custom domain (Cloudflare + GitHub Pages)

1. **GitHub:** repo Settings → Pages → Custom domain: enter `blog.srmt.dev`
   and save. (The `CNAME` file in this repo already contains `blog.srmt.dev`.)
2. **Cloudflare:** DNS → Records → Add record:

   | Type  | Name   | Content            | Proxy |
   |-------|--------|--------------------|-------|
   | CNAME | `blog` | `srmt99.github.io` | DNS only (grey cloud) |

   Leave the proxy **off** — GitHub Pages provides its own TLS certificate.
3. **GitHub:** once DNS resolves and the certificate is issued, check
   **Enforce HTTPS** in Settings → Pages.

## Local preview

```sh
# Jekyll 4 needs a modern Ruby (the macOS system Ruby 2.6 is too old).
# On this machine Ruby 4 is available via Homebrew:
export PATH="/opt/homebrew/opt/ruby/bin:$PATH"
bundle install
bundle exec jekyll serve   # http://127.0.0.1:4000
```

Local Jekyll may be version 4 while GitHub Pages uses its pinned 3.x —
templates here deliberately stick to features common to both.

## Deploying changes

GitHub Pages builds the `main` branch of `srmt99/blog` automatically on
every push — there is no Actions workflow or manual deploy step.

1. Make your edit.
2. If `styles.css` or `script.js` changed, bump the `?v=NN` query on
   **both** asset links in `_layouts/default.html` (currently `v4`) —
   otherwise browsers/CDN keep serving the stale cached files.
3. Optional sanity check: `bundle exec jekyll build`. `_site/`,
   `.jekyll-cache/`, and `Gemfile.lock` are gitignored; delete them before
   committing if in doubt.
4. `git add` / `git commit` / `git push origin main`.

This README is excluded in `_config.yml` (`exclude: README.md`), so it
renders on the GitHub repo page but returns 404 on `blog.srmt.dev`.
