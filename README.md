# maneyko.com

Source code for my personal website, [www.maneyko.com](https://www.maneyko.com). It is one
static page, served by Cloudflare Pages. `maneyko.com` redirects to `www`.

`public/` is the site, as it is served: no build, and nothing loaded from other sites.

```sh
bun run dev      # serves it locally the way Pages does
bun run deploy   # publishes it; a push does not
```

`deploy` needs `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` set.

The photo and the resume in `public/static/` are gitignored. A deploy replaces the whole
site, so `deploy` stops when either is missing. In a fresh checkout, copy them from the live
site first:

```sh
for file in IMG_1955_sq2.jpg Peter_2025.pdf; do
  curl -f -o "public/static/$file" "https://www.maneyko.com/static/$file"
done
```

A new photo needs its EXIF data stripped, GPS coordinates above all:
`exiftool -all= -tagsfromfile @ -orientation <file>`.

Without `404.html`, Pages answers every unknown path with the home page.

The font is [Work Sans](https://github.com/weiweihuanghuang/Work-Sans) and the icons are from
[Font Awesome 4.7](https://fontawesome.com/v4/), both under the SIL Open Font License 1.1.
