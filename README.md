# Jeeva Nadarajah — Executive Portfolio Site

A single-page, static portfolio site built to showcase Jeeva Nadarajah's
background as a technology executive for Director/VP-level product, program,
and PMO leadership roles.

## Structure

```
index.html              Page content
assets/css/styles.css   All styling (no build step, no framework)
assets/js/main.js       Sticky nav, mobile menu, scroll-reveal animations
```

No dependencies, no build step — plain HTML/CSS/JS. The only external
resource is the Google Fonts stylesheet (Fraunces + Inter).

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploying with GitHub Pages

1. Push this branch (or merge it into the repo's default branch).
2. In the repo settings, go to **Pages** and set the source to the branch
   you want to publish (root directory).
3. GitHub will publish the site at `https://<user>.github.io/<repo>/`.

Because the site is fully static, it also deploys as-is to Netlify, Vercel,
Cloudflare Pages, or any static host — just point the host at the repo root.

## Updating content

All copy lives directly in `index.html`, organized into clearly labeled
sections (About, Leadership, Projects, Experience, Skills, Community,
Education, Contact). Update the text in place; no templating layer to
rebuild.
