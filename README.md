# tenshii.moe

Source of [tenshii.moe](https://tenshii.moe), my personal site: projects, blog, and RSS feed. Built with Astro and Tailwind CSS, output as a static site.

## Development

Requires [Bun](https://bun.sh).

```sh
bun install
bun run dev        # dev server on http://localhost:4321
bun run build      # static build into dist/
bun run preview    # serve dist/
bun run lint       # ESLint
bun run typecheck  # astro check
```

## Layout

```
src/
  content/blog/       blog posts (.md / .mdx)
  content/projects/   project page bodies, one file per project slug
  lib/projects.ts     project list: name, category, tech, links
  integrations/       csp-headers: writes dist/_headers with hashed inline scripts and styles
  plugins/            nofollow on external markdown links
  pages/              routes, including /rss.xml
public/               fonts, images, favicon, robots.txt
```

## Deployment

Pushing to `master` runs `.forgejo/workflows/deploy.yml`, which builds with Bun and publishes `dist/` to git-pages.
