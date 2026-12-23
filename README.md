# mulleweb.github.io

Landing page for [MulleWeb](https://github.com/MulleWeb), the web and document
toolkit for mulle-objc: HTTP servers and clients, internet Foundation classes,
JSON, XML, YAML, Base64 and zlib, Markdown and the MulleScion template engine.

- **Live site:** https://mulleweb.github.io/
- **Stack:** hand-written HTML + CSS, with `application/ld+json` metadata.
  GitHub Pages serves the repository directly. No JavaScript, no build step.
- **Style:** "Flat green index" — a dark green-black ground, flat matrix-green
  ink and one monospace face for everything. Hairline rules, square corners,
  no effects, no CRT/monitor look, no page illustrations and no ASCII art.
  Each project card carries a tint derived from its emoji icon. The one bit
  of motion is a silhouette spider on the wordmark, described below.
- **Social preview:** `assets/social.png` (1200×675) is a text-only green card
  rendered from `assets/social.html` and referenced as
  `assets/social.png?v=5`. Bump the `?v=` query whenever the card changes,
  because Slack, Twitter and friends cache the image URL for a long time.
- **Machines:** `llms.txt` carries the same story as prose for AI assistants
  and is advertised via `<link rel="alternate" type="text/markdown">`.
- **Favicon:** `assets/favicon.svg` — a green `MW` mark on near-black.

## Style

- Every font is monospace (`ui-monospace` stack), including headings.
- The page uses one accent colour (`#6dffa6`) with dimmer greens for rules and
  secondary text, plus a tint per project card.
- There is no topbar and no navigation: the page opens directly with the
  wordmark and its description, then `#projects` with no section heading,
  then the footer.
- Each project card is a square tile with the project's own emoji icon in a
  tinted square chip, a plain `01` index from a CSS counter, and a subtle
  icon-coloured background tint. Hovering shifts the border, tint and name
  colour to the card's colour. There is no vertical stripe on the card.
- All colours are flat: no scanlines, glows or text shadows.
- **The spider.** Two minutes after the page loads, a single silhouette spider
  crawls out from under the wordmark, walks once around its edge and slips
  back inside, then stays hidden. It is an inline SVG behind `.wordmark-text`
  with pure CSS keyframes: a 26 s one-shot walk (`spider-walk`) around the
  wordmark, an opacity fade (`spider-fade`), a body bob and alternating leg
  gait phases. The animation delay is `120s` and the path is expressed in SVG
  units against the wordmark box (100 units = 1em), so it scales with the
  logo. Under `prefers-reduced-motion: reduce` the layer is hidden.
- Everything else is semantic HTML and CSS; no JavaScript.

Each project card's background tint, icon chip, index tint and hover colour
come from the `--top` custom property set inline on that card. `--top` is
derived from the dominant colour of the card's emoji icon (sampled from the
rendered Noto Color Emoji, hue kept, saturation and value adjusted for the dark
ground); cards that share an icon use different tones taken from that icon's
palette (for example MulleScion's green vs. mulle-scion's olive, or the two
dancer icons' red vs. peach). `mulle-quickjs` has no emoji blurb in its README,
so it uses ⚡ as its icon. To retint a card, change its `style="--top: #rrggbb"`.

## Sections

1. Hero — the wordmark, one factual paragraph
2. `#projects` — a responsive grid of the MulleWeb projects, each card linking
   to its GitHub repo; no heading above the grid

## Files

| File                    | Purpose                                             |
|-------------------------|-----------------------------------------------------|
| `index.html`            | Landing page (semantic HTML + JSON-LD)              |
| `style.css`             | All styling (flat dark green monospace theme)       |
| `assets/favicon.svg`    | Favicon (`MW` mark)                                 |
| `assets/social.png`     | Social preview card (1200×675, text only)           |
| `assets/social.html`    | Source for the social preview card                  |
| `llms.txt`              | The same story as prose, for AI assistants          |
| `LICENSE`               | BSD-3-Clause, same as MulleWeb                      |
| `.nojekyll`             | Disables Jekyll so the static HTML is served        |

## Local preview

Just open `index.html` in a browser. It is plain HTML + CSS with no build step,
and the relative links (`style.css`, `assets/…`) resolve from the file system.

## Deploy

For an organization GitHub Pages site, this repository must be named
`mulleweb.github.io` under the `MulleWeb` org, and Pages is served from the
`master` branch root by default — no workflow needed.

The repository must be **public** to publish on the free org plan.

```sh
git init -b master
git add index.html style.css assets llms.txt README.md LICENSE .nojekyll
git commit -m "mulleweb landing page"
git remote add origin https://github.com/MulleWeb/mulleweb.github.io.git
git push -u origin master
```

## Keeping content fresh

- **Card copy.** Each card's description is condensed from the project's own
  `cola/description.md.bud` and `README.md` (the canonical blurbs each repo
  ships). When a module changes, re-read those files and update its card rather
  than inventing new text.
- **Card colour.** The accent is derived from the emoji icon in the project's
  README; keep it in the same hue family and adjust saturation/value for the
  dark ground if the icon changes.
- **Social card.** Edit `assets/social.html`, then re-render it:

  ```sh
  chromium-browser --headless --no-sandbox --disable-gpu --hide-scrollbars \
     --force-device-scale-factor=1 --window-size=1200,675 \
     --screenshot=assets/social.png "file://$PWD/assets/social.html"
  ```

  Then bump the `?v=` query in `index.html`.

## License

BSD-3-Clause, same as MulleWeb.
