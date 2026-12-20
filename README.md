# marcellogalhardo.dev

Personal website and blog built with [Hugo](https://gohugo.io/) and [PaperMod](https://github.com/adityatelange/hugo-PaperMod), deployed to GitHub Pages.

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
