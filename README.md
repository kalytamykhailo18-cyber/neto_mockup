# Neto Lopez — Media Kit

Single-page **media kit** for a YouTube creator (tech · gaming · streaming, audiencia
mexicana). Built as one self-contained static file — no build step, no dependencies.

It's the asset a brand sees *before* talking: audience size, per-niche performance with
real top videos, buyer profile, and the sponsor categories that fit — so the sponsor
decides from the data instead of a long pitch.

## Datos (últimos 28 días)

- **105,935** suscriptores
- **549.4K** vistas / 28 días · **11K** horas de reproducción
- Nichos: canjeo de códigos gaming · streaming prepago · setup técnico
- Audiencia: México / LATAM, comprador de prepago, alta intención de compra

## Deploy

Static site — deploys anywhere with zero config:

- **Vercel:** import the repo (or `vercel --prod`). `vercel.json` is included.
- **Netlify:** drag the folder onto app.netlify.com/drop, or connect the repo.
- **Cloudflare Pages / GitHub Pages:** serve the root; `index.html` is the entry.

## Before sharing with a sponsor

Fill the one remaining placeholder in `index.html`:

- `href="https://wa.me/[NUMERO_WHATSAPP]"` → real WhatsApp number (or swap for email /
  channel link).

## Estructura

```
index.html     # todo el media kit (HTML + CSS inline)
vercel.json    # clean URLs + cabeceras básicas
```
