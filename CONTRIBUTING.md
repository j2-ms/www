# Contributing to j2.ms

Follow the [j2-ms engineering principles](https://github.com/j2-ms/handbook/blob/main/PRINCIPLES.md)
when planning, implementing and reviewing a change. Start with what a
visitor should find on the page, including someone following an old link.

## Find the source

The site uses Hugo. Start with [site settings](config.toml), the
[shared layout](layouts/_default/baseof.html), the [home page](layouts/index.html)
or the [missing page](layouts/404.html). Images and other static files
live in [static](static). Hugo generates [public](public) from these sources.

## Check your change

For a page change, preview the site from the repository root with
[Hugo v0.157.0](https://github.com/gohugoio/hugo/releases/tag/v0.157.0).
This version supports the site's `languageCode` setting. The preview
keeps the home link local and leaves `public/` untouched.

```sh
hugo server --bind 127.0.0.1 --baseURL http://127.0.0.1:1313/ --renderToMemory
```

Open `http://127.0.0.1:1313/` and then try `/missing`. Look for
**Page not found** and follow the footer link back to the local home
page. Try narrow and wide windows and check that the page still makes
sense without the external stylesheet. Stop the preview with Ctrl+C.

Run `git diff --check` and review `git status --short`. Keep unrelated
generated files out of the change. In your pull request, describe the
visitor's task and what you verified. Request independent review.
Publishing the site is a separate decision.
