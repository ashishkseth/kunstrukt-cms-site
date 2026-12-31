# Kunstrukt CMS — Product, Privacy & Support Site

Minimal, zero-dependency static site for **Kunstrukt CMS** by **Spatial Kunstrukt India LLP**, deployed automatically via GitHub Pages.

## Live URLs

| Page | URL | App Store Connect field |
|---|---|---|
| Overview / Landing | https://ashishkseth.github.io/kunstrukt-cms-site/ | Marketing URL *(optional)* |
| Privacy Policy | https://ashishkseth.github.io/kunstrukt-cms-site/privacy/ | Privacy Policy URL *(required)* |
| Support | https://ashishkseth.github.io/kunstrukt-cms-site/support/ | Support URL *(required)* |

## Repository Structure

```text
.
├── .github/workflows/pages.yml   # Validates links/assets and deploys to GitHub Pages
├── assets/
│   ├── kunstrukt-logo.png        # Official Kunstrukt India wordmark
│   └── screenshots/              # Synthetic mobile app preview captures (no PII)
├── css/styles.css                # Brand tokens, responsive layout, print stylesheet
├── index.html                    # Product overview landing page
├── privacy/index.html            # Privacy Policy (DPDP Act 2023 + App Store ready)
├── support/index.html            # Support contacts, troubleshooting, and FAQ
├── 404.html                      # Branded fallback page
├── robots.txt
└── sitemap.xml
```

## Engineering Choices

- **Zero external dependencies & zero trackers:** No JS bundles, no Google Fonts, no cookies, no analytics — fast load and strict alignment with the Privacy Policy.
- **Portable relative paths:** Every page and asset link is relative, so the site works identically on GitHub Pages subpaths (`/<repo>/`) and on a custom root domain (`cms.kunstrukt.in` or a `.com` domain).
- **Accessible & responsive:** Semantic HTML5, skip link, keyboard `:focus-visible` states, `prefers-reduced-motion` support, responsive grids, lazy-loaded showcase images, and clean print CSS for legal docs.
- **Automated CI validation:** Every push to `main` verifies all required files and local relative links resolve before deploying via GitHub Actions.

## Local Preview

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser.

## Connecting a Custom Domain (e.g. `kunstruktcms.com` or `cms.kunstrukt.in`)

GitHub Pages supports custom domains with **free automatic HTTPS**:

1. Add a `CNAME` file at the repository root containing your domain (e.g. `cms.kunstrukt.in`).
2. Add DNS records at your registrar:
   - **Subdomain (`cms.kunstrukt.in`):** `CNAME` → `ashishkseth.github.io`
   - **Apex domain (`kunstruktcms.com`):** `A` records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (plus optional `www` `CNAME` → `ashishkseth.github.io`)
3. In **Settings → Pages**, verify the custom domain and enable **Enforce HTTPS**.
4. Update the canonical URLs in `robots.txt`, `sitemap.xml`, and this `README.md`.

## Updating Contact Details

The site currently publishes `support@kunstrukt.in`. Update it across `index.html`, `privacy/index.html`, and `support/index.html` if you move to a different support mailbox.
