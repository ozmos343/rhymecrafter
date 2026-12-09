# barback (rhymecrafter)

barback, the rhyming tool — a word highlights only once another word
shares its rhyme family; singletons stay plain.

## files
- `index.html`, `app.js`, `rhyme.js` — the tool
- `lexicon.json`, `lexicon-de.json` — the lexicons

## deploy

static site, no build step. from this directory:

    vercel deploy --prod --yes --scope ${VERCEL_SCOPE:-ozmos}

a fresh clone needs `vercel link` first (the `.vercel/` linkage is
per-machine state and is not committed).

## config

one shared site config, `assets/shared/js/site-config.js`, holds the
three values that tie this site to oz's setup — a fork changes them
there and nowhere else:

- `themeKey` — the localStorage key the theme toggle and the head
  bootstrap use. default `"casuconsulto-theme"`, shared with the other
  explorer/reader sites so the theme choice follows the reader across
  them.
- `hubUrl` — the projects hub this site belongs to.
  default `https://casuconsulto.click`. (this repo has no hub link in
  its pages; the value is kept so the config shape matches the other
  explorer/reader sites.)
- `siteUrl` — this site's own canonical url, used in the og tags.
  default `https://barback.casuconsulto.click`.

live: https://barback.casuconsulto.click

`VERCEL_SCOPE` — the vercel scope in the deploy line above
(default `ozmos`).
