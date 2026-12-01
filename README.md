# justinandjuliana.com

Save-the-date website for Juliana & Justin — Friday, September 10, 2027, Brooklyn Botanic Garden.

A single static page: no build step, no framework.

```
index.html          the whole site (markup, styles, and a small script)
assets/img/         engagement photos, web-sized
assets/audio/       (add music here later — see below)
```

## Preview locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Any static host works. Easiest options:

- **GitHub Pages:** repo Settings → Pages → Deploy from branch → `main` / root. Then add `justinandjuliana.com` under Custom domain and point the domain's DNS at GitHub Pages.
- **Netlify / Vercel / Cloudflare Pages:** import the repo; no build command; publish directory is the repo root.

## Things to update

- **Address form:** the "add your address" button and the "send your address" menu link point to the Joy Contact Collector (`https://withjoy.com/contact/ts3Ljz9NZj`).
- **Hotel:** "Book your room" links to The Livingston. Swap in the group-rate booking link and cutoff date when available.
- **Music:** drop audio files into `assets/audio/` and list them in `TRACKS` near the bottom of `index.html`. The "press play" button only appears once tracks are listed; they play in order and loop.
- **Illustrations:** the evening section is text-only for now; commissioned watercolors of the willow and the Palm House can go above each card.
- **Countdown:** counts down to 6 pm ET on September 10, 2027.

## Notes

- Fonts load from Google Fonts (Cormorant Garamond, Newsreader, DM Mono, Jost).
- Animations respect the visitor's "reduce motion" setting.
- The film-strip photos "develop" as they scroll into view in browsers that support scroll-driven animations; others show them normally.
