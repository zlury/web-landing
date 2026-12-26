# web-landing

Landing page for [zlury.com](https://zlury.com). Plain HTML and CSS: no build step, no JavaScript, no dependencies.

## Structure

| Path | What it is |
| --- | --- |
| `site/` | Everything that gets published. Nothing outside it is public on the website. |
| `site/index.html` | The page, including its Content Security Policy |
| `site/style.css` | All styles |
| `site/icon.svg`, `site/wordmark.svg` | Brand assets. The icon is also the favicon. |
| `site/plus-jakarta-sans.woff2` | Self-hosted font, Latin subset, weights 300–700 ([OFL license](site/plus-jakarta-sans-OFL.txt)) |
| `.github/workflows/deploy.yml` | Deploy to GitHub Pages |

## Run locally

```sh
python3 -m http.server 8765 --bind 127.0.0.1 --directory site
```

Open <http://127.0.0.1:8765>.

## Deploy

Open a PR to `main`. Merging it deploys the site. To redeploy without a change, run **Deploy to GitHub Pages** from the Actions tab.

## Hosting

- **GitHub Pages:** source is GitHub Actions, custom domain is `zlury.com`, HTTPS is enforced.
- **DNS (Cloudflare, DNS only):** the apex `A` and `AAAA` records point to GitHub Pages, and `www` is a `CNAME` to `zlury.github.io`.

The `MX`, `TXT` and `_domainkey` records belong to Proton Mail and Google verification. Leave them alone when changing the website.

## Security

- The Content Security Policy only allows styles, fonts and images from this site. Scripts, inline styles and third-party resources are blocked, so adding any of them means updating the policy in `site/index.html`.
- GitHub Actions are pinned to commit SHAs. Dependabot opens monthly PRs to update them.
- Every PR and push to `main` runs `.github/workflows/security.yml`: gitleaks over the full git history, zizmor on the workflows, and basic file checks.
- The same checks run before each commit. Enable them once per clone with `brew install pre-commit && pre-commit install`.
- GitHub Pages cannot send custom response headers, so `X-Frame-Options`, `frame-ancestors` and `X-Content-Type-Options` are not set. Setting them needs a proxy or a different host.
