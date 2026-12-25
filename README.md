## aleksic.dev website source

One page, built with Hugo and hosted on Cloudflare Pages. No theme and no JavaScript.

- `layouts/index.html` is the whole page: text, links and styles. The font and photo from `assets/` are inlined, so it loads in a single request.
- The latest blog posts are read from the blog's RSS feed at build time, so a new post shows up after the next deploy.
- `static/` is copied as it is (CV files, `_redirects`).

The font is [Newsreader](https://github.com/productiontype/Newsreader) (`assets/newsreader-OFL.txt`), cut down to Latin letters plus ćčšž.
