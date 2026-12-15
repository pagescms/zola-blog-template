# Zola 0.23.6 blog with Pages CMS

A static blog with four Markdown stories, local cover images and TOML front matter. [Pages CMS](https://app.pagescms.org/) edits the files in your GitHub repository. Zola builds the site.

## Create your site

1. [Use this template](https://github.com/pagescms/zola-blog-template/generate) to create a repository.
2. Sign in to [Pages CMS](https://app.pagescms.org/) with GitHub and grant the GitHub App access to your copy.
3. Open **Posts** and edit the description of **Swimming before sunrise**. Save and look for the commit in [`content/posts/`](content/posts/).

## Run locally

Install [Zola 0.23.6](https://github.com/getzola/zola/releases/tag/v0.23.6), clone your copy and run this command from its root.

```sh
zola serve --drafts
```

Open [localhost:1111](http://localhost:1111/). Pull the latest commit to see changes you made in Pages CMS.

## Write a post

New posts start as drafts. Enter a title and date, then choose a cover under **Story details**. Clear **Draft** when the story is ready for a regular build. The homepage lists posts by date, newest first.

Edit [`.pages.yml`](.pages.yml) to change the fields. The [setup guide](GUIDE.md) explains how to adapt this configuration to an existing site.

## Deploy

Set `base_url` in [`zola.toml`](zola.toml) to your domain. Configure your host to run `zola build` with Zola 0.23.6 and publish the contents of `public/` at your domain root. Enable builds on pushes to your publishing branch to publish saved changes automatically.

[Pages CMS configuration](https://pagescms.org/docs/configuration/) · [MIT license](LICENSE)
