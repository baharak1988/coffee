# Tumble

A coffee roaster's site told as one scroll — beans tumble from a scoop into the grinder, the grounds pour into the basket, the machine pulls a shot and the cup flies down onto its saucer, each stop in its own colour.

Coffee roaster template — Next.js · TypeScript · Tailwind · Cut-outs on one camera move (GSAP ScrollTrigger)

> **This is source code, not a ready-to-upload website.** There is no
> `index.html` until you build it. For a plain web host (cPanel, Apache,
> Nginx, any shared hosting) run `npm install` then `npm run export` and
> upload what lands in `out/` — see **Deploy** below.

> **Want plain HTML instead?** The `html/` folder is this same site as
> hand-editable HTML, CSS and JavaScript — no Node, no build step. Open
> `html/index.html` in a browser, or upload the contents of `html/` to any
> web host. See `html/README.md`.

---

## Run it

Requires **Node.js 20.9+**.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Make it yours

Everything you need to re-skin lives in **`src/config.ts`** — the brand,
every line of copy, and every image/video path. Change it there; you
should rarely need to touch a component.

Drop your own media into `public/`. **All the media that ships with
this template is a demo placeholder, not licensed for a live site**:
replace every image, film and 3D asset before you launch (see
`LICENSE.txt`). Leave a media path empty and the
layout renders a labelled placeholder, so you can restructure before
your photography arrives.

### Replacing a scroll-scrubbed video

Scrubbed video must be encoded **all-intra** (every frame a keyframe) or
seeking judders:

```bash
ffmpeg -i input.mp4 -an -c:v libx264 -preset slow -crf 20 -g 1 \
  -pix_fmt yuv420p -movflags +faststart public/vid/your-clip.mp4
```

## Deploy

**Static hosting** (cPanel, Apache, Nginx, Netlify, S3 — any host that
serves files) — no Node needed on the server:

```bash
npm install
npm run export
```

This writes a complete static site to **`out/`**, `index.html` included.
Upload the **contents** of `out/` (not the folder itself) to your web
root, e.g. `public_html/`. Re-run `npm run export` and re-upload after
every change.

Serve it from the **root** of a domain or subdomain (`example.com/` or
`brand.example.com/`). Media is referenced from `/`, so uploading it
into a sub-folder such as `example.com/site/` breaks the videos and
images — create a subdomain pointing at that folder instead.

Preview the built site locally with `npx serve out`.

**Vercel** — push to a repo and import it; zero config.

**Node server** — `npm run build`, then `npm start` behind Nginx:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

## Media in this package

- All the pictures in `public/img/` (scoop, beans, grinder, grounds, portafilter, machine, cup, saucer and bag) were generated with an AI image tool for this template and cut out from their backdrops. They are not photographs of real products. They are demo placeholders, not licensed for production: replace them with your own before launch.

## Licence

A free account, Monthly or Yearly covers one website for this template, your own or
one client's. Lifetime covers as many websites and clients as you like. You may
not resell or share this template itself. Full terms: `LICENSE.txt`.

— studio.smartduke.com
