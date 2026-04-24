# Krnet website

Static marketing site for [Krnet](https://github.com/favreau84/krnet-app), the
field-inspection iOS app by Favreau Consulting.

This repository contains the public-facing pages required for App Store
review (marketing, privacy policy, terms of use, support) and is deployed
via GitHub Pages.

## Pages

- `index.html` — landing page (features, how it works, FAQ)
- `privacy.html` — privacy policy
- `terms.html` — terms of use / EULA
- `support.html` — support & contact

## Local preview

Open `index.html` directly in a browser, or serve the folder:

```
python3 -m http.server -d . 8000
```

Then visit http://localhost:8000.

## Deployment

GitHub Pages serves the repository root. After pushing, enable Pages in
**Settings → Pages → Build and deployment**:

- Source: **Deploy from a branch**
- Branch: **main**
- Folder: **/ (root)**

The site is then available at `https://favreau84.github.io/krnet-website/`
(or your custom domain if configured via a `CNAME` file).

## App Store Connect URLs

After deployment, set in App Store Connect:

- Marketing URL  → `https://favreau84.github.io/krnet-website/`
- Privacy Policy → `https://favreau84.github.io/krnet-website/privacy.html`
- Support URL    → `https://favreau84.github.io/krnet-website/support.html`
