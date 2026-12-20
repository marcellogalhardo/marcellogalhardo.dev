<p align="center">
  <a href="https://marcellogalhardo.dev">
    <img alt="Marcello Galhardo" src="static/brand/logo-tile-512.png" width="72" height="72">
  </a>
</p>

# marcellogalhardo.dev

Personal blog and talks archive of Marcello Galhardo, built with [Hugo](https://gohugo.io/) and deployed to GitHub Pages.

## Where to Edit Content

| What you want to update | File or folder |
| --- | --- |
| Blog posts | [`content/posts/`](content/posts/) |
| Talks & slides | [`data/talks.yaml`](data/talks.yaml) and [`layouts/talks.html`](layouts/talks.html) |
| Home page | [`layouts/home.html`](layouts/home.html) |
| About page | [`content/about.md`](content/about.md) and [`layouts/about.html`](layouts/about.html) |
| Archives & search | [`layouts/archives.html`](layouts/archives.html), [`layouts/search.html`](layouts/search.html), and [`layouts/index.json`](layouts/index.json) |
| Uses page | [`content/uses.md`](content/uses.md) |
| Brand page & assets | [`layouts/brand.html`](layouts/brand.html) and [`static/brand/`](static/brand/) |
| Base layout, header, footer & SEO | [`layouts/baseof.html`](layouts/baseof.html) |
| Site navigation & config | [`config/_default/hugo.toml`](config/_default/hugo.toml) and [`config/_default/params.yml`](config/_default/params.yml) |
| Styles & syntax highlighting | [`assets/css/style.css`](assets/css/style.css) and [`assets/css/includes/chroma-styles.css`](assets/css/includes/chroma-styles.css) |
| Photos & self-hosted fonts | [`static/images/`](static/images/) and [`static/fonts/`](static/fonts/) |
| Social media kit (repo-only, not published to site) | [`socials/`](socials/) |

## Social Media Kit

Platform-sized covers, headers, and avatars for all socials live in [`socials/`](socials/README.md) (kept in the repository, not published to the live website).

## Local Development

Requires [Hugo](https://gohugo.io/installation/) (extended):

```bash
# Preview published site
hugo server

# Preview including draft posts
hugo server -D

# Production build (outputs to public/)
hugo --gc --minify
```

## Deployment

Pushing to `main` builds and deploys automatically via [GitHub Actions](.github/workflows/github-pages.yml) to [marcellogalhardo.dev](https://marcellogalhardo.dev).

## Copyright & License

Copyright &copy; Marcello Galhardo. All rights reserved.

All original articles, talks, photography, custom Hugo theme, layout, UI/UX design, code, and brand assets in this repository are the property of Marcello Galhardo and may not be reproduced or redistributed without permission. Conference organisers and media may use the official assets listed at [marcellogalhardo.dev/brand](https://marcellogalhardo.dev/brand/) solely to credit or promote Marcello Galhardo. Self-hosted typefaces (`Inter`, `JetBrains Mono`) are licensed under the SIL Open Font License (OFL).
