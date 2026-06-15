# WIX-Policy-HUB

Hosts the legal policies for my WIX apps.

## Pages

- **Policy Hub** — `index.html` (landing page linking the policies)
- **Privacy Policy** — `privacy-policy.html`
- **User Agreement** — `user-agreement.html`

These are plain static HTML pages styled with `styles.css`. They are designed to be
published with GitHub Pages and linked directly from your WIX apps.

## Before publishing

Each document contains placeholders in `[brackets]`. Replace them with your real details:

- `[Company Name]`
- `[App Name]`
- `[contact@email.com]`
- `[Jurisdiction]` (User Agreement only)
- `[Month DD, YYYY]` — the "Last updated" date

## Publishing with GitHub Pages

1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*.
3. Choose the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute the pages will be available at:
   - `https://<your-username>.github.io/WIX-Policy-HUB/`
   - `https://<your-username>.github.io/WIX-Policy-HUB/privacy-policy.html`
   - `https://<your-username>.github.io/WIX-Policy-HUB/user-agreement.html`

Link those URLs from your WIX app settings / footer.

## Local preview

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```
