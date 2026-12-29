# Parcel Out! pages

- `site/` is https://parcel-out.pommigos.com (Cloudflare Worker `parcel-out-pages`, static files only). **Merging does not publish it.** From a fresh clone of `main`, on the default Cloudflare login: `npx wrangler@4 deploy`. Ask Saeed first, and keep `main` equal to what is live.
- Everything else is the old GitHub Pages address, https://apps-skymesh.github.io/parcel-out-site/. Merging publishes it. Version 1.0.1 of the game links to it, so its pages must stay and forward to the new ones.
- `site/invite.html` is served at `/invite` with no redirect, and `site/.well-known/apple-app-site-association` as JSON.
