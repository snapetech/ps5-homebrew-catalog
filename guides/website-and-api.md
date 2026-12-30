[PS5 Homebrew Catalog](../README.md) / [Guides](README.md) / Website and API

# Website and API

- [Website](#website)
- [Comments and likes](#comments-and-likes)
- [Store API](#store-api)

## Website

GitHub Actions rebuilds the store from `main` and publishes it to GitHub Pages
after every merge. The front
page is a store front: featured apps over shelves, with sections for apps, games
and tools, search and sorting; each app has its own page, coloured from its icon; it works on phones, has a TV mode for the PS5 browser and smart TVs
(controller-driven, inspired by [tv4play](https://github.com/ps5-payload-dev/tv4play)), and shows when each app was last updated. See **[Website](../docs/website.md)** for the output, themes, local
preview and the deployment.

## Comments and likes

Every listed app has a comment thread and a like count, shown on its page and
on its tile at [prosperostore.net](https://prosperostore.net/).

- **You need a GitHub account.** The **Like** and **Comment** buttons on an
  app's page open that app's discussion in this repository's
  [Discussions](https://github.com/darkxex/ps5-homebrew-catalog/discussions).
  There you upvote the discussion (the arrow beside its title) to like the app,
  and reply to comment. Reading needs no account: the site shows the counts and
  the latest comments to everyone.
- **A comment shows on the site within about five minutes.**
- **A like can take a little over an hour.** Likes are collected once an hour
  (and whenever someone comments), and the site reads them from a file GitHub
  caches for a few minutes.
- The site keeps none of this itself: GitHub holds the comments and likes, and
  its rules and moderation apply. Comments appear on the site as plain text,
  without links.
- Comments are for talking about an app. A bug in an app goes to that app's own
  repository, linked from its page.

How it works is in [Automation](../docs/automation.md#comments-and-likes).

## Store API

The same build publishes the catalog for programs at
`https://prosperostore.net/api/v1/`: one small JSON file per app, a compact index, a
version map and PNG icons. It is what a console store reads, and what an app
reads to tell its user that an update exists. Besides the records it carries
each release's download size, release date, content version and the developer's
release notes as plain text, all read from GitHub without downloading anything. The deploy signs the catalog, so a store
can verify it is genuine before installing from it.

- **[Store API](../docs/api.md)**: the files, every field, how to find updates,
  and how the API is versioned.
- **[App versions](../docs/versioning.md)**: for developers, the `contentVersion`
  standard that makes updates visible to consoles.

[All guides](README.md) · [Back to PS5 Homebrew Catalog](../README.md)
