# purelava.ai

Static site for PureLava, Inc. Two pages, no build step.

- `index.html`  PureLava company page
- `caldavera.html`  Caldavera product page (will live at caldavera.ai)
- `purelava.svg`, `poweredby_purelava.svg`  brand assets
- `.nojekyll`  disables Jekyll processing on GitHub Pages

## Deploy (GitHub Pages)

1. Push this repo to GitHub (repo must be public for free Pages).
2. Settings, Pages, Source: Deploy from a branch, Branch: `main`, folder `/ (root)`.
3. Site serves at `https://<org>.github.io/<repo>/`. All links are relative, so subpath hosting works.

## Custom domain (later)

Add a `CNAME` file containing `purelava.ai`, then point DNS: `A` records to GitHub Pages IPs and `www` CNAME to `<org>.github.io`. Enable Enforce HTTPS once the cert issues.

Brand tokens mirror caldavera.ai/styles.css. Dark molten variant is the default theme.
