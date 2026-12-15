# Edit a Zola blog with Pages CMS

Use this guide to connect a Zola site that stores Markdown posts in GitHub. The example uses TOML front matter between `+++` lines.

## Match the collection to your files

Open your repository and branch in [Pages CMS](https://app.pagescms.org/). Copy the [starter configuration](.pages.yml) to `.pages.yml` at your repository root. If you already have a configuration, add the posts collection under `content` and check the media paths.

Set `path` to the directory containing the posts. The starter keeps the homepage settings in [`content/_index.md`](content/_index.md) outside the editable collection. The collection excludes `_index.md` so the [posts section](content/posts/_index.md) stays out of the editor. Its `transparent` flag makes the posts available to the homepage. If your posts use YAML between `---` lines, change the collection format to `yaml-frontmatter`.

## Map the front matter

A post in [`content/posts/`](content/posts/) starts like this.

```toml
+++
title = "A walk by the sea"
description = "An afternoon on the coast."
date = "2026-11-28"
draft = true

[extra]
author = "Nadia Park"
cover = "/uploads/coast.jpg"
+++
```

The title, description, date and draft flag are [Zola page fields](https://www.getzola.org/documentation/content/page/). The **Story details** group maps to the custom `[extra]` table. Use `page.extra.author` and `page.extra.cover` in a page template. If your theme uses different keys, match the names in the configuration to your existing post.

Images uploaded to [`static/uploads/`](static/uploads/) are served under `/uploads/`. The rich text editor saves the story as Markdown below the closing delimiter. For posts that contain custom shortcodes, consider a [code field](https://pagescms.org/docs/configuration/fields/code/) to edit the Markdown source.

## Check a draft

1. Save a new post in Pages CMS with **Draft** checked. Pull the commit into your local checkout.
2. Run `zola serve --drafts` and check the title, image and body at [localhost:1111](http://localhost:1111/).
3. Stop the server and run `zola build`. The draft should be absent from `public/`.
4. Clear **Draft**, save, pull the commit and build again. The new post should appear on the homepage.
