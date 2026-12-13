# gospelgetter-redirect

Gospel Getter's website moved from `gospelgetter.chirhocode.com` to
`https://chirhocode.com/gospel-getter/` on 2026-12-12. This repo keeps the old
address working with GitHub Pages redirect pages:

- `guide.html` goes to `https://chirhocode.com/gospel-getter/guide.html`.
  Installed copies of Gospel Getter up to 2.38.0 open the old guide address
  from ☰ → Online guide, so keep this page while those copies are in use.
- `index.html` goes to `https://chirhocode.com/gospel-getter/`.
- `404.html` sends any other old address to `https://chirhocode.com/gospel-getter/`.

They're meta refreshes, so they need no JavaScript, but they can't carry a
`#fragment`. Pages publishes this repo from `main`, and its custom domain is
`gospelgetter.chirhocode.com` (set in Settings → Pages). The DNS record is a
`gospelgetter` CNAME to `tossbaws.github.io.`.
