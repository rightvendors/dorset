# Dorset Alliance Project Management

Single-page company website for Dorset Alliance Project Management, built as a static site for Cloudflare Pages.

## Structure

- `public/index.html` - production page markup
- `public/styles.css` - responsive styling and design tokens
- `public/site.js` - mobile navigation behavior
- `public/assets/` - production image assets
- `wrangler.toml` - Cloudflare Pages project config

## Local Preview

```bash
python -m http.server 8788 --directory public
```

Then open `http://localhost:8788`.

## Deploy

```bash
wrangler pages deploy public --project-name=dorset --branch=main
```

The target production domain is `dorsetpmc.com`.
