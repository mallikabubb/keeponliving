# Keep On Living

A Jekyll blog published at <https://mallikabubb.github.io/keeponliving/>.

## Writing a post

Add a Markdown file to `_posts/` named `YYYY-MM-DD-your-title.md`:

```yaml
---
layout: post
title: Your post title
subtitle: An optional short introduction.
---

Write your post here in Markdown.
```

Push changes to `main` to build and deploy the site with GitHub Actions. In
the repository's **Settings → Pages**, set the build and deployment source to
**GitHub Actions** if it is not already selected.

The site title, description, URL, and project path are set in `_config.yml`.
