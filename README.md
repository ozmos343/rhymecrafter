# barback (rhymecrafter)

barback, the rhyming tool — a word highlights only once another word
shares its rhyme family; singletons stay plain.

## files
- `index.html`, `app.js`, `rhyme.js` — the tool
- `lexicon.json`, `lexicon-de.json` — the lexicons

## deploy

static site, no build step. from this directory:

    vercel deploy --prod --yes --scope ozmos

a fresh clone needs `vercel link` first (the `.vercel/` linkage is
per-machine state and is not committed).
