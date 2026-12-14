# Agni Advisors — agniadvisors.com

Single-page static placeholder site for Agni Advisors. Plain HTML + CSS, no
framework, no build step. The only JavaScript is `email.js`, which assembles
the contact address.

## Structure

```
.
├── README.md
├── wrangler.jsonc           ← Worker name + static-asset settings
└── public/                  ← the static assets directory
    ├── index.html           ← the site (markup + inline <style>)
    ├── 404.html             ← served on unmatched paths
    ├── thanks/index.html    ← /thanks/: Kit's sign-up redirect target (noindex)
    ├── confirmed/index.html ← /confirmed/: Kit's after-confirmation redirect target (noindex, no script)
    ├── _headers             ← security headers + CSP
    ├── email.js             ← builds mailto links from data attributes
    ├── robots.txt
    ├── sitemap.xml
    ├── fonts/               ← self-hosted Source Serif 4 + Inter (variable woff2)
    ├── favicon.svg
    ├── favicon-32.png       ← PNG fallback for browsers without SVG icons
    ├── favicon-512.png
    ├── apple-touch-icon.png ← 180×180, inset ~14% for iOS's rounded mask
    └── og-image.png         ← 1200×630 social card
```

Everything served lives in `public/`. To preview locally:

```sh
python3 -m http.server 8080 --directory public
```

`_headers` is a Cloudflare feature and is ignored by a local server, so test
the CSP against a real deploy.

## Design

| Token | Value | Use |
| --- | --- | --- |
| `--orange` | `#E35B1E` | header band, section rules; never text under 24px |
| `--orange-ink` | `#B2440F` | links (5.3:1 on paper); hover `#7A2D08` |
| `--ink` | `#1F1F1D` | all text, including on the band (4.55:1) |
| `--ink-soft` | `#514C47` | secondary text, footer |
| `--muted` | `#6F6B66` | muted text (5.0:1) |
| `--hairline` | `#E2DBD2` | footer rule |
| `--paper` | `#FAF8F5` | page background |

- `404.html` has its own copy of the styles. **If you change a brand color,
  change it in both files.**
- Keep text on the orange band at 24px or larger.
- Fonts are self-hosted from `public/fonts/` (Source Serif 4 for headings,
  Inter for body); the page makes no external requests. CSP allows
  `font-src 'self'` only.

## CSP

`public/_headers` sets the security headers. Constraints on the CSP:

- `style-src 'unsafe-inline'` is required by the inline `<style>` blocks.
- `script-src 'self'` allows `/email.js`. Don't add inline scripts.
- `form-action 'self' https://app.kit.com` lets the sign-up form post to Kit.
  The form is plain HTML: no Kit script or embed.
- Enabling Rocket Loader or Cloudflare Web Analytics injects third-party
  scripts that the CSP will block.

## Contact email

The address never appears in the HTML, because Cloudflare's Email Address
Obfuscation doesn't apply to Worker-served assets. Contact links look like:

```html
<a data-u="analysts" data-d="agniadvisors.com" data-q="?subject=..."></a>
<noscript>analysts [at] agniadvisors [dot] com</noscript>
```

`email.js` sets the `mailto:` href (appending `data-q` if present) and fills
in the address as link text if the link is empty.

## Deploy

This is a **Worker with static assets**, not a Cloudflare Pages project.
Pushing to `main` deploys via Workers Builds. To deploy by hand:

```sh
npx wrangler deploy        # not `wrangler pages deploy`
```

In `wrangler.jsonc`:

- `name` must stay `agni`, or a deploy creates a second Worker.
- `"not_found_handling": "404-page"` is what makes `404.html` serve on
  unmatched paths.
