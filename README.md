# BP Wagen weboldal

Statikus honlap a `public/` mappában: `index.html` (magyar), `de.html` (német), `en.html` (angol), képek az `img/` mappában.
Cloudflare Workers (statikus assets) szolgálja ki, a beállítás a `wrangler.jsonc` fájlban van. Nincs build lépés; a `main` ágra feltöltött változás automatikusan élesedik.
