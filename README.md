# Nineby Go — public site

Public static pages for **Nineby Go** App Store / TestFlight fields:

| Page | Path | Purpose |
|---|---|---|
| Home | [`index.html`](index.html) | Short product blurb |
| Support | [`support.html`](support.html) | Support contact |
| Privacy | [`privacy.html`](privacy.html) | Privacy Policy |
| Accueil (FR) | [`index-fr.html`](index-fr.html) | Blurb French |
| Assistance (FR) | [`support-fr.html`](support-fr.html) | Support FR — App Store FR Support URL |
| Confidentialité (FR) | [`privacy-fr.html`](privacy-fr.html) | Privacy FR — App Store FR Privacy URL |
| Start (DE) | [`index-de.html`](index-de.html) | Blurb German |
| Support (DE) | [`support-de.html`](support-de.html) | Support DE — App Store DE Support URL |
| Datenschutz (DE) | [`privacy-de.html`](privacy-de.html) | Privacy DE — App Store DE Privacy URL |

**Support email:** bfgames.support@gmail.com

The iPhone UI remains **English** in Version 1. These pages and App Store listing
copy are localized; in-app strings are not.

## Published URLs (GitHub Pages)

After Pages is enabled from the `main` branch root:

- Home: https://vh3.github.io/nineby-go-site/
- Support: https://vh3.github.io/nineby-go-site/support.html
- Privacy: https://vh3.github.io/nineby-go-site/privacy.html
- Accueil (FR): https://vh3.github.io/nineby-go-site/index-fr.html
- Assistance (FR): https://vh3.github.io/nineby-go-site/support-fr.html
- Confidentialité (FR): https://vh3.github.io/nineby-go-site/privacy-fr.html
- Start (DE): https://vh3.github.io/nineby-go-site/index-de.html
- Support (DE): https://vh3.github.io/nineby-go-site/support-de.html
- Datenschutz (DE): https://vh3.github.io/nineby-go-site/privacy-de.html

Use the Support and Privacy URLs (per language) in App Store Connect. The private
iOS source repository must not be used for those fields.

## Enable GitHub Pages

1. Repo Settings → Pages
2. Source: Deploy from a branch
3. Branch: `main` / `/ (root)`
4. Save, wait for the site to become live

Or via CLI (owner):

```bash
gh api -X POST repos/vh3/nineby-go-site/pages \
  -f build_type=legacy \
  -f source[branch]=main \
  -f source[path]=/
```

## Local preview

```bash
python3 -m http.server 8080
```
