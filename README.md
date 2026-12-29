# My programming blog

I started this blog to get back into the habit of writing about what I build. The posts cover [my first Firefox extension](content/posts/web-extension.md) and [a Discord bot for my friends](content/posts/discord-bot.md). [The first post](content/posts/first-post.md) explains why I started.

![Hugo home page listing the Discord bot, Firefox extension and introductory posts](docs/posts.png)

## Preview the site

This site builds with [Hugo 0.154.5](https://github.com/gohugoio/hugo/releases/tag/v0.154.5). Hugo 0.173.2 rejects the older `languageCode` setting in [hugo.toml](hugo.toml) and `.Site.LanguageCode` in the [base template](layouts/_default/baseof.html).

```sh
hugo server -D
```

Open <http://localhost:1313/>. The `-D` flag includes drafts.

## Write a post

```sh
hugo new content posts/my-post.md
```

Edit `content/posts/my-post.md`. The [post template](archetypes/default.md) sets the date and derives the title from the filename. Add a `subtitle` to show a second line on the [home page](layouts/index.html). Set `draft = false` when the post is ready.

Run `hugo --minify` to write the site to `public/`. The [stylesheet](static/css/style.css) controls the page layout. Code blocks use the Monokai theme configured in `hugo.toml`.
