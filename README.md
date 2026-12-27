## aleksic.dev website source

One page, built with Hugo and hosted on Cloudflare Pages. No theme and no JavaScript.

- `layouts/index.html` is the whole page: text, links and styles. The font and photo from `assets/` are inlined, so it loads in a single request.
- The latest blog posts are read from the blog's RSS feed at build time, so a new post shows up after the next deploy.
- `layouts/404.html` is the page for unknown addresses. Without it, Cloudflare Pages answers them with the homepage.
- `cv/cv.md` is the CV. See [CV](#cv) for how it becomes `cv.html` and `cv.pdf`.
- `static/` is copied as it is (CV files, `robots.txt`, `_redirects`). `/public/cv` needs no redirect: Cloudflare Pages serves `cv.html` there itself.

The font is [Newsreader](https://github.com/productiontype/Newsreader) (`assets/newsreader-OFL.txt`), cut down to Latin letters plus ćčšž.

## CV

Edit `cv/cv.md` and push to `master`. The `CV` workflow (`.github/workflows/cv.yml`) turns it into HTML and PDF with `pandoc` and commits both to `static/public/`, which triggers the deploy. Don't edit `static/public/cv.html` or `static/public/cv.pdf` by hand. On a pull request the workflow only builds them and attaches them to the run.

To build locally, install [mise](https://mise.jdx.dev) and run `mise install` and then `mise exec -- just` in `cv/`. The tool versions are in `cv/mise.toml`.
