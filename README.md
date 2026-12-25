## aleksic.dev website source

One page, built with Hugo and hosted on Cloudflare Pages. No theme and no JavaScript.

- `layouts/index.html` is the whole page: text, links and styles. The font and photo from `assets/` are inlined, so it loads in a single request.
- The latest blog posts are read from the blog's RSS feed at build time, so a new post shows up after the next deploy.
- `layouts/404.html` is the page for unknown addresses. Without it, Cloudflare Pages answers them with the homepage.
- `static/` is copied as it is (CV files, `robots.txt`, `_redirects`). `/public/cv` needs no redirect: Cloudflare Pages serves `cv.html` there itself.

The font is [Newsreader](https://github.com/productiontype/Newsreader) (`assets/newsreader-OFL.txt`), cut down to Latin letters plus ćčšž.
