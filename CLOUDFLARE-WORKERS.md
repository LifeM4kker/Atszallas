# Cloudflare Workers + GitHub beállítás

A repository gyökérkönyvtárában legyen a `wrangler.jsonc`.
A webalkalmazás fájljai a `public/` mappába kerülnek.

Workers Builds beállítások:
- Production branch: `main`
- Build command: üresen hagyható (plain HTML)
- Deploy command: `npx wrangler deploy`
- Root directory: `/` vagy üresen hagyható

Fontos: a Cloudflare Worker neve egyezzen a wrangler.jsonc `name` mezőjével (`atszallas`). Ha más Worker-nevet választottál, mindkét helyen ugyanazt használd.
