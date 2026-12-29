# Parcel Out! pages

- `site/` is https://parcel-out.pommigos.com (Cloudflare Worker `parcel-out-pages`, static files only). **Merging does not publish it.** From a fresh clone of `main`, on the default Cloudflare login: `npx wrangler@4 deploy`. Ask Saeed first, and keep `main` equal to what is live.
- Everything else is the old GitHub Pages address, https://apps-skymesh.github.io/parcel-out-site/. Merging publishes it. Version 1.0.1 of the game links to it, so its pages must stay and forward to the new ones.
- `site/gift/` is the page behind an invite link. Its preview card in Messages comes from it, so it must answer with no redirect. `site/.well-known/apple-app-site-association` lets the link open the game, and must be JSON with no redirect too.
